# 💰 AWS re/Start — Otimizando a Utilização (Redução de Custos)

Atividade prática do programa **AWS re/Start** em que, no papel de **Sofia**, otimizei a infraestrutura do **site de uma cafeteria** depois da migração do banco para o **Amazon RDS**. **Removi o MariaDB local** (que ficou sem uso), **reduzi o tipo da instância EC2** de `t3.small` para `t3.micro` pela **AWS CLI** e usei a **Calculadora de Preços da AWS** para **estimar a economia mensal**.

![AWS](https://img.shields.io/badge/AWS-EC2-FF9900?logo=amazonaws&logoColor=white)
![CLI](https://img.shields.io/badge/AWS-CLI-232F3E?logo=amazonaws&logoColor=white)
![RDS](https://img.shields.io/badge/AWS-RDS-527FFF?logo=amazonrds&logoColor=white)
![Custos](https://img.shields.io/badge/AWS-Pricing%20Calculator-232F3E)
![Status](https://img.shields.io/badge/status-conclu%C3%ADdo-success)

---

## 🎯 Objetivos da atividade

- **Otimizar uma instância EC2** para reduzir custos
- Usar a **Calculadora de Preços da AWS** para **estimar custos** dos serviços

⏱️ Duração aproximada: **50 minutos**

## 📖 O cenário

Depois da migração para o **Amazon RDS** (laboratório anterior), a Sofia percebeu duas oportunidades de economia:

| Oportunidade | Por quê |
|---|---|
| **Desinstalar o banco local desativado** | Ele ainda ocupa **armazenamento** da instância |
| **Reduzir o tipo da instância** | Sem o processo do banco rodando, uma instância **menor** dá conta do aplicativo |

## 🏗️ Antes e depois

| Item | Antes | Depois |
|---|---|---|
| **Instância EC2 da cafeteria** | `t3.small` | **`t3.micro`** |
| **Banco de dados local (MariaDB)** | Instalado, **desativado** | **Removido** |
| **Disco (EBS gp2)** | 40 GB (20 GB ocupados pelo banco local) | 20 GB (na estimativa) |
| **Banco de dados em uso** | RDS `db.t3.micro` (MariaDB, 20 GB) | **Igual** |

## 🧠 Conceitos usados

| Conceito | O que é | Neste lab |
|---|---|---|
| **Dimensionamento correto (*right-sizing*)** | Ajustar o tamanho do recurso à carga real | `t3.small` → `t3.micro` |
| **Tipo de instância** | Define CPU e memória da instância EC2 | `t3.small` e `t3.micro` |
| **Preço sob demanda** | Paga por hora de uso, sem compromisso | Modelo usado nas estimativas |
| **Amazon EBS (gp2)** | Disco da instância, cobrado por GB provisionado | 40 GB e 20 GB na calculadora |
| **Calculadora de Preços da AWS** | Estima o custo mensal de serviços (`calculator.aws`) | Estimativas antes e depois |
| **IP público dinâmico** | O IP muda quando uma instância é **parada e iniciada** | Novo DNS/IP após o reinício |

---

## 🧩 O que eu fiz

### Tarefa 1: Otimizar o site para reduzir custos

#### 1.1 Conectar na CafeInstance por SSH
Conectei na **CafeInstance** com a chave do lab (`labsuser.pem` no macOS/Linux ou `.ppk` com o PuTTY no Windows):

```bash
chmod 400 labsuser.pem
ssh -i labsuser.pem ec2-user@<public-ip>
```

> 🔐 A chave privada **nunca** vai para o repositório nem para prints.

#### 1.1.3 Configurar a AWS CLI
Descobri a **Região** e configurei a CLI:

```bash
curl http://169.254.169.254/latest/dynamic/instance-identity/document | grep region
aws configure
```

| Pergunta | Valor |
|---|---|
| Access Key ID | `AccessKey` do painel do lab |
| Secret Access Key | `SecretKey` do painel do lab |
| Região padrão | A Região em que as instâncias rodam |
| Formato de saída | `json` |

#### 1.2 Conectar também na CLI Host
Abri **uma segunda sessão SSH**, na **CLI Host** (sem fechar a da CafeInstance), e rodei o `aws configure` nela também.

#### 1.3 Desinstalar o MariaDB e redimensionar a instância

**1. Na CafeInstance**, parei e removi o banco local:
```bash
sudo systemctl stop mariadb
sudo yum -y remove mariadb-server
```
A saída terminou com **`Complete!`** ✅ Depois fechei essa sessão.

**2. Na CLI Host**, peguei o **ID da instância**:
```bash
aws ec2 describe-instances \
  --filters "Name=tag:Name,Values=CafeInstance" \
  --query "Reservations[*].Instances[*].InstanceId"
```

**3. Parei a instância** (necessário para trocar o tipo):
```bash
aws ec2 stop-instances --instance-ids <CafeInstance-ID>
```

**4. Mudei o tipo para `t3.micro`:**
```bash
aws ec2 modify-instance-attribute \
  --instance-id <CafeInstance-ID> \
  --instance-type "{\"Value\": \"t3.micro\"}"
```
Sem erro, o comando **não imprime nada**.

**5. Iniciei de novo:**
```bash
aws ec2 start-instances --instance-ids <CafeInstance-ID>
```

**6. Conferi o estado** até aparecer `running`:
```bash
aws ec2 describe-instances \
  --instance-ids <CafeInstance-ID> \
  --query "Reservations[*].Instances[*].[InstanceType,PublicDnsName,PublicIpAddress,State.Name]"
```
A saída mostrou o tipo **`t3.micro`**, o **novo** DNS/IP público e o estado.

> ⚠️ **O endereço público mudou.** Como a instância foi **parada e iniciada**, a AWS atribuiu um **novo DNS e IP públicos**. Para ter um endereço fixo, é preciso um **Elastic IP**.

**7. Testei o site** em `http://<novo-DNS-público>/cafe` e usei as funções (menu, pedido, histórico). Tudo funcionou com o RDS ✅

> 💡 O `modify-instance-attribute` só troca o tipo com a instância **parada**. Dá para redimensionar sem recriar a máquina.

---

### Tarefa 2: Estimar custos com a Calculadora de Preços da AWS

> ℹ️ Os valores do lab são de **abril de 2020**, **simplificados** e **só para demonstração**. Os preços atuais estão no site da AWS.

#### 2.1 Custo antes da otimização
Em **`calculator.aws` → Create estimate**, montei a topologia de **antes**:

| Serviço | Configuração |
|---|---|
| **Amazon EC2** | Região da CafeInstance, **Linux**, uso constante, **1 instância** `t3.small`, **sob demanda**, **EBS gp2 de 40 GB**, sem snapshots |
| **Amazon RDS for MariaDB** | Mesma Região, **Single-AZ**, `db.t3.micro`, 1 instância, sob demanda, **gp2 de 20 GB** |

Salvei a estimativa (**Save and share → link público**) e **exportei em CSV** (**Ação → Export estimate**).

#### 2.2 Custo depois da otimização
Editei o item do EC2 na mesma estimativa:

| Mudança | De → Para |
|---|---|
| Tipo de instância | `t3.small` → **`t3.micro`** |
| Armazenamento EBS | 40 GB → **20 GB** |

Salvei e **exportei de novo** o CSV.

#### 2.3 Economia projetada

| Item | Antes | Depois |
|---|---|---|
| Amazon EC2 | USD 20,89 | USD 10,47 |
| Amazon RDS | USD 14,71 | USD 14,71 |
| **Total mensal** | **USD 35,60** | **USD 25,18** |
| **Economia mensal** | | **≈ USD 10,42** |

Ou seja, uma economia de cerca de **29%** do total, só com remover o banco local e reduzir a instância.

> ℹ️ O roteiro cita **USD 35,50** em um ponto e **USD 35,60** no detalhamento. A conta do detalhamento (14,71 + 20,89 = 35,60) é a que fecha com a economia de 10,42.

> ⚠️ **Na prática**, um volume EBS **não pode ser reduzido no lugar**. Remover o MariaDB **libera espaço**, mas o volume continua com **40 GB** (e cobrando por eles). Para realmente pagar por 20 GB, seria preciso **criar um volume menor** e migrar os dados. A estimativa do lab mostra o cenário ideal.

---

## 🧭 Meu método de trabalho

1. **Identificar o que ficou sobrando** depois de uma mudança (o banco local) em vez de deixar recurso sem uso
2. **Validar o aplicativo depois de cada alteração**, para ter certeza de que nada quebrou
3. **Parar → alterar → iniciar** quando a mudança exige instância parada
4. **Anotar os valores que mudam** (novo DNS/IP) depois do reinício
5. **Estimar antes e depois** na calculadora e comparar os totais
6. **Encerrar o laboratório** ao final

---

## 🧠 O que eu aprendi

- Depois de uma migração, vale **revisar o que ficou sobrando** (como um banco desativado ocupando disco)
- Dá para **trocar o tipo de uma instância** com a AWS CLI, mas ela precisa estar **parada**
- **Parar e iniciar** uma instância muda seu **IP e DNS públicos** (a não ser que se use um Elastic IP)
- A **Calculadora de Preços** permite comparar cenários e **exportar as estimativas em CSV**
- Em um volume EBS, **liberar espaço não reduz o tamanho provisionado nem o custo**
- Reduzir o tipo e remover componentes sem uso gera economia **mensal e recorrente**, mesmo que pequena
- Os **preços mudam** com o tempo e a Região, então é preciso conferir os valores atuais

## ✅ Boas práticas que levo daqui

- **Dimensionar os recursos** de acordo com a carga real e revisar de tempos em tempos
- **Remover recursos e softwares sem uso** depois de uma migração
- **Testar o aplicativo** depois de redimensionar
- Usar **Elastic IP** (ou um nome DNS fixo) quando o endereço público não pode mudar
- **Estimar custos** antes de mudar a arquitetura, com a Calculadora de Preços
- Acompanhar custos com o **AWS Cost Explorer** e o **AWS Budgets**
- **Encerrar o laboratório** ao final para liberar os recursos

---


## 📚 Próximos passos

- [ ] Criar um **volume EBS menor** e migrar os dados para reduzir de fato o armazenamento
- [ ] Associar um **Elastic IP** (ou usar um domínio no **Route 53**) para um endereço fixo
- [ ] Configurar um **orçamento (AWS Budgets)** com alerta de custo
- [ ] Analisar recomendações do **AWS Compute Optimizer** e do **Trusted Advisor**
- [ ] Avaliar **Savings Plans** ou **Instâncias Reservadas** para cargas estáveis
- [ ] Documentar os próximos labs do re/Start neste repositório

---

## 👤 Autor

**Werther Crisley**
🔗 [GitHub](https://github.com/WertherCrisley)