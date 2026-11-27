# 🗄️ AWS re/Start — Migração para o Amazon RDS

Laboratório prático do programa **AWS re/Start** em que **migrei o banco de dados do site de uma cafeteria** de um **MariaDB local** (na mesma instância EC2 do aplicativo) para uma **instância gerenciada do Amazon RDS**. Criei toda a infraestrutura de rede e de banco pela **AWS CLI**, migrei os dados com **`mysqldump`**, **reconfigurei o aplicativo** sem mexer no código e **monitorei** o banco com as métricas do **CloudWatch**.

![AWS](https://img.shields.io/badge/AWS-RDS-527FFF?logo=amazonrds&logoColor=white)
![CLI](https://img.shields.io/badge/AWS-CLI-232F3E?logo=amazonaws&logoColor=white)
![MariaDB](https://img.shields.io/badge/MariaDB-10.5-003545?logo=mariadb&logoColor=white)
![CloudWatch](https://img.shields.io/badge/AWS-CloudWatch-FF4F8B?logo=amazonaws&logoColor=white)
![Status](https://img.shields.io/badge/status-conclu%C3%ADdo-success)

---

## 🎯 Objetivos do laboratório

- **Criar uma instância MariaDB do Amazon RDS** usando a **AWS CLI**
- **Migrar os dados** de um MariaDB em uma instância EC2 para o RDS
- **Monitorar a instância** do RDS com as métricas do **Amazon CloudWatch**

⏱️ Duração aproximada: **60 minutos**

## 🏗️ Arquitetura

| Etapa | Como era |
|---|---|
| **Inicial** | Aplicativo e banco de dados **na mesma instância EC2** (`t3.small`, pilha **LAMP**) em uma **sub-rede pública**. Uma **CLI Host** na mesma sub-rede serve para administrar pela CLI |
| **Final** | O banco vai para uma **instância do Amazon RDS** em **sub-redes privadas**, na mesma VPC. A EC2 continua só com o aplicativo |

```
ANTES                              DEPOIS
┌─────────────────────┐            ┌──────────────────┐        ┌────────────────────────┐
│ EC2 (sub-rede pública) │          │ EC2 (pública)    │ ─3306─►│ RDS MariaDB (privada)  │
│  Apache + PHP        │            │  Apache + PHP    │        │  CafeDBInstance        │
│  MariaDB local       │            └──────────────────┘        └────────────────────────┘
└─────────────────────┘             CafeSecurityGroup ──► CafeDatabaseSG (porta 3306)
```

## 🧠 Conceitos usados

| Conceito | O que é | Neste lab |
|---|---|---|
| **Amazon RDS** | Banco relacional **gerenciado** (backup, patches e monitoramento feitos pela AWS) | `CafeDBInstance` (MariaDB) |
| **Grupo de sub-redes do BD** | Conjunto de sub-redes (em **mais de uma AZ**) onde o RDS pode ser criado | `CafeDB Subnet Group` |
| **Sub-rede privada** | Sub-rede sem acesso direto da internet | Duas sub-redes para o banco |
| **Bloco CIDR** | Faixa de endereços IP de uma rede ou sub-rede | `10.200.2.0/23` e `10.200.10.0/23` |
| **Grupo de segurança** | Firewall com regras de entrada e saída | `CafeDatabaseSG` |
| **`mysqldump`** | Utilitário que gera um **backup em SQL** de um banco | `cafedb-backup.sql` |
| **Parameter Store** | Guarda configurações no Systems Manager | `/cafe/dbUrl` aponta para o banco |
| **CloudWatch** | Coleta métricas (o RDS envia a cada **1 minuto**) | Aba **Monitoramento** do RDS |

---

## 🧩 O que eu fiz

### Tarefa 1: Gerar dados de pedidos

1. Em **Detalhes → Mostrar**, copiei os valores do lab (`CafeInstanceURL`, `CafeVpcID`, `CafeInstanceAZ`, `CafeSecurityGroupID`, `LabRegion`, etc.)
2. Abri o site `http://<CafeInstanceURL>`, entrei em **Menu**, pedi pelo menos um de cada item e cliquei em **Enviar pedido**
3. Abri o **Histórico de pedidos** e **anotei quantos pedidos** havia, para comparar depois da migração

---

### Tarefa 2: Criar a instância do Amazon RDS pela AWS CLI

#### 2.1 e 2.2 Conectar na CLI Host e configurar a CLI
Conectei na **CLI Host** pelo **EC2 Instance Connect** e rodei:

```bash
aws configure
```

| Pergunta | Valor |
|---|---|
| Access Key ID | `AccessKey` do painel do lab |
| Secret Access Key | `SecretKey` do painel do lab |
| Região padrão | `LabRegion` |
| Formato de saída | `json` |

> 🔐 As credenciais do lab são temporárias e **nunca** devem ir para repositórios ou prints.

#### 2.3 Criar os componentes obrigatórios

**1. Grupo de segurança `CafeDatabaseSG`:**
```bash
aws ec2 create-security-group \
  --group-name CafeDatabaseSG \
  --description "Security group for Cafe database" \
  --vpc-id <CafeVpcID>
```
Guardei o **`GroupId`** da saída.

**2. Regra de entrada**, permitindo a **porta 3306** só para quem estiver no `CafeSecurityGroup`:
```bash
aws ec2 authorize-security-group-ingress \
  --group-id <CafeDatabaseSG-GroupId> \
  --protocol tcp --port 3306 \
  --source-group <CafeSecurityGroupID>
```

Conferi se a regra foi aplicada:
```bash
aws ec2 describe-security-groups \
  --query "SecurityGroups[*].[GroupName,GroupId,IpPermissions]" \
  --filters "Name=group-name,Values='CafeDatabaseSG'"
```

> 💡 Usar **outro grupo de segurança como origem** (e não um IP) garante que **só as instâncias da cafeteria** acessem o banco.

**3. Sub-redes privadas.** Precisei escolher blocos CIDR **dentro da VPC** e **sem sobreposição** com as sub-redes existentes:

| Rede | Bloco CIDR |
|---|---|
| VPC da cafeteria | `10.200.0.0/20` |
| Sub-rede pública 1 | `10.200.0.0/24` |
| **Sub-rede privada 1** (mesma AZ da CafeInstance) | `10.200.2.0/23` |
| **Sub-rede privada 2** (outra AZ) | `10.200.10.0/23` |

```bash
aws ec2 create-subnet \
  --vpc-id <CafeVpcID> \
  --cidr-block 10.200.2.0/23 \
  --availability-zone <CafeInstanceAZ>

aws ec2 create-subnet \
  --vpc-id <CafeVpcID> \
  --cidr-block 10.200.10.0/23 \
  --availability-zone <outra-AZ>
```
Guardei o **`SubnetId`** de cada uma.

> 💡 Um **grupo de sub-redes do RDS exige sub-redes em pelo menos duas AZs**. Por isso criei a segunda sub-rede, mesmo vazia, em uma AZ diferente da primeira.

**4. Grupo de sub-redes do banco:**
```bash
aws rds create-db-subnet-group \
  --db-subnet-group-name "CafeDB Subnet Group" \
  --db-subnet-group-description "DB subnet group for Cafe" \
  --subnet-ids <SubnetId-privada-1> <SubnetId-privada-2> \
  --tags "Key=Name,Value=CafeDatabaseSubnetGroup"
```

#### 2.4 Criar a instância MariaDB do RDS

| Configuração | Valor |
|---|---|
| Identificador | `CafeDBInstance` |
| Mecanismo | **MariaDB** `10.5.13` |
| Classe | `db.t3.micro` |
| Armazenamento | **20 GB** |
| Zona de disponibilidade | `CafeInstanceAZ` |
| Grupo de sub-redes | `CafeDB Subnet Group` |
| Grupo de segurança | `CafeDatabaseSG` |
| Acesso público | **Não** |
| Usuário | `root` |
| Senha | *(a senha definida pelo lab)* |

```bash
aws rds create-db-instance \
  --db-instance-identifier CafeDBInstance \
  --engine mariadb \
  --engine-version 10.5.13 \
  --db-instance-class db.t3.micro \
  --allocated-storage 20 \
  --availability-zone <CafeInstanceAZ> \
  --db-subnet-group-name "CafeDB Subnet Group" \
  --vpc-security-group-ids <CafeDatabaseSG-GroupId> \
  --no-publicly-accessible \
  --master-username root --master-user-password '<senha-do-lab>'
```

> 🔐 A senha do lab fica **fora do README**. Em ambientes reais, use o **AWS Secrets Manager** e nunca deixe senhas em comandos ou no histórico do shell.

A instância leva **até 10 minutos** para ficar disponível. Acompanhei o status repetindo:

```bash
aws rds describe-db-instances \
  --db-instance-identifier CafeDBInstance \
  --query "DBInstances[*].[Endpoint.Address,AvailabilityZone,PreferredBackupWindow,BackupRetentionPeriod,DBInstanceStatus]"
```

O status passou por **creating → modifying → backing-up → available**. Quando chegou em `available`, anotei o **endereço do endpoint** (`cafedbinstance.xxxxxxx.<regiao>.rds.amazonaws.com`).

> 💡 Os **backups automáticos** acontecem todo dia na janela preferencial. O padrão é reter **1 dia**, e dá para ajustar à política de backup desejada.

---

### Tarefa 3: Migrar os dados para o RDS

Conectei na **CafeInstance** pelo **EC2 Instance Connect**. Ela fala com o RDS na 3306 porque pertence ao `CafeSecurityGroup`, que a regra de entrada do `CafeDatabaseSG` autoriza.

**1. Backup do banco local com `mysqldump`:**
```bash
mysqldump --user=root --password='<senha-do-lab>' \
  --databases cafe_db --add-drop-database > cafedb-backup.sql
```
O arquivo `cafedb-backup.sql` tem os comandos SQL que recriam o banco, as tabelas, os índices e os dados.

**2. Conferi o conteúdo do backup** (`q` sai do `less`):
```bash
less cafedb-backup.sql
```

**3. Restaurei no RDS:**
```bash
mysql --user=root --password='<senha-do-lab>' \
  --host=<endpoint-do-RDS> \
  < cafedb-backup.sql
```

**4. Verifiquei os dados** no RDS:
```bash
mysql --user=root --password='<senha-do-lab>' \
  --host=<endpoint-do-RDS> \
  cafe_db
```
```sql
select * from product;
exit
```

---

### Tarefa 4: Apontar o site para o RDS

A aplicação **já guardava a conexão do banco no Parameter Store** (boa prática), então **não precisei mexer no código**:

1. **Systems Manager → Armazenamento de parâmetros →** `/cafe/dbUrl` **→ Editar**
2. Troquei o valor pelo **endpoint do RDS** e **salvei**

**Teste:** abri o site da cafeteria e conferi o **Histórico de pedidos**. O número de pedidos foi **igual ao que anotei antes da migração**, o que confirma que os dados foram migrados. Também fiz novos pedidos para ver que o site continua funcionando.

> 💡 **Externalizar a configuração** (em vez de fixá-la no código) transformou a migração em uma **mudança de um único valor**.

---

### Tarefa 5: Monitorar o RDS

Em **RDS → Bancos de dados →** `cafedbinstance` **→ Monitoramento**, vi as métricas que o RDS envia ao CloudWatch a cada minuto:

| Métrica | O que mostra |
|---|---|
| `CPUUtilization` | % de uso da CPU |
| `DatabaseConnections` | Conexões abertas no banco |
| `FreeStorageSpace` | Espaço de armazenamento livre |
| `FreeableMemory` | Memória (RAM) disponível |
| `WriteIOPS` | Operações de escrita em disco por segundo |
| `ReadIOPS` | Operações de leitura em disco por segundo |

**Teste com `DatabaseConnections`:**
1. Na CafeInstance, abri uma sessão interativa no RDS (`mysql ... cafe_db`) e rodei `select * from product;`
2. No gráfico, apareceu **1 conexão em uso** (a minha sessão)
3. Dei `exit` e, um minuto depois, o gráfico voltou a **0 conexões**

> ⏳ O intervalo de coleta é de **1 minuto**, então o gráfico pode demorar um pouco para atualizar.

---

## 🧭 Meu método de trabalho

1. **Registrar o estado inicial** (número de pedidos) para ter com o que comparar no fim
2. **Criar a base primeiro** (grupo de segurança, sub-redes e grupo de sub-redes) e depois a instância
3. **Anotar os IDs** de cada recurso criado, pois os próximos comandos dependem deles
4. **Conferir cada etapa** (`describe-security-groups`, `describe-db-instances`)
5. **Migrar com backup e restauração**, e verificar os dados no destino
6. **Trocar a conexão do aplicativo** e comparar o resultado com o estado inicial
7. **Encerrar o laboratório** ao final

---

## 🧠 O que eu aprendi

- O **RDS** tira da minha mão tarefas como backup, patches e monitoramento do banco
- Um **grupo de sub-redes do BD** precisa de sub-redes em **pelo menos duas AZs**
- Como **escolher blocos CIDR** sem sobreposição dentro da VPC
- Liberar a porta do banco **só para o grupo de segurança da aplicação** é mais seguro que liberar por IP
- O RDS fica em **sub-redes privadas, sem acesso público**
- `mysqldump` e `mysql` servem para **migrar dados** entre bancos
- **Guardar a configuração fora do código** (Parameter Store) simplifica a migração
- O **CloudWatch** mostra a saúde do banco, como a CPU e as conexões
- A criação do RDS leva **vários minutos**, e dá para acompanhar o status pela CLI

## ✅ Boas práticas que levo daqui

- Manter o banco em **sub-redes privadas** e **sem acesso público**
- Restringir o acesso ao banco com **grupo de segurança como origem**
- **Não deixar senhas** em comandos, no código ou no repositório (usar o **Secrets Manager**)
- **Externalizar a configuração** da aplicação
- **Comparar os dados** antes e depois de uma migração
- **Monitorar** o banco pelas métricas
- **Encerrar o laboratório** ao final para liberar os recursos

---



## 📚 Próximos passos

- [ ] Ativar **Multi-AZ** para ter alta disponibilidade do banco
- [ ] Ajustar a **retenção de backup** e fazer um **restore** de teste
- [ ] Guardar a senha do banco no **AWS Secrets Manager**
- [ ] Criar **alarmes do CloudWatch** (CPU, armazenamento livre, conexões)
- [ ] Criar a mesma infraestrutura com o **AWS CloudFormation**
- [ ] Documentar os próximos labs do re/Start neste repositório

---

## 👤 Autor

**Werther Crisley**
🔗 [GitHub](https://github.com/WertherCrisley)