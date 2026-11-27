# 🔢 AWS re/Start — Desafio AWS Lambda: Contador de Palavras

Laboratório de **desafio** do programa **AWS re/Start**, sem passo a passo: o enunciado só diz o que entregar. Criei uma **função Lambda em Python** que **conta as palavras de um arquivo de texto** enviado a um **bucket do Amazon S3** e **informa o resultado por e-mail** usando o **Amazon SNS**, tudo de forma **automática**.

![AWS](https://img.shields.io/badge/AWS-Lambda-FF9900?logo=awslambda&logoColor=white)
![S3](https://img.shields.io/badge/AWS-S3-569A31?logo=amazons3&logoColor=white)
![SNS](https://img.shields.io/badge/AWS-SNS-FF4F8B?logo=amazonaws&logoColor=white)
![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white)
![Status](https://img.shields.io/badge/status-conclu%C3%ADdo-success)

---

## 🎯 Objetivos do laboratório

- **Criar uma função Lambda** para contar o número de palavras em um arquivo de texto
- **Configurar um bucket S3** para invocar a função quando um arquivo de texto for enviado
- **Criar um tópico SNS** para informar a contagem de palavras por e-mail

⏱️ Duração aproximada: **90 minutos**

## 📋 Requisitos do desafio

| Requisito | Como atendi |
|---|---|
| Função Lambda em **Python**, criada pelo Console | Função `wordCountFunction` (Python 3) |
| Resultado por **e-mail** via **SNS** | Tópico SNS com assinatura de e-mail |
| Mensagem: `The word count in the <textFileName> file is nnn.` | Montada no código com o nome do arquivo e a contagem |
| Assunto do e-mail: `Word Count Result` | Parâmetro `Subject` do `publish` |
| Função **invocada automaticamente** no upload ao S3 | Gatilho de evento do S3 na função |
| **Testar** com arquivos de contagens diferentes | Uploads de textos de exemplo |
| Todos os recursos na **mesma Região** | Bucket, tópico e função na mesma Região do lab |
| Usar o perfil `LambdaAccessRole` | O lab não permite criar perfis do IAM |

## 🏗️ Arquitetura

```
Upload do .txt ──► Bucket S3 ──(evento ObjectCreated)──► Função Lambda
                                                              │
                                              lê o arquivo e conta as palavras
                                                              ▼
                                                      Tópico SNS ──► e-mail
                                              "Word Count Result"
```

## 🧠 Conceitos usados

| Conceito | O que é | Neste lab |
|---|---|---|
| **AWS Lambda** | Executa código sem gerenciar servidores | Conta as palavras do arquivo |
| **Amazon S3** | Armazenamento de objetos em buckets | Recebe os arquivos de texto |
| **Notificação de evento do S3** | O bucket aciona um destino quando algo acontece (ex.: upload) | Aciona a função Lambda a cada novo arquivo |
| **Amazon SNS** | Serviço de notificações com tópicos e assinantes | Envia a contagem por e-mail |
| **Perfil do IAM (role)** | Permissões que a função assume ao executar | `LambdaAccessRole` |
| **Variável de ambiente** | Valor de configuração lido pelo código | `topicARN`, com o ARN do tópico |
| **boto3** | SDK da AWS para Python | Acessa o S3 e o SNS no código |

### Permissões do perfil `LambdaAccessRole`

| Política | Para que serve aqui |
|---|---|
| `AWSLambdaBasicExecutionRole` | Gravar logs no **CloudWatch Logs** |
| `AmazonSNSFullAccess` | **Publicar** no tópico SNS |
| `AmazonS3FullAccess` | **Ler** o arquivo do bucket |
| `CloudWatchFullAccess` | Acessar o CloudWatch (métricas e logs) |

> ⚠️ Essas políticas dão **acesso total** aos serviços. É conveniente num lab, mas em produção o ideal é aplicar o **menor privilégio** (só `s3:GetObject` no bucket e `sns:Publish` no tópico).

---

## 🧩 O que eu fiz

### Passo 1: Criar o tópico SNS e assinar o e-mail
Em **SNS → Tópicos → Criar tópico**:

| Configuração | Valor |
|---|---|
| Tipo | **Padrão** |
| Nome | `wordCountTopic` |

Depois:
1. Copiei o **ARN** do tópico
2. Criei uma **assinatura** com protocolo **E-mail** e um endereço meu
3. Confirmei a assinatura pelo e-mail **"Confirmação de assinatura"**

> 💡 Enquanto a assinatura não é confirmada, o status fica **Confirmação pendente** e nenhuma mensagem chega.
> (O envio por **SMS** era opcional e não foi necessário.)

### Passo 2: Criar o bucket S3
Em **S3 → Criar bucket**, na **mesma Região** das outras partes:

| Configuração | Valor |
|---|---|
| Nome | Um nome **globalmente único** (ex.: `word-count-bucket-<sufixo>`) |
| Região | A mesma do lab |
| Demais opções | Padrão (acesso público bloqueado) |

### Passo 3: Criar a função Lambda
Em **Lambda → Funções → Criar função → Criar do zero**:

| Configuração | Valor |
|---|---|
| Nome | `wordCountFunction` |
| Runtime | **Python 3.x** |
| Função de execução | **Usar uma existente** → `LambdaAccessRole` |

**Variável de ambiente** (**Configuração → Variáveis de ambiente**):

| Chave | Valor |
|---|---|
| `topicARN` | ARN do tópico SNS |

**Código** (`lambda_function.py`):

```python
import os
import urllib.parse
import boto3

s3 = boto3.client("s3")
sns = boto3.client("sns")


def lambda_handler(event, context):
    topic_arn = os.environ["topicARN"]

    # O evento do S3 traz o bucket e o nome do arquivo enviado
    registro = event["Records"][0]["s3"]
    bucket = registro["bucket"]["name"]
    nome_arquivo = urllib.parse.unquote_plus(registro["object"]["key"])

    # Lê o conteúdo do arquivo de texto
    objeto = s3.get_object(Bucket=bucket, Key=nome_arquivo)
    texto = objeto["Body"].read().decode("utf-8")

    # split() separa por espaços e quebras de linha
    contagem = len(texto.split())

    mensagem = f"The word count in the {nome_arquivo} file is {contagem}."

    sns.publish(
        TopicArn=topic_arn,
        Subject="Word Count Result",
        Message=mensagem,
    )

    return {"statusCode": 200, "body": mensagem}
```

**Como o código funciona:**

| Trecho | O que faz |
|---|---|
| `event["Records"][0]["s3"]` | Pega do evento o **bucket** e a **chave** (nome) do arquivo |
| `unquote_plus` | Decodifica o nome do arquivo (espaços chegam como `+` e acentos codificados) |
| `get_object(...)` | Lê o arquivo do S3 |
| `len(texto.split())` | Conta as palavras separando por espaços e quebras de linha |
| `sns.publish(...)` | Envia o e-mail com o assunto e a mensagem pedidos |

### Passo 4: Configurar o gatilho do S3
Na função, em **Adicionar gatilho → S3**:

| Configuração | Valor |
|---|---|
| Bucket | O bucket criado no passo 2 |
| Tipos de evento | **Todos os eventos de criação de objeto** (`ObjectCreated`) |
| Sufixo *(opcional)* | `.txt`, para só reagir a arquivos de texto |
| Reconhecimento | Marquei a confirmação do aviso de recursão |

> 💡 O Lambda adiciona automaticamente a **permissão** para o S3 invocar a função.
> ⚠️ O aviso de **recursão** existe porque, se a função gravasse de volta **no mesmo bucket**, ela poderia se acionar em loop. Aqui ela só **lê** o arquivo, então não há risco.

### Passo 5: Testar
1. Enviei ao bucket **vários arquivos `.txt` com quantidades diferentes de palavras**
2. Conferi, para cada um, o e-mail com o assunto **Word Count Result**
3. Comparei o número recebido com a contagem esperada de cada arquivo

Formato do e-mail:

```
Assunto: Word Count Result
The word count in the <nomeDoArquivo>.txt file is nnn.
```

4. Tirei um **screenshot da função** e encaminhei **um dos e-mails** ao instrutor, como pedia o desafio

---

## 🔍 Pontos de atenção

Pontos em que esse tipo de solução costuma dar problema e onde conferir:

| Sintoma | Causa provável | Onde conferir |
|---|---|---|
| Nenhum e-mail chega | Assinatura do SNS **não confirmada** | **SNS → Assinaturas** (status) |
| Função não é acionada no upload | Gatilho mal configurado ou **Região diferente** do bucket | **Lambda → Gatilhos** e a Região dos recursos |
| `KeyError: 'topicARN'` | **Variável de ambiente** ausente | **Configuração → Variáveis de ambiente** |
| `AccessDenied` ao ler o arquivo | Perfil sem permissão no S3 | Perfil da função (`LambdaAccessRole`) |
| Erro ao ler arquivos com espaço ou acento no nome | Nome do objeto **codificado** no evento | Uso de `unquote_plus` no código |
| Timeout na primeira execução | Inicialização + tempo limite padrão de **3 s** | **Configuração geral → Tempo limite** |

> Em qualquer falha, o **CloudWatch Logs** (grupo `/aws/lambda/wordCountFunction`) mostra o erro e o que a função imprimiu.

---

## 🧭 Meu método de trabalho

1. **Ler o enunciado** e transformar cada exigência em um item verificável
2. **Criar primeiro o que a função depende** (tópico SNS e bucket) e depois a função
3. **Guardar o ARN** do tópico e passá-lo por **variável de ambiente**, sem fixá-lo no código
4. **Ligar o gatilho** só com a função pronta
5. **Testar com mais de um arquivo** e conferir se a contagem bate
6. **Consultar os logs** quando algo não acontece
7. **Encerrar o laboratório** ao final

---

## 🧠 O que eu aprendi

- Como **ligar o S3 ao Lambda** com notificações de evento, para reagir automaticamente a uploads
- O evento do S3 traz **bucket** e **nome do objeto**, e o nome vem **codificado**
- Como **ler um objeto do S3 e publicar no SNS** com o **boto3**
- Usar **variável de ambiente** deixa o código mais flexível do que fixar o ARN
- Um desafio sem passo a passo exige **ler a documentação** e **dividir o problema em partes**
- Cuidado com a **recursão** quando uma função escreve no mesmo bucket que a aciona

## ✅ Boas práticas que levo daqui

- Criar todos os recursos **na mesma Região**
- Usar **menor privilégio** nos perfis em ambientes reais
- **Não fixar valores** (como ARNs) no código
- Filtrar o gatilho por **sufixo** (`.txt`) para não processar arquivos indesejados
- **Testar com entradas variadas** (arquivos pequenos, grandes, com acento e espaço no nome)
- **Encerrar o laboratório** ao final para liberar os recursos

---



## 📚 Próximos passos

- [ ] Reescrever o perfil com **menor privilégio** (só `s3:GetObject` e `sns:Publish`)
- [ ] Tratar **erros** (arquivo vazio, codificação diferente de UTF-8, vários registros no evento)
- [ ] Enviar o resultado também por **SMS** (parte opcional do desafio)
- [ ] Criar a infraestrutura com **AWS CloudFormation** ou **AWS SAM**
- [ ] Adicionar **alarmes do CloudWatch** para falhas da função
- [ ] Documentar os próximos labs do re/Start neste repositório

---

## 👤 Autor

**Werther Crisley**
🔗 [GitHub](https://github.com/WertherCrisley)