# 🕵️ AWS re/Start — Solução de Problemas na VPC e Logs de Fluxo

Laboratório prático do programa **AWS re/Start** em que **diagnostiquei e corrigi problemas de rede em uma VPC** usando só a **AWS CLI**, e depois **analisei os logs de fluxo (VPC Flow Logs)** para ver nos registros as tentativas de conexão bloqueadas. O alvo era o **servidor web de uma cafeteria** que não abria no navegador nem aceitava SSH.

![AWS](https://img.shields.io/badge/AWS-VPC-8C4FFF?logo=amazonaws&logoColor=white)
![CLI](https://img.shields.io/badge/AWS-CLI-232F3E?logo=amazonaws&logoColor=white)
![S3](https://img.shields.io/badge/AWS-S3-569A31?logo=amazons3&logoColor=white)
![Flow Logs](https://img.shields.io/badge/VPC-Flow%20Logs-4479A1)
![Status](https://img.shields.io/badge/status-conclu%C3%ADdo-success)

---

## 🎯 Objetivos do laboratório

- **Criar logs de fluxo** da VPC
- **Solucionar problemas** de configuração da VPC
- **Analisar os logs de fluxo**

⏱️ Duração aproximada: **75 minutos**

## 🏗️ Ambiente

O lab começa com **duas VPCs**:

| Recurso | Onde está | Papel |
|---|---|---|
| **VPC1** | Região `us-west-2` | Contém o **Café Web Server**, na **sub-rede pública** |
| **Café Web Server** | Sub-rede pública da VPC1 | Instância em execução, **inacessível** no início |
| **CLI Host** | **VPC separada** | De onde rodo todos os comandos da CLI |
| **Bucket S3 de logs** | Criado por mim (`flowlog######`) | Recebe os logs de fluxo |

As tarefas seguem a ordem do diagrama do lab: **(1)** conectar na CLI Host, **(2)** criar os logs de fluxo, **(3)** resolver os problemas, **(4)** analisar os logs.

## 🧠 Conceitos usados

| Conceito | O que é | Neste lab |
|---|---|---|
| **VPC Flow Logs** | Registram o tráfego IP das interfaces de rede da VPC | Log de fluxo da `VPC1`, tipo de tráfego `ALL` |
| **Grupo de segurança** | Firewall **da instância**, com estado (*stateful*) e só regras de permissão | `WebSecurityGroup` |
| **Tabela de rotas** | Define para onde vai o tráfego de cada sub-rede | Rota para a internet que faltava |
| **Gateway de internet (IGW)** | Liga a VPC à internet | Destino da rota `0.0.0.0/0` |
| **Network ACL (NACL)** | Firewall **da sub-rede**, **sem estado** (*stateless*), com regras de permitir **e negar** em ordem numérica | Uma entrada bloqueava o SSH |
| **`nmap`** | Varredura de portas | Mostra o que alcança a instância |
| **Registro de log de fluxo** | Linha com IPs, portas, horários (Unix) e a **ação** `ACCEPT`/`REJECT` | Prova das conexões rejeitadas |

---

## 🧩 O que eu fiz

### Tarefa 1: Conectar na CLI Host e configurar a CLI
Conectei na instância **CLI Host** pelo **EC2 Instance Connect** e configurei a CLI:

```bash
aws configure
```

| Pergunta | Valor |
|---|---|
| Access Key ID | `AccessKey` do painel do lab |
| Secret Access Key | `SecretKey` do painel do lab |
| Região padrão | `us-west-2` |
| Formato de saída | `json` |

> 🔐 As credenciais do lab são temporárias e **nunca** devem ir para repositórios ou prints.

---

### Tarefa 2: Criar os logs de fluxo da VPC

**1. Bucket S3** para receber os logs (o nome precisa ser **único**; troque `######` por seis números):
```bash
aws s3api create-bucket --bucket flowlog###### --region 'us-west-2' \
  --create-bucket-configuration LocationConstraint='us-west-2'
```

**2. ID da `VPC1`:**
```bash
aws ec2 describe-vpcs \
  --query 'Vpcs[*].[VpcId,Tags[?Key==`Name`].Value,CidrBlock]' \
  --filters "Name=tag:Name,Values='VPC1'"
```

**3. Log de fluxo** capturando **todo** o tráfego (aceito e rejeitado), com destino no S3:
```bash
aws ec2 create-flow-logs \
  --resource-type VPC \
  --resource-ids <vpc-id> \
  --traffic-type ALL \
  --log-destination-type s3 \
  --log-destination arn:aws:s3:::<flowlog######>
```

**4. Conferi:**
```bash
aws ec2 describe-flow-logs
```
Resultado esperado: **um** log de fluxo com `FlowLogStatus` **ACTIVE** e destino no bucket.

> 💡 O lab diz que, se aparecer uma mensagem de falha na criação, ela pode ser ignorada.
> ⚠️ Se o nome do bucket já existir, é só trocar os números e repetir.

---

## 🔧 Troubleshooting

### Estado inicial: o servidor não responde

| Teste | Resultado |
|---|---|
| Abrir o `WebServerIP` no navegador | **Não carrega** (tempo esgotado) |
| EC2 Instance Connect no servidor | **"Falha ao conectar-se à sua instância"** |
| Estado da instância | **Em execução** |

Para ver só o que interessa da instância (estado, IP privado, ID, grupos de segurança, sub-rede e chave):

```bash
aws ec2 describe-instances --filter "Name=ip-address,Values='<WebServerIP>'" \
  --query 'Reservations[*].Instances[*].[State,PrivateIpAddress,InstanceId,SecurityGroups,SubnetId,KeyName]'
```

A instância **está rodando**, então o problema é de **rede**.

---

### Problema #1: a página web não carrega

**Como raciocinei:**

| Pergunta | Raciocínio |
|---|---|
| Algo chega à instância? | Rodei o **`nmap`** na CLI Host para ver as portas abertas |
| Se nada aparece, o que bloqueia? | Pode ser o **grupo de segurança**, a **tabela de rotas** ou a **NACL** |
| O grupo de segurança libera a porta? | Conferi com `describe-security-groups` (as regras de entrada permitiam as portas necessárias) |
| E a rota para a internet? | A sub-rede é "pública", então **deveria** ter uma rota `0.0.0.0/0` para o IGW. Conferi com `describe-route-tables` |

**Ferramentas e comandos:**
```bash
sudo yum install -y nmap
nmap <WebServerIP>

aws ec2 describe-security-groups --group-ids <WebServerSgId> \
  --query 'SecurityGroups[*].[GroupName,GroupId,IpPermissions]'

aws ec2 describe-route-tables \
  --filter "Name=association.subnet-id,Values='<VPC1PubSubnetID>'" \
  --query 'RouteTables[*].[RouteTableId,Routes]'

aws ec2 describe-internet-gateways     # para obter o ID do gateway
```

**Causa:** a tabela de rotas da sub-rede pública **não tinha a rota para a internet** (`0.0.0.0/0` → gateway de internet), então o tráfego de volta não saía da VPC.

**Correção:** criei a rota que faltava:
```bash
aws ec2 create-route \
  --route-table-id <route-table-id> \
  --destination-cidr-block 0.0.0.0/0 \
  --gateway-id <igw-id>
```

**Resultado:** ao atualizar a página, apareceu **"Hello From Your Web Server!"** ✅

> **Lição:** uma sub-rede só é **pública** se a tabela de rotas dela tiver a rota `0.0.0.0/0` para o **gateway de internet**. O nome "pública" sozinho não basta.



---

### Problema #2: o SSH continua falhando

Depois do primeiro conserto, a página abria, mas o **EC2 Instance Connect continuava falhando**.

**Como raciocinei:**

| Pergunta | Raciocínio |
|---|---|
| O servidor está rodando? | Sim, e a página web já funciona |
| A rota para a internet existe? | Sim, acabei de criá-la |
| O grupo de segurança permite a porta 22? | Sim, já verifiquei |
| O que sobra entre a internet e a instância? | A **Network ACL** da sub-rede, que **também filtra o tráfego** e pode **negar** explicitamente |

**Diagnóstico:**
```bash
aws ec2 describe-network-acls \
  --filter "Name=association.subnet-id,Values='<VPC1PublicSubnetID>'" \
  --query 'NetworkAcls[*].[NetworkAclId,Entries]'
```

Procurei, nas entradas da NACL, uma regra **`deny`** que afetasse o tráfego SSH (porta 22).

**Correção:** removi a entrada problemática:
```bash
aws ec2 delete-network-acl-entry \
  --network-acl-id <network-acl-id> \
  --rule-number <numero-da-regra> \
  --ingress
```

**Resultado:** o **EC2 Instance Connect** passou a conectar, e o `hostname` na instância retornou **`web-server`**, confirmando que era a máquina certa ✅

> **Lição:** **grupo de segurança** e **NACL** são **duas camadas** de firewall. A NACL é **por sub-rede**, **sem estado**, e pode **negar** tráfego. Um problema pode estar em uma camada mesmo com a outra liberada.



---

### Tarefa 4: Analisar os logs de fluxo

#### 4.1 Baixar e extrair
```bash
mkdir flowlogs
cd flowlogs
aws s3 ls                                   # confirma o nome do bucket
aws s3 cp s3://<flowlog######>/ . --recursive
cd AWSLogs/<AccountID>/vpcflowlogs/us-west-2/yyyy/mm/dd/
gunzip *.gz
```

Os arquivos vêm **compactados** (`.log.gz`) e o `gunzip` os extrai.

#### 4.2 Analisar com `grep`

**1. Estrutura dos registros:**
```bash
head <nome-do-arquivo>
```
O cabeçalho mostra os campos: **IP de origem** (4ª coluna), **porta de destino** (7ª coluna), **horários de início e fim** (Unix) e a **ação** (`ACCEPT` ou `REJECT`).

**2. Rejeições:**
```bash
grep -rn REJECT .
grep -rn REJECT . | wc -l          # quantos registros
```

**3. Só as rejeições na porta 22:**
```bash
grep -rn 22 . | grep REJECT
```

**4. Só as minhas tentativas:** descobri meu IP público pelo console (regra de entrada com origem **Meu IP**, apenas para copiar o endereço, sem salvar) e filtrei:
```bash
grep -rn 22 . | grep REJECT | grep <meu-ip>
```
O número de linhas **bateu com as vezes que tentei conectar por SSH sem sucesso**.

**5. Conferir a interface de rede** do log com a da instância:
```bash
aws ec2 describe-network-interfaces \
  --filters "Name=association.public-ip,Values='<WebServerIP>'" \
  --query 'NetworkInterfaces[*].[NetworkInterfaceId,Association.PublicIp]'
```
O ID da interface retornado é o mesmo que aparece nos registros do log.

**6. Converter os horários (Unix) em data legível:**
```bash
date -d @<carimbo-de-data-hora>
date                                 # para comparar com a hora atual
```
O horário bateu com o momento em que eu fazia o lab.

> 💡 `grep` é uma forma básica, mas eficaz, de analisar logs. Para análises maiores dá para usar o **Amazon Athena** e consultar os logs com **SQL**.

---

## 🧭 Meu método de troubleshooting

1. **Confirmar o que funciona** (a instância está em execução)
2. **Isolar por camada**: instância → grupo de segurança → tabela de rotas → NACL
3. **Usar ferramentas** (`nmap`, `describe-*`) em vez de adivinhar
4. **Corrigir uma coisa por vez** e **testar** de novo
5. **Registrar tudo** com Flow Logs para ter prova do que aconteceu
6. **Analisar os logs** para confirmar a causa pelos registros `REJECT`
7. **Encerrar o laboratório** ao final

---

## 🧠 O que eu aprendi

- Os **VPC Flow Logs** registram o tráfego aceito e rejeitado e servem para auditar e diagnosticar
- Uma sub-rede é **pública** quando a rota `0.0.0.0/0` aponta para o **gateway de internet**
- **Grupo de segurança** (instância, com estado) e **NACL** (sub-rede, sem estado, com regras de negação) trabalham **juntos**
- Dá para diagnosticar **uma rede inteira só pela CLI**
- Como ler os campos de um registro de fluxo e **converter timestamps Unix** com `date -d @`
- Filtrar logs por **porta**, **ação** e **IP de origem** com `grep` para achar o que interessa
- `ACCEPT` e `REJECT` nos logs mostram **onde** o tráfego foi barrado

## ✅ Boas práticas que levo daqui

- **Ativar Flow Logs** para ter visibilidade do tráfego
- Diagnosticar **camada por camada** (rota, grupo de segurança, NACL)
- **Corrigir uma coisa por vez** e testar a cada mudança
- **Remover/alterar só a regra necessária**, sem abrir demais o acesso
- Guardar os logs em um **bucket S3** e analisá-los depois
- **Encerrar o laboratório** ao final para liberar os recursos

---


## 📚 Próximos passos

- [ ] Consultar os logs com o **Amazon Athena** (SQL)
- [ ] Enviar os logs ao **CloudWatch Logs** e criar alarmes
- [ ] Criar a mesma VPC com **AWS CloudFormation** (e as rotas corretas desde o início)
- [ ] Praticar outros cenários: regras de **grupo de segurança** erradas, **NACL** de saída, **NAT**
- [ ] Documentar os próximos labs do re/Start neste repositório

---

## 👤 Autor

**Werther Crisley**
🔗 [GitHub](https://github.com/WertherCrisley)