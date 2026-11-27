# 🛠️ AWS re/Start — Solução de Problemas do CloudFormation

Atividade prática do programa **AWS re/Start** em que, no papel de **Sofia**, fiz uma **prova de conceito de infraestrutura como código** e pratiquei **diagnosticar falhas do AWS CloudFormation**. Pratiquei **JMESPath**, investiguei uma pilha que **falhava e fazia rollback**, achei a causa nos **logs da instância**, detectei **desvio de configuração (*drift*)** e resolvi uma **exclusão de pilha que falhava**, tudo pela **AWS CLI**.

![AWS](https://img.shields.io/badge/AWS-CloudFormation-FF4F8B?logo=amazonaws&logoColor=white)
![CLI](https://img.shields.io/badge/AWS-CLI-232F3E?logo=amazonaws&logoColor=white)
![JMESPath](https://img.shields.io/badge/JMESPath-%2D%2Dquery-4479A1)
![IaC](https://img.shields.io/badge/Infra-como%20C%C3%B3digo-232F3E)
![Status](https://img.shields.io/badge/status-conclu%C3%ADdo-success)

---

## 🎯 Objetivos da atividade

- **Praticar o JMESPath** para consultar documentos JSON
- **Solucionar a implantação** de uma pilha do CloudFormation pela AWS CLI
- **Analisar logs** de uma instância EC2 Linux para achar a causa de uma falha no `create-stack`
- **Solucionar uma falha** no `delete-stack`

⏱️ Duração aproximada: **75 minutos**

## 📖 O cenário

A Sofia vai desenvolver **infraestrutura como código** para a cafeteria. Como primeira tentativa, a Olivia sugeriu uma **prova de conceito (POC)**: implantar um **servidor web** em uma **VPC personalizada** usando um **modelo do CloudFormation**. Para isso, ela precisa saber **diagnosticar** quando a implantação dá errado.

| Tarefa | O que acontece |
|---|---|
| **1** | Praticar **JMESPath** no site `jmespath.org` |
| **2** | A **criação da pilha falha** e eu diagnostico e corrijo |
| **3** | Altero um recurso **à mão** e uso a **detecção de desvio** |
| **4** | A **exclusão da pilha falha**, e o desafio é excluí-la **mantendo o bucket e o arquivo** |

## 🧠 Conceitos usados

| Conceito | O que é | Neste lab |
|---|---|---|
| **Pilha (*stack*)** | Conjunto de recursos gerenciados juntos pelo CloudFormation | `myStack` |
| **`WaitCondition` / `WaitHandle`** | O CloudFormation **espera um sinal** (por ex., do `userdata`) antes de seguir | Espera o `userdata` terminar |
| **Rollback** | Se algo falha, o CloudFormation **desfaz** tudo | Status `ROLLBACK_COMPLETE` |
| **`--on-failure DO_NOTHING`** | Em falha, **não desfaz**: os recursos ficam para eu investigar | Permitiu ver os logs |
| **`userdata`** | Script que roda **na primeira inicialização** da instância | Instala o Apache |
| **`cloud-init`** | Serviço que executa o `userdata` | Log em `/var/log/cloud-init-output.log` |
| **Detecção de desvio (*drift*)** | Descobre recursos **alterados fora do CloudFormation** | Grupo de segurança `MODIFIED` |
| **`--retain-resources`** | Mantém recursos ao excluir uma pilha em `DELETE_FAILED` | Solução do desafio |
| **JMESPath** | Linguagem de consulta para JSON | `--query` dos comandos |

---

## 🧩 O que eu fiz

### Tarefa 1: Praticar JMESPath

No `jmespath.org`, usei o documento de sobremesas (`desserts`) e fui evoluindo a expressão (**sem apertar ENTER**, para não recarregar a página):

| Expressão | O que retorna |
|---|---|
| `desserts` | Toda a lista |
| `desserts[1]` | O **segundo** elemento (a contagem começa em **0**) |
| `desserts[0].name` | O nome do primeiro (`Chocolate cake`) |
| `desserts[0].[name,price]` | **Lista** com nome e preço do primeiro |
| `desserts[].name` | O nome de **todos** os elementos |
| `desserts[?name=='Carrot cake']` | **Filtra** pelo nome, sem precisar do índice |

Depois, com o documento de recursos de uma pilha, escrevi a expressão para pegar o `LogicalResourceId` da instância EC2:

```
StackResources[?ResourceType == 'AWS::EC2::Instance'].LogicalResourceId
```

> 💡 Essas expressões são as mesmas do `--query` da AWS CLI, que uso no resto da atividade.

---

### Tarefa 2: Solucionar problemas de uma pilha

#### 2.1 e 2.2 Conectar na CLI Host e configurar a CLI
Conectei por SSH na **CLI Host** (instância na `VPC2`) e configurei a CLI:

```bash
chmod 400 labsuser.pem
ssh -i labsuser.pem ec2-user@<CliHostIP>

curl http://169.254.169.254/latest/dynamic/instance-identity/document | grep region
aws configure
```

> 🔐 A chave privada e as credenciais do lab **nunca** vão para o repositório nem para prints.

---

## 🔧 Troubleshooting

### Problema #1: a criação da pilha falha e tudo é desfeito

**Tentei criar a pilha** com o `template1.yaml` (VPC, instância `Web Server`, `WaitCondition`/`WaitHandle`, bucket do S3 e grupo de segurança `WebServerSG`):

```bash
aws cloudformation create-stack \
  --stack-name myStack \
  --template-body file://template1.yaml \
  --capabilities CAPABILITY_NAMED_IAM \
  --parameters ParameterKey=KeyName,ParameterValue=vockey
```

Acompanhei os recursos de 5 em 5 segundos:

```bash
watch -n 5 -d \
aws cloudformation describe-stack-resources \
  --stack-name myStack \
  --query 'StackResources[*].[ResourceType,ResourceStatus]' \
  --output table
```

**O que observei:** quase todos os recursos foram criados e, **de repente, começaram a ser excluídos**. O status da pilha passou por `CREATE_FAILED` → `ROLLBACK_IN_PROGRESS` → `ROLLBACK_COMPLETE`.

**Como raciocinei:**

| Pergunta | Raciocínio |
|---|---|
| O que falhou? | Filtrei os **eventos de falha** da pilha |
| Por quê? | O `ResourceStatusReason` mostrou que o **`WaitCondition` expirou** |
| O que isso significa? | O `WaitCondition` espera um **sinal no fim do `userdata`**, e ele **nunca chegou**: provável erro no `userdata` |
| Onde ver o erro? | No log do `cloud-init` da instância... mas o **rollback já excluiu a instância** |

```bash
aws cloudformation describe-stack-events \
  --stack-name myStack \
  --query "StackEvents[?ResourceStatus == 'CREATE_FAILED']"
```

> **Lição:** por padrão, se **um recurso falha**, o CloudFormation **desfaz a pilha inteira**, inclusive a evidência de que eu precisava.

**Limpeza:** a pilha em `ROLLBACK_COMPLETE` **continua existindo** (sem recursos), então a excluí:
```bash
aws cloudformation delete-stack --stack-name myStack
```

---

### Problema #2: investigar sem perder as evidências

**Solução:** criar a pilha de novo, mas **sem rollback**:

```bash
aws cloudformation create-stack \
  --stack-name myStack \
  --template-body file://template1.yaml \
  --capabilities CAPABILITY_NAMED_IAM \
  --on-failure DO_NOTHING \
  --parameters ParameterKey=KeyName,ParameterValue=vockey
```

Com `--on-failure DO_NOTHING`, quando o `WaitCondition` falhou, os **outros recursos ficaram em `CREATE_COMPLETE`** e a pilha ficou em **`CREATE_FAILED`**, **sem desfazer nada**. Confirmei que era o mesmo erro (`WaitCondition` expirou).

**Entrar na instância e olhar os logs:**

```bash
aws ec2 describe-instances \
  --filters "Name=tag:Name,Values='Web Server'" \
  --query 'Reservations[].Instances[].[State.Name,PublicIpAddress]'
```

Conectei por SSH no `Web Server` (o prompt mostra `web-server`) e li o final do log do `cloud-init`:

```bash
tail -50 /var/log/cloud-init-output.log
```

**O que achei:**

| Evidência | Onde |
|---|---|
| `No package http available` | Poucas linhas acima do fim do log |
| `Failed running /var/lib/cloud/instance/scripts/part-001` | Aviso do `util.py` |

Depois, vi o script que falhou:
```bash
sudo cat /var/lib/cloud/instance/scripts/part-001
```

O `part-001` é **todo o conteúdo do `userdata`** do modelo. A **primeira linha** (`#!...`) tem a opção **`-e`**, que faz o script **parar na hora** se qualquer comando falhar.

**Causa raiz:** o `userdata` tentou instalar um pacote chamado **`http`**, que **não existe** (o Apache se chama **`httpd`**). O `yum install` falhou, o `-e` interrompeu o script, o **sinal de sucesso nunca foi enviado** e o **`WaitCondition` expirou**, derrubando a pilha.

> **Lição:** `WaitCondition` + `-e` garantem que o `userdata` **só é considerado concluído se todos os comandos funcionarem**. Um erro de digitação no nome do pacote foi o suficiente para falhar tudo.

#### Corrigir e recriar

**1. Corrigir o modelo** (linha 128, na seção `UserData` da instância), trocando `http` por `httpd`:
```bash
vim template1.yaml          # :128, a, editar, ESC, :wq
cat template1.yaml | grep httpd
```
O `grep` mostrou **três linhas**, a primeira com `yum install -y httpd` ✅

**2. Excluir a pilha com falha** e esperar sumir:
```bash
aws cloudformation delete-stack --stack-name myStack
```

**3. Criar de novo**, com `--on-failure DO_NOTHING`, e acompanhar:
```bash
aws cloudformation create-stack \
  --stack-name myStack \
  --template-body file://template1.yaml \
  --capabilities CAPABILITY_NAMED_IAM \
  --on-failure DO_NOTHING \
  --parameters ParameterKey=KeyName,ParameterValue=vockey

aws cloudformation describe-stacks --stack-name myStack --output table
```

**Resultado:** `StackStatus` = **`CREATE_COMPLETE`**. Nos **`Outputs`** vieram o **IP público** do servidor e o **nome do bucket do S3**. Abri o IP no navegador e apareceu **"Hello from your web server!"** ✅

---

### Tarefa 3: Modificações manuais e detecção de desvio

#### 3.1 Alterar o grupo de segurança à mão
No **EC2 → Web Server → Segurança → `WebServerSG` → Editar regras de entrada**, mudei a origem do **SSH (22)** de `0.0.0.0/0` para **Meu IP**. Essa mudança foi feita **fora do CloudFormation**.

#### 3.2 Adicionar um objeto ao bucket
```bash
bucketName=$(aws cloudformation describe-stacks \
  --stack-name myStack \
  --query "Stacks[*].Outputs[?OutputKey == 'BucketName'].[OutputValue]" \
  --output text)
echo "bucketName = "$bucketName

touch myfile
aws s3 cp myfile s3://$bucketName/
aws s3 ls $bucketName/
```

#### 3.3 Detectar o desvio
```bash
aws cloudformation detect-stack-drift --stack-name myStack
aws cloudformation describe-stack-drift-detection-status --stack-drift-detection-id <driftId>
```
A saída mostrou **`"StackDriftStatus": "DRIFTED"`**.

Para ver só o que importa, uma consulta com tabela:
```bash
aws cloudformation describe-stack-resources \
  --stack-name myStack \
  --query 'StackResources[*].[ResourceType,ResourceStatus,DriftInformation.StackResourceDriftStatus]' \
  --output table
```

| Recurso | Status de desvio |
|---|---|
| Recursos verificados | **`IN_SYNC`** |
| **Grupo de segurança** que eu alterei | **`MODIFIED`** |
| **Bucket** (que recebeu um arquivo) | **`IN_SYNC`** |

> 💡 **Adicionar arquivos a um bucket não conta como desvio.** Só alterar **propriedades** do bucket contaria.

Detalhes do recurso modificado:
```bash
aws cloudformation describe-stack-resource-drifts \
  --stack-name myStack \
  --stack-resource-drift-status-filters MODIFIED
```
A seção **`PropertyDifferences`** mostrou que a porta 22 agora está aberta **só para o meu IP**, e não para `0.0.0.0/0`, como no modelo.

**Tentei atualizar a pilha** com o mesmo modelo e **deu erro** (esperado): o `update-stack` **não corrige o desvio sozinho**. A correção é manual (reverter a alteração) ou **atualizar o modelo** para refletir o que se quer.

> **Lição:** o certo é **alterar o modelo e rodar `update-stack`**, e não mexer à mão em recursos gerenciados pelo CloudFormation.

---

### Tarefa 4: A exclusão da pilha falha

```bash
aws cloudformation delete-stack --stack-name myStack
```

Acompanhando os recursos, **quase todos foram excluídos**, mas **o bucket do S3 não**. A pilha ficou em **`DELETE_FAILED`**, com o motivo:

```
The following resource(s) failed to delete: [MyBucket]
```

**Por quê?** O CloudFormation **não exclui um bucket que tenha objetos**, para evitar **perda acidental de dados**.

#### Desafio: excluir a pilha **mantendo o bucket e o arquivo**

Excluir ou mover o arquivo seria uma saída, mas não serve se outros sistemas **dependem do bucket e do seu conteúdo**.

**Raciocínio:**

| Pergunta | Raciocínio |
|---|---|
| Existe opção para **manter recursos** na exclusão? | Sim: **`--retain-resources`** do `delete-stack`, usado em pilhas em **`DELETE_FAILED`** |
| O que preciso informar? | O **ID lógico** do bucket |
| Como achar o ID lógico? | Com `describe-stack-resources` (o próprio erro já mostra: `MyBucket`) |

**ID lógico do bucket** (bônus, com JMESPath):
```bash
aws cloudformation describe-stack-resources \
  --stack-name myStack \
  --query "StackResources[?ResourceType=='AWS::S3::Bucket'].LogicalResourceId" \
  --output text
```

**Excluir a pilha mantendo o bucket**, com a saída de um comando alimentando o outro:
```bash
aws cloudformation delete-stack \
  --stack-name myStack \
  --retain-resources $(aws cloudformation describe-stack-resources \
    --stack-name myStack \
    --query "StackResources[?ResourceType=='AWS::S3::Bucket'].LogicalResourceId" \
    --output text)
```

**Resultado:** a pilha foi para **`DELETE_COMPLETE`**, e o **bucket continuou existindo**, com o `myfile` dentro ✅

> 💡 O recurso mantido **deixa de ser gerenciado** pela pilha: depois, é preciso cuidar dele à mão (ou importá-lo para outra pilha).

---

## 🧭 Meu método de troubleshooting

1. **Ler o status e o motivo** da pilha (`describe-stacks`, `describe-stack-events` filtrando `CREATE_FAILED`)
2. **Achar o recurso que falhou primeiro** (aqui, o `WaitCondition`) e entender o que ele espera
3. **Preservar as evidências** (`--on-failure DO_NOTHING`) para poder investigar
4. **Ir aos logs** da instância (`cloud-init-output.log`) e ao script executado (`part-001`)
5. **Corrigir a causa raiz** no modelo e **recriar** a pilha
6. **Testar de ponta a ponta** (abrir o site)
7. **Usar a detecção de desvio** para achar mudanças manuais
8. **Encerrar o laboratório** ao final

---

## 🧠 O que eu aprendi

- Por padrão, o CloudFormation faz **rollback** e **apaga as evidências**. O **`--on-failure DO_NOTHING`** preserva os recursos para investigar
- Uma pilha em **`ROLLBACK_COMPLETE`** **ainda precisa ser excluída**
- O **`WaitCondition`** com um `userdata` em modo **`-e`** garante que o script só "termine" se **tudo** funcionar
- Os logs do **`cloud-init`** (`/var/log/cloud-init-output.log`) mostram **por que o `userdata` falhou**
- A **detecção de desvio** mostra o que mudou **fora do CloudFormation** (`IN_SYNC` ou `MODIFIED`), e o **`update-stack` não conserta sozinho**
- Colocar arquivos em um bucket **não** é desvio, mas mudar suas **propriedades** é
- O CloudFormation **não exclui buckets com objetos** e dá para contornar com **`--retain-resources`**
- Saber **filtrar com `--query` (JMESPath)** acelera muito a investigação

## ✅ Boas práticas que levo daqui

- **Alterar sempre o modelo** e rodar `update-stack`, em vez de editar recursos à mão
- Usar **`--on-failure DO_NOTHING`** só para **depurar** (em produção, o rollback costuma ser desejável) e **limpar** depois
- Usar **`WaitCondition`** para garantir que a inicialização da instância deu certo
- **Validar nomes de pacotes** e comandos do `userdata` antes de implantar
- **Rodar a detecção de desvio** de tempos em tempos
- **Proteger dados importantes** (buckets) com `DeletionPolicy: Retain` no modelo
- **Excluir pilhas e recursos de teste** e **encerrar o laboratório** ao final

---

## 📚 Próximos passos

- [ ] Usar `DeletionPolicy: Retain` (ou `Snapshot`) no modelo para recursos importantes
- [ ] Validar o modelo antes de implantar (`aws cloudformation validate-template` e `cfn-lint`)
- [ ] Usar **conjuntos de alterações (*change sets*)** antes de atualizar a pilha
- [ ] Usar o **`cfn-signal`** com o `WaitCondition` para sinalizar sucesso e falha de forma explícita
- [ ] Automatizar a **detecção de desvio** (AWS Config ou EventBridge)
- [ ] Documentar os próximos labs do re/Start neste repositório

---

## 👤 Autor

**Werther Crisley**
🔗 [GitHub](https://github.com/WertherCrisley)