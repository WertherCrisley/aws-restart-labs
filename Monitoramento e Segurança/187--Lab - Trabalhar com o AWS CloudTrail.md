# 🕵️ AWS re/Start — Investigando uma Invasão com o AWS CloudTrail

Laboratório prático do programa **AWS re/Start** em que assumi o papel de **Sofia**, da equipe de TI de uma cafeteria, para **descobrir quem invadiu o site** da cafeteria. Criei uma **trilha do AWS CloudTrail**, analisei os logs de **três formas** (`grep`, **AWS CLI** e **Amazon Athena** com SQL), identifiquei o **usuário responsável** e depois **removi o acesso do invasor** e **reforcei a segurança** da instância e da conta.

![AWS](https://img.shields.io/badge/AWS-CloudTrail-FF4F8B?logo=amazonaws&logoColor=white)
![Athena](https://img.shields.io/badge/AWS-Athena-8C4FFF?logo=amazonaws&logoColor=white)
![IAM](https://img.shields.io/badge/AWS-IAM-DD344C?logo=amazonaws&logoColor=white)
![EC2](https://img.shields.io/badge/AWS-EC2-FF9900?logo=amazonaws&logoColor=white)
![Status](https://img.shields.io/badge/status-conclu%C3%ADdo-success)

---

## 🎯 Objetivos do laboratório

- **Configurar uma trilha** do CloudTrail
- **Analisar os logs** do CloudTrail de várias formas para achar informações relevantes
- **Importar os logs** para o **Athena**
- **Executar consultas SQL** no Athena para filtrar os registros
- **Resolver problemas de segurança** na conta da AWS e em uma instância EC2 Linux

⏱️ Duração aproximada: **75 minutos**

## 📖 O cenário

Martha e Frank, da cafeteria, estão preocupados: o **site foi alterado**. Várias pessoas fazem mudanças no site e às vezes causam problemas, mas desta vez parece uma **invasão**. Eles querem saber **o que mudou e quem fez** (e garantir que não aconteça de novo).

| Tarefa | O que acontece |
|---|---|
| **1** | O site parece normal e eu libero o SSH **só para o meu IP** |
| **2** | Crio a trilha do CloudTrail e **logo depois o site é invadido**, com uma regra extra no grupo de segurança |
| **3** | Analiso os logs com **`grep`** e com a **AWS CLI** |
| **4** | Consulto os logs com **SQL no Athena** e identifico o invasor (desafio) |
| **5** | **Removo o acesso** do invasor e **reforço a segurança** |

## 🧠 Conceitos usados

| Conceito | O que é | Neste lab |
|---|---|---|
| **AWS CloudTrail** | **Registra as ações** feitas na conta (quem, o quê, quando e de onde) | Trilha `monitor` |
| **Trilha (*trail*)** | Configuração que entrega os eventos a um **bucket do S3** | Bucket `monitoring####` |
| **Registro de evento** | JSON com `eventName`, `eventTime`, `sourceIPAddress`, `userIdentity`, etc. | Fonte da investigação |
| **`lookup-events`** | Comando da CLI para buscar eventos do CloudTrail | Filtro por tipo de recurso |
| **Amazon Athena** | Consultas **SQL** sobre dados no S3, sem servidor | Consulta aos logs |
| **Grupo de segurança** | Firewall da instância | Teve a porta 22 aberta ao mundo |
| **Usuário IAM** | Identidade da conta AWS | Usuário `chaos` |
| **Usuário do SO** | Usuário do Linux da instância | Usuário `chaos-user` |
| **`sshd_config`** | Configuração do servidor SSH | Autenticação por senha ativada |

---

## 🧩 O que eu fiz

### Tarefa 1: Alterar o grupo de segurança e observar o site

1. Em **EC2 → Instâncias → Café Web Server**, abri o **grupo de segurança** (`WebSecurityGroup`). Só havia **uma regra de entrada**: HTTP na porta 80
2. Adicionei uma regra de **SSH (porta 22)** com origem **Meu IP**

> ⚠️ Conferi que a origem era **`<meu-ip>/32`** e **não `0.0.0.0/0`**. Abrir o SSH para o mundo todo é perigoso.

3. Abri `http://<WebServerIP>/cafe/`: o site estava **normal**, com fotos apropriadas

---

### Tarefa 2: Criar a trilha e ver o site invadido

#### 2.1 Criar a trilha do CloudTrail
Em **CloudTrail → Trails → Create trail**:

| Configuração | Valor |
|---|---|
| Nome da trilha | **`monitor`** (o nome importa para o lab funcionar) |
| Bucket do S3 | **Criar novo**, `monitoring####` (4 dígitos aleatórios) |
| Alias do KMS | Minhas iniciais + `-KMS` (ex.: `xx-KMS`) |
| Eventos de log | Padrão |

#### 2.2 O site violado
Atualizei a página do site (com **Shift + atualizar**, para ignorar o cache de imagens): **a imagem principal tinha sido trocada**. 😬

No EC2, o **grupo de segurança** agora tinha:

| Regra | Origem |
|---|---|
| SSH (22) que **eu criei** | Só o meu IP |
| SSH (22) **extra, que eu não criei** | **`0.0.0.0/0` (qualquer lugar)** |

Alguém abriu uma brecha. O **CloudTrail** vai dizer quem.

---

### Tarefa 3: Analisar os logs com `grep` e com a CLI

#### 3.1 Conectar na instância por SSH
Conectei por SSH na **Café Web Server**, usando a chave do lab (`labsuser.pem` no macOS/Linux, ou `.ppk` com o PuTTY no Windows):

```bash
chmod 400 labsuser.pem
ssh -i labsuser.pem ec2-user@<public-ip>
```

> 🔐 A chave privada **nunca** vai para o repositório nem para prints.

#### 3.3 Baixar e extrair os logs
```bash
mkdir ctraillogs
cd ctraillogs
aws s3 ls                                     # descobre o nome do bucket
aws s3 cp s3://<monitoring####>/ . --recursive
gunzip *.gz
```

> ⏳ O CloudTrail entrega os logs ao S3 **a cada cerca de cinco minutos**. Se o `cp` não baixar nada, é só esperar e repetir.

Os logs ficam em `AWSLogs/<conta>/CloudTrail/<região>/<ano>/<mês>/<dia>/` e terminam em `.json.gz`.

#### 3.4 Analisar com `grep`
Para ler o JSON de forma legível:
```bash
cat <arquivo.json> | python -m json.tool
```

Cada registro tem campos como `awsRegion`, `eventName`, `eventSource`, `eventTime`, `requestParameters`, `sourceIPAddress` e `userIdentity`.

Percorri todos os arquivos filtrando por campo:
```bash
ip=<WebServerIP>

for i in $(ls); do echo $i && cat $i | python -m json.tool | grep sourceIPAddress ; done
for i in $(ls); do echo $i && cat $i | python -m json.tool | grep eventName ; done
```

Muitos eventos eram `Describe*` e `List*` (inofensivos), com alguns `update` ocasionais. Dá certo, mas é **trabalhoso** com muitos registros.

#### 3.5 Analisar com a AWS CLI (`lookup-events`)

```bash
# Logins no console
aws cloudtrail lookup-events --lookup-attributes AttributeKey=EventName,AttributeValue=ConsoleLogin

# Ações em grupos de segurança da conta
aws cloudtrail lookup-events \
  --lookup-attributes AttributeKey=ResourceType,AttributeValue=AWS::EC2::SecurityGroup \
  --output text
```

Os logins no console só mostraram **o meu usuário**: o invasor **não usou o console**.

Depois, descobri o ID do grupo de segurança do servidor e filtrei só os eventos dele:

```bash
region=$(curl http://169.254.169.254/latest/dynamic/instance-identity/document | grep region | cut -d '"' -f4)
sgId=$(aws ec2 describe-instances --filters "Name=tag:Name,Values='Cafe Web Server'" \
  --query 'Reservations[*].Instances[*].SecurityGroups[*].[GroupId]' \
  --region $region --output text)
echo $sgId

aws cloudtrail lookup-events \
  --lookup-attributes AttributeKey=ResourceType,AttributeValue=AWS::EC2::SecurityGroup \
  --region $region --output text | grep $sgId
```

---

### Tarefa 4: Analisar os logs com o Amazon Athena

#### 4.1 Criar a tabela do Athena
Em **CloudTrail → Event history → Create Athena table**, escolhi o bucket `monitoring####` como local de armazenamento.

O `CREATE TABLE` cria **uma coluna para cada campo** do registro JSON e aponta (`LOCATION`) para os dados que **já estão no S3**: só defino o esquema, sem copiar nada.

#### 4.2 Consultar com SQL
No **Athena → Configurações → Gerenciar**, defini o local dos resultados como `s3://monitoring####/results/`. Depois rodei:

```sql
SELECT *
FROM cloudtrail_logs_monitoring####
LIMIT 5;
```

E uma consulta só com as colunas que interessam:

```sql
SELECT useridentity.userName, eventtime, eventsource, eventname, requestparameters
FROM cloudtrail_logs_monitoring####
LIMIT 30;
```

> 💡 `useridentity` é uma **estrutura (*struct*)** e `resources` é uma **lista**, por isso uso `useridentity.userName` para pegar só o nome.

#### Desafio: identificar o invasor
Fui refinando as consultas, com as dicas do lab:

```sql
SELECT useridentity.userName, eventtime, eventsource, eventname,
       sourceipaddress, useragent, requestparameters
FROM cloudtrail_logs_monitoring####
WHERE eventsource = 'ec2.amazonaws.com'
  AND eventname LIKE '%Security%'
ORDER BY eventtime;
```

E uma consulta geral, com todos os usuários ativos no último dia e o que fizeram:

```sql
SELECT DISTINCT useridentity.userName, eventName, eventSource
FROM cloudtrail_logs_monitoring####
WHERE from_iso8601_timestamp(eventtime) > date_add('day', -1, now())
ORDER BY eventSource;
```

**O que o desafio pedia para descobrir:**

| Pergunta | Resposta |
|---|---|
| Quem criou a brecha no grupo de segurança? | O usuário IAM **`chaos`** |
| Em que horário exato? | `<eventTime do registro>` |
| De qual endereço IP? | `<sourceIPAddress do registro>` |
| Como foi feito (console ou programático)? | **Programático**, pela **AWS CLI** (não houve `ConsoleLogin`) |


---

### Tarefa 5: Analisar a invasão e reforçar a segurança

#### 5.1 Expulsar o usuário do sistema operacional

Vi quem fez login no Linux:
```bash
sudo aureport --auth
who
```
Havia um usuário além do `ec2-user`: **`chaos-user`**, **ainda conectado**.

Tentei removê-lo, mas **falhou porque ele estava logado**:
```bash
sudo userdel -r chaos-user
```
A mensagem trouxe o **número do processo** da sessão. Encerrei a sessão dele e tentei de novo:

```bash
sudo kill -9 <ProcNum>
who                              # só o ec2-user deve aparecer
sudo userdel -r chaos-user       # agora funcionou
sudo cat /etc/passwd | grep -v nologin    # confere se não sobrou ninguém suspeito
```

Sobraram apenas os usuários padrão do sistema (`root`, `sync`, `shutdown`, `halt`) e o `ec2-user`.

#### 5.2 Corrigir a segurança do SSH

Como ele conseguiu entrar? Olhei a configuração do SSH:

```bash
sudo ls -l /etc/ssh/sshd_config
```

O arquivo tinha sido **modificado no dia**: preocupante. Abri com o `vi`:

```bash
sudo vi /etc/ssh/sshd_config
```

Na linha 61 a **autenticação por senha estava ativada** (`PasswordAuthentication yes`). Isso permite acesso remoto **sem chave SSH**, só com usuário e senha.

**Correção:**
- Comentei a linha `PasswordAuthentication yes` (adicionando `#`)
- Descomentei `#PasswordAuthentication no`
- Salvei com `:wq` e reiniciei o serviço:

```bash
sudo service sshd restart
```

Depois, no EC2, **apaguei a regra de entrada** que liberava a porta 22 para `0.0.0.0/0` (a do invasor).

> ✅ Agora só entra quem tem a **chave certa** e vem do **IP autorizado**.

#### 5.3 Restaurar o site
```bash
cd /var/www/html/cafe/images/
ls -l
sudo mv Coffee-and-Pastries.backup Coffee-and-Pastries.jpg
```

O invasor havia guardado um **backup** da imagem original, então bastou **renomeá-lo** para restaurar. Recarreguei o site e a imagem original voltou ✅

#### 5.4 Excluir o usuário do IAM
Em **IAM → Usuários**, selecionei **`chaos`** e o **excluí**.

---

## 🧭 Meu método de investigação

1. **Ativar o CloudTrail antes** de precisar dele
2. **Observar o que mudou** (a regra extra do grupo de segurança) para saber **o que procurar**
3. **Começar simples** (`grep`, `lookup-events`) e ir **filtrando** por recurso, evento e usuário
4. **Usar o Athena** quando o volume de logs passa do que dá para ler à mão
5. **Responder às perguntas-chave**: **quem**, **quando**, **de onde** e **como**
6. **Conter** (expulsar o usuário, fechar a porta), **corrigir** (SSH, site) e **limpar** (usuário IAM)
7. **Encerrar o laboratório** ao final

---

## 🧠 O que eu aprendi

- O **CloudTrail registra quem fez o quê, quando e de onde** na conta, e é essencial para **auditoria** e **investigação**
- Os logs chegam ao S3 **em lotes, a cada cerca de cinco minutos**
- Dá para analisar logs com **`grep`**, **`lookup-events`** ou **SQL no Athena**, e o Athena é bem mais prático em grande volume
- O **Athena consulta dados direto no S3**, só com a definição da tabela
- Um evento **sem `ConsoleLogin`** pode indicar acesso **programático** (CLI ou chaves de acesso)
- **Autenticação por senha no SSH** é uma brecha séria, e o recomendado é só **chave SSH**
- Não dá para excluir um usuário do Linux **logado**: primeiro se encerra a sessão
- Uma intrusão pode atingir **a conta (IAM)** e **a instância (SO)**, então é preciso limpar os dois

## ✅ Boas práticas que levo daqui

- **Ativar o CloudTrail em todas as contas**, desde o primeiro dia
- **Nunca abrir o SSH para `0.0.0.0/0`**: restringir a IPs conhecidos ou usar o **Session Manager**
- **Desativar a autenticação por senha** no SSH e usar **chaves**
- Aplicar o **menor privilégio** no IAM, usar **MFA** e **girar/revogar chaves de acesso**
- **Revisar regularmente** usuários, chaves e regras de grupo de segurança
- Configurar **alertas** para mudanças sensíveis (por exemplo, com **CloudWatch/EventBridge**)
- Guardar os logs em um bucket **protegido** e, de preferência, com **validação de integridade**
- **Encerrar o laboratório** ao final para liberar os recursos

---


## 📚 Próximos passos

- [ ] Criar **alarmes** (CloudWatch/EventBridge) para alterações em grupos de segurança
- [ ] Ativar o **AWS Config** para detectar regras de entrada abertas para o mundo
- [ ] Usar o **Amazon GuardDuty** para detectar atividade suspeita
- [ ] Trocar o SSH por **Session Manager** e fechar a porta 22
- [ ] Revisar as permissões do IAM com o **IAM Access Analyzer**
- [ ] Documentar os próximos labs do re/Start neste repositório

---

## 👤 Autor

**Werther Crisley**
🔗 [GitHub](https://github.com/WertherCrisley)