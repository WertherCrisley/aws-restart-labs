# ⚡ AWS re/Start — Trabalhando com o AWS Lambda

Laboratório prático do programa **AWS re/Start** em que implantei e configurei uma **solução serverless com AWS Lambda** que gera um **relatório de análise de vendas** da cafeteria: uma função extrai os dados do banco **MySQL**, outra formata o relatório e o envia por **e-mail** via **Amazon SNS**, tudo disparado por uma **programação do EventBridge**. No caminho, **diagnostiquei um erro de timeout** na conexão com o banco.

![AWS](https://img.shields.io/badge/AWS-Lambda-FF9900?logo=awslambda&logoColor=white)
![SNS](https://img.shields.io/badge/AWS-SNS-FF4F8B?logo=amazonaws&logoColor=white)
![EventBridge](https://img.shields.io/badge/AWS-EventBridge-FF4F8B?logo=amazonaws&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.9-3776AB?logo=python&logoColor=white)
![Status](https://img.shields.io/badge/status-conclu%C3%ADdo-success)

---

## 🎯 Objetivos do laboratório

- **Reconhecer as permissões de política do IAM** necessárias para uma função Lambda acessar outros recursos da AWS
- **Criar uma camada (*layer*) do Lambda** para satisfazer uma dependência de biblioteca externa
- **Criar funções Lambda** que extraem dados do banco e enviam relatórios ao usuário
- **Implantar e testar uma função agendada** que invoca outra função
- **Usar o CloudWatch Logs** para solucionar problemas na execução de uma função

⏱️ Duração aproximada: **60 minutos**

## 🏗️ Arquitetura

O banco de dados `cafe_db` roda em uma instância **EC2 LAMP** (Linux, Apache, MySQL, PHP). As informações de conexão ficam no **Parameter Store** do **AWS Systems Manager**.

| Passo | O que acontece |
|---|---|
| 1 | Uma regra do **EventBridge (CloudWatch Events)** chama a função `salesAnalysisReport` às **20h, de segunda a sábado** |
| 2 | `salesAnalysisReport` invoca a função `salesAnalysisReportDataExtractor` |
| 3 | `salesAnalysisReportDataExtractor` executa uma **consulta analítica** no `cafe_db` |
| 4 | O resultado volta para `salesAnalysisReport` |
| 5 | `salesAnalysisReport` **formata o relatório** e publica no tópico SNS `salesAnalysisReportTopic` |
| 6 | O tópico SNS **envia o e-mail** ao administrador |

```
EventBridge (cron) ──► salesAnalysisReport ──► salesAnalysisReportDataExtractor ──► MySQL (EC2)
                              │                                                          │
                              │◄──────────────────── dados do relatório ◄───────────────┘
                              ▼
                      SNS: salesAnalysisReportTopic ──► e-mail
```

## 🧠 Conceitos usados

| Conceito | O que é | Neste lab |
|---|---|---|
| **AWS Lambda** | Executa código sem gerenciar servidores, pagando pelo uso | Duas funções em **Python 3.9** |
| **Perfil (role) do IAM** | Conjunto de permissões que a função assume ao executar | `salesAnalysisReportRole` e `salesAnalysisReportDERole` |
| **Camada do Lambda** | Pacote reutilizável de bibliotecas/código compartilhado entre funções | `pymysqlLibrary` (cliente PyMySQL) |
| **Parameter Store** | Guarda configurações e segredos no Systems Manager | `/cafe/dbUrl`, `/cafe/dbName`, `/cafe/dbUser`, `/cafe/dbPassword` |
| **Amazon SNS** | Serviço de notificações com tópicos e assinantes | `salesAnalysisReportTopic` (e-mail) |
| **EventBridge (CloudWatch Events)** | Dispara ações por evento ou programação | Regra `salesAnalysisReportDailyTrigger` |
| **Expressão cron** | Define a programação de uma regra (sempre em **UTC**) | `cron(Minutos Horas Dia-do-mês Mês Dia-da-semana Ano)` |
| **Variável de ambiente** | Valor de configuração lido pelo código da função | `topicARN` |
| **Grupo de segurança** | Firewall da instância/função, com regras de entrada e saída | `CafeSecurityGroup` (porta do MySQL) |

---

## 🧩 O que eu fiz

### Tarefa 1: Observar os perfis do IAM

Em **IAM → Perfis**, analisei as permissões de cada função. Nos dois perfis, a aba **Relações de confiança** mostra `lambda.amazonaws.com` como entidade confiável, ou seja, o serviço Lambda pode usar o perfil.

| Perfil | Usado por | Políticas |
|---|---|---|
| `salesAnalysisReportRole` | `salesAnalysisReport` | `AmazonSNSFullAccess` (publicar no SNS), `AmazonSSMReadOnlyAccess` (ler o Parameter Store), `AWSLambdaBasicRunRole` (gravar no CloudWatch Logs), `AWSLambdaRole` (invocar outra função Lambda) |
| `salesAnalysisReportDERole` | `salesAnalysisReportDataExtractor` | `AWSLambdaBasicRunRole` (logs), `AWSLambdaVPCAccessRunRole` (gerenciar interfaces de rede para conectar a função a uma VPC) |

> 💡 Cada função recebe **só as permissões de que precisa** (princípio do menor privilégio).

---

### Tarefa 2: Criar a camada e a função extratora

#### 2.1 Criar a camada do Lambda
Em **Lambda → Camadas → Criar camada**:

| Configuração | Valor |
|---|---|
| Nome | `pymysqlLibrary` |
| Descrição | `PyMySQL library modules` |
| Upload | `pymysql-v3.zip` |
| Runtime compatível | **Python 3.9** |

> 💡 O `.zip` da camada precisa seguir uma **estrutura de pastas específica** (as bibliotecas Python dentro de uma pasta `python`). A camada evita incluir a biblioteca no pacote de cada função.

#### 2.2 Criar a função `salesAnalysisReportDataExtractor`
Em **Lambda → Funções → Criar função → Criar do zero**:

| Configuração | Valor |
|---|---|
| Nome | `salesAnalysisReportDataExtractor` |
| Runtime | **Python 3.9** |
| Função de execução | **Usar uma existente** → `salesAnalysisReportDERole` |

#### 2.3 Adicionar a camada à função
**Camadas → Adicionar uma camada → Camadas personalizadas →** `pymysqlLibrary`, versão **1**.

#### 2.4 Importar o código
- **Configurações de runtime → Editar →** manipulador: `salesAnalysisReportDataExtractor.lambda_handler`
- **Origem do código → Fazer upload de → Arquivo .zip →** `salesAnalysisReportDataExtractor-v3.zip`
- Li o código: a função espera receber `dbUrl`, `dbName`, `dbUser` e `dbPassword` no **evento de entrada**

#### 2.5 Configurar a rede (VPC)
O banco roda em uma instância EC2, então a função precisa de acesso à rede dela. Em **Configuração → VPC → Editar**:

| Configuração | Valor |
|---|---|
| VPC | **VPC da cafeteria** |
| Sub-rede | **Sub-rede pública 1 da cafeteria** |
| Grupo de segurança | `CafeSecurityGroup` |

> 💡 O aviso que recomenda **pelo menos duas sub-redes** (alta disponibilidade) pode ser ignorado neste lab.

---

### Tarefa 3: Testar a função extratora

#### 3.1 Primeiro teste
1. Em **Systems Manager → Parameter Store**, copiei os valores de `/cafe/dbUrl`, `/cafe/dbName`, `/cafe/dbUser` e `/cafe/dbPassword`
2. Em **Testar**, criei o evento `SARDETestEvent` (modelo `hello-world`) com este JSON:

```json
{
  "dbUrl": "<valor de /cafe/dbUrl>",
  "dbName": "<valor de /cafe/dbName>",
  "dbUser": "<valor de /cafe/dbUser>",
  "dbPassword": "<valor de /cafe/dbPassword>"
}
```

> 🔐 Os valores do banco são do lab e **não devem ir para o repositório nem para prints**.

O resultado foi **"Resultado da execução: com falha"**.

---

## 🔧 Troubleshooting

### Problema: `Task timed out after 3.00 seconds`

**Erro:** *"Task timed out after 3.00 seconds"*

**Como raciocinei:**

| Pergunta | Raciocínio |
|---|---|
| O que o erro diz? | A função **passou do tempo limite (3 s)** sem terminar |
| O que a função faz logo no início? | **Conecta ao MySQL** em outra instância EC2 e espera um tempo para a conexão. Se ela não acontece, a função expira |
| Que porta o MySQL usa? | **3306** (protocolo MySQL) |
| O que pode impedir a conexão? | O **grupo de segurança** da instância do banco **não permite entrada na 3306** |
| Onde conferir? | **Configuração → VPC** da função, nas **regras de entrada** do grupo de segurança usado pela instância do banco |

**Correção:** como a **porta 3306 não estava liberada**, abri o grupo de segurança pelo link e **adicionei uma regra de entrada para a porta 3306**. Depois testei de novo.

> **Lição:** um **timeout** ao acessar um banco costuma indicar **bloqueio de rede** (grupo de segurança, rota), e não erro de código. Os **logs do CloudWatch** (`START`, `END`, `REPORT`) ajudam a ver o que aconteceu.


#### 3.3 Depois da correção
O teste passou a retornar **"Resultado da execução: com êxito"**, com:

```json
{
  "statusCode": 200,
  "body": []
}
```

O campo `body` veio **vazio** porque **ainda não havia pedidos** no banco.

#### 3.4 Fazer pedidos e testar de novo
1. Peguei o **IPv4 público** da `CafeInstance` (no EC2, ou pelo `CafePublicIP` em **Detalhes**)
2. Abri `http://<ip-publico>/cafe`, entrei em **Menu** e fiz alguns pedidos
3. Testei a função de novo: o `body` passou a trazer **grupo, produto e quantidade**:

```json
{
  "statusCode": 200,
  "body": [
    { "product_group_number": 1, "product_group_name": "Pastries",
      "product_id": 1, "product_name": "Croissant", "quantity": 1 },
    { "product_group_number": 2, "product_group_name": "Drinks",
      "product_id": 8, "product_name": "Hot Chocolate", "quantity": 2 }
  ]
}
```

---

### Tarefa 4: Configurar as notificações

#### 4.1 Criar o tópico SNS
Em **SNS → Tópicos → Criar tópico**:

| Configuração | Valor |
|---|---|
| Tipo | **Padrão** |
| Nome | `salesAnalysisReportTopic` |
| Nome de exibição | `SARTopic` |

Copiei o **ARN** do tópico para usar na função seguinte.

#### 4.2 Assinar o tópico
**Criar assinatura →** protocolo **E-mail** → endpoint com um e-mail meu. Depois, no e-mail **"Confirmação de assinatura"** do SARTopic, cliquei em **Confirmar assinatura**.

> 💡 Enquanto a assinatura não for confirmada, o status fica **Confirmação pendente** e nenhum relatório chega.

---

### Tarefa 5: Criar a função `salesAnalysisReport`

Esta função é a **orquestradora**: lê as informações do banco no Parameter Store, invoca a função extratora e publica o relatório no SNS.

#### 5.1 e 5.2 Conectar na CLI Host e configurar a AWS CLI
Conectei na instância **CLI Host** pelo **EC2 Instance Connect** e configurei a CLI:

```bash
aws configure
```

| Pergunta | Valor |
|---|---|
| Access Key ID | `AccessKey` do painel de credenciais do lab |
| Secret Access Key | `SecretKey` do painel de credenciais do lab |
| Região padrão | `us-west-2` (a mesma da função anterior) |
| Formato de saída | `json` |

> 🔐 As credenciais do lab são temporárias e **nunca** devem ir para repositórios ou prints.

#### 5.3 Criar a função pela AWS CLI
```bash
cd activity-files
ls
```

Peguei o **ARN** do perfil `salesAnalysisReportRole` (em **IAM → Perfis**) e criei a função:

```bash
aws lambda create-function \
  --function-name salesAnalysisReport \
  --runtime python3.9 \
  --zip-file fileb://salesAnalysisReport-v2.zip \
  --handler salesAnalysisReport.lambda_handler \
  --region <region> \
  --role <salesAnalysisReportRoleARN>
```

> 💡 A **barra invertida (`\`)** continua o comando na linha seguinte, deixando-o mais legível.

#### 5.4 Configurar a variável de ambiente
O código lê o ARN do tópico (linha 26) da variável **`topicARN`**. Em **Configuração → Variáveis de ambiente → Editar**:

| Chave | Valor |
|---|---|
| `topicARN` | ARN do tópico `salesAnalysisReportTopic` |

#### 5.5 Testar a função
Criei o evento `SARTestEvent` (modelo `hello-world`, sem alterar o JSON) e testei. Resposta esperada:

```json
{
  "statusCode": 200,
  "body": "\"Sale Analysis Report sent.\""
}
```

E recebi o e-mail **"Relatório diário de análise de vendas"** com os itens pedidos.

> ⏳ Se der **timeout** na primeira execução, é só **testar de novo**: a primeira execução demora mais para inicializar e passa dos 3 s. Também dá para **aumentar o tempo limite** em **Configuração → Configuração geral → Editar**.

#### 5.6 Adicionar o gatilho agendado
Em **Visão geral da função → Adicionar gatilho**:

| Configuração | Valor |
|---|---|
| Gatilho | **EventBridge (CloudWatch Events)** |
| Regra | **Criar uma regra** |
| Nome da regra | `salesAnalysisReportDailyTrigger` |
| Descrição | `Initiates report generation on a daily basis` |
| Tipo de regra | **Expressão de programação** |

Para **testar**, programei a regra para **5 minutos à frente**, lembrando que o cron usa **UTC**:

```
cron(35 11 ? * MON-SAT *)    # Londres (UTC): hora atual 11h30
cron(35 16 ? * MON-SAT *)    # Nova York (UTC-5): hora atual 11h30
```

Esperei cinco minutos e chegou **um novo e-mail**, disparado pelo EventBridge.

**Desafio: qual cron usar em produção (20h, de segunda a sábado, em UTC)?**

```
cron(0 20 ? * MON-SAT *)
```

---

## 🧭 Meu método de troubleshooting

1. **Ler a mensagem de erro** e identificar o que aconteceu (aqui, o **timeout**)
2. **Pensar no que a função faz primeiro** (conectar ao banco) e no que pode bloquear isso
3. **Lembrar dos padrões** (MySQL usa a porta **3306**)
4. **Conferir a rede**: VPC, sub-rede e **regras de entrada** do grupo de segurança
5. **Corrigir uma coisa por vez** e **testar de novo**
6. **Usar os logs** (`START`, `END`, `REPORT`) do CloudWatch quando precisar de mais detalhes

---

## 🧠 O que eu aprendi

- Cada função Lambda precisa de um **perfil do IAM** com só as permissões necessárias
- Uma **camada** permite reutilizar bibliotecas entre funções sem reempacotá-las
- Para uma função Lambda acessar um recurso numa **VPC**, ela precisa estar **na VPC** e o **grupo de segurança** do recurso precisa **permitir a porta**
- Um **timeout** costuma indicar problema de **conectividade**, não de código
- O **Parameter Store** guarda configurações de conexão fora do código
- **Variáveis de ambiente** passam configurações (como o ARN do SNS) para a função
- O **SNS** só entrega e-mails depois de a **assinatura ser confirmada**
- Expressões **cron** do EventBridge usam **UTC**
- Uma função pode **invocar outra**, o que permite dividir o trabalho em partes pequenas

## ✅ Boas práticas que levo daqui

- Aplicar o **menor privilégio** nos perfis do IAM
- **Não deixar credenciais no código**: usar o Parameter Store
- Liberar no grupo de segurança **só as portas necessárias**, e só para quem precisa
- **Testar cada função isoladamente** antes de ligá-las
- Usar o **CloudWatch Logs** para investigar falhas
- Planejar o **fuso horário (UTC)** ao agendar execuções
- **Encerrar o laboratório** ao final para liberar os recursos

---


## 📚 Próximos passos

- [ ] Criar toda a solução com o **AWS CloudFormation** ou o **AWS SAM**
- [ ] Guardar a senha do banco no **AWS Secrets Manager**
- [ ] Restringir a regra da porta **3306** ao **grupo de segurança da função**
- [ ] Adicionar **alarmes do CloudWatch** para falhas nas funções
- [ ] Testar outros gatilhos (**API Gateway**, **S3**)
- [ ] Documentar os próximos labs do re/Start neste repositório

---

## 👤 Autor

**Werther Crisley**
🔗 [GitHub](https://github.com/WertherCrisley)