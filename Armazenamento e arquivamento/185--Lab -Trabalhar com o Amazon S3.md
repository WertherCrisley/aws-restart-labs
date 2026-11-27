# 🪣 AWS re/Start — Trabalhando com o Amazon S3

Laboratório prático do programa **AWS re/Start** em que montei uma **solução segura de compartilhamento de arquivos** no **Amazon S3** para um usuário externo (uma empresa de mídia que fornece as imagens dos produtos da cafeteria). Criei o bucket pela **AWS CLI**, revisei as **permissões do IAM**, testei o que o usuário **pode e não pode** fazer e configurei **notificações de evento por e-mail** com o **Amazon SNS** sempre que o conteúdo do bucket mudar.

![AWS](https://img.shields.io/badge/AWS-S3-569A31?logo=amazons3&logoColor=white)
![IAM](https://img.shields.io/badge/AWS-IAM-DD344C?logo=amazonaws&logoColor=white)
![SNS](https://img.shields.io/badge/AWS-SNS-FF4F8B?logo=amazonaws&logoColor=white)
![CLI](https://img.shields.io/badge/AWS-CLI-232F3E?logo=amazonaws&logoColor=white)
![Status](https://img.shields.io/badge/status-conclu%C3%ADdo-success)

---

## 🎯 Objetivos do laboratório

- **Usar os comandos `s3` e `s3api`** da AWS CLI para criar e configurar um bucket do S3
- **Verificar as permissões de gravação** de um usuário no bucket
- **Configurar a notificação de eventos** em um bucket do S3

⏱️ Duração aproximada: **90 minutos**

## 🏗️ Arquitetura

O usuário IAM **`mediacouser`** representa a empresa de mídia e já foi criado com as permissões certas para **adicionar, alterar ou excluir imagens** no bucket.

| Passo | O que acontece |
|---|---|
| 1 | Um representante da empresa de mídia entra no Console como `mediacouser` para enviar, alterar ou excluir imagens |
| 2 | Alternativamente, o `mediacouser` usa a **AWS CLI** para alterar o conteúdo do bucket |
| 3 | O S3 detecta a mudança e **publica uma notificação** no tópico SNS `s3NotificationTopic` |
| 4 | O administrador inscrito no tópico **recebe um e-mail** com os detalhes da mudança |

```
 mediacouser ──(Console ou CLI)──► Bucket S3 (cafe-xxxnnn, prefixo images/)
                                        │  evento ObjectCreated / ObjectRemoved
                                        ▼
                              Tópico SNS: s3NotificationTopic ──► e-mail do administrador
```

> ℹ️ Em implementações reais, usuários externos normalmente **não** têm acesso direto à CLI Host, como o diagrama mostra neste lab.

## 🧠 Conceitos usados

| Conceito | O que é | Neste lab |
|---|---|---|
| **Bucket do S3** | Contêiner de objetos, com **nome único global** | `cafe-xxxnnn` |
| **Prefixo** | "Pasta" lógica dentro do bucket | `images/` |
| **Usuário IAM** | Identidade com credenciais próprias | `mediacouser` |
| **Grupo IAM** | Conjunto de usuários que **herdam** as mesmas permissões | `mediaco` |
| **Política do IAM** | Documento JSON com permissões | `mediaCoPolicy` |
| **Menor privilégio** | Dar só as permissões necessárias | Acesso só a `images/*` |
| **Notificação de evento do S3** | O bucket avisa um destino quando algo acontece | Para o tópico SNS |
| **Política de acesso do tópico SNS** | Define quem pode publicar no tópico | Permite o S3 publicar |
| **`s3` vs `s3api`** | `s3` são comandos de alto nível, `s3api` dá acesso direto à API | `mb`/`sync`/`ls` e `put-object`/`get-object` |

---

## 🧩 O que eu fiz

### Tarefa 1: Conectar na CLI Host e configurar a CLI

1. Em **Detalhes → Mostrar**, copiei `AccessKey` e `SecretKey`
2. Conectei na **CLI Host** pelo **EC2 Instance Connect**
3. Configurei a CLI:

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

### Tarefa 2: Criar e inicializar o bucket

**1. Criar o bucket** (o nome começa com `cafe-` e **não pode ter letras maiúsculas**):
```bash
aws s3 mb s3://<cafe-xxxnnn> --region 'us-west-2'
```

**2. Enviar as imagens iniciais** para o prefixo `images/`:
```bash
aws s3 sync ~/initial-images/ s3://<cafe-xxxnnn>/images
```

**3. Conferir** a quantidade e o tamanho dos arquivos:
```bash
aws s3 ls s3://<cafe-xxxnnn>/images/ --human-readable --summarize
```

---

### Tarefa 3: Revisar as permissões do IAM

#### 3.1 Grupo `mediaco`
No **IAM → Grupos de usuários → mediaco → Permissões**:

| Política | O que faz |
|---|---|
| `IAMUserChangePassword` | Permite ao usuário **trocar a própria senha** |
| `mediaCoPolicy` | Define o acesso ao S3, em três declarações (abaixo) |

| `Sid` da declaração | Permissão |
|---|---|
| `AllowGroupToSeeBucketListInTheConsole` | **Ver a lista de buckets** da conta no console |
| `AllowRootLevelListingOfTheBucket` | **Listar os objetos de primeiro nível** do bucket `cafe-*` |
| `AllowUserSpecificActionsOnlyInTheSpecificPrefix` | `GetObject`, `PutObject` e `DeleteObject` **somente em `cafe-*/images/*`** (mais duas ações ligadas a versões) |

> 💡 É o **menor privilégio** na prática: ler, gravar e excluir **só dentro de `images/`**, sem mexer nas permissões do bucket.

#### 3.2 Usuário `mediacouser`
- Em **Permissões**, vi as **duas políticas herdadas do grupo** `mediaco`
- Em **Grupos**, confirmei que ele é membro de `mediaco`
- Em **Credenciais de segurança**, **criei uma chave de acesso** (caso de uso **CLI**) e baixei o `.csv`
- Copiei o **link de login do console**

#### 3.3 Testar as permissões como `mediacouser`
Entrei no Console como `mediacouser` em um **navegador diferente** (ou janela anônima), **sem sair** da sessão original:

| Teste | Esperado | Resultado |
|---|---|---|
| **Ver** `images/Donuts.jpg` | Funciona | ✅ A imagem abriu |
| **Fazer upload** de uma imagem em `images/` | Funciona | ✅ Upload concluído |
| **Excluir** `Cup-of-Hot-Chocolate.jpg` | Funciona | ✅ Objeto excluído |
| **Abrir a aba Permissões** do bucket | **Negado** | ✅ "Permissões insuficientes" |
| **Enviar para a raiz** do bucket | **Negado** | ✅ Falhou, como esperado |

> 🔐 A senha do `mediacouser` é do lab e **fica fora do README**. Em ambientes reais, use **senhas fortes e MFA**.

Os testes confirmam que o usuário faz o que precisa **e nada além disso**.

---

### Tarefa 4: Configurar as notificações de eventos

#### 4.1 Criar e configurar o tópico SNS
No **SNS → Tópicos → Criar tópico**: tipo **Padrão**, nome **`s3NotificationTopic`**. Copiei o **ARN** do tópico.

Depois, editei a **política de acesso** do tópico para **permitir que o bucket publique** nele:

```json
{
  "Version": "2008-10-17",
  "Id": "S3PublishPolicy",
  "Statement": [
    {
      "Sid": "AllowPublishFromS3",
      "Effect": "Allow",
      "Principal": { "Service": "s3.amazonaws.com" },
      "Action": "SNS:Publish",
      "Resource": "<ARN do s3NotificationTopic>",
      "Condition": {
        "ArnLike": { "aws:SourceArn": "arn:aws:s3:*:*:<cafe-xxxnnn>" }
      }
    }
  ]
}
```

> 💡 A condição `aws:SourceArn` garante que **só este bucket** consiga publicar no tópico.

Em seguida, **criei a assinatura**: protocolo **E-mail**, com um e-mail meu, e **confirmei** pelo link do e-mail **"Confirmação de assinatura"**.

#### 4.2 Configurar a notificação no bucket
Criei o arquivo `s3EventNotification.json` com o `vi`:

```json
{
  "TopicConfigurations": [
    {
      "TopicArn": "<ARN do s3NotificationTopic>",
      "Events": ["s3:ObjectCreated:*", "s3:ObjectRemoved:*"],
      "Filter": {
        "Key": {
          "FilterRules": [
            { "Name": "prefix", "Value": "images/" }
          ]
        }
      }
    }
  ]
}
```

| Trecho | Significado |
|---|---|
| `Events` | Avisar quando um objeto for **criado** ou **removido** |
| `Filter` / `prefix` | Só para objetos com o prefixo **`images/`** |

E associei ao bucket:
```bash
aws s3api put-bucket-notification-configuration \
  --bucket <cafe-xxxnnn> \
  --notification-configuration file://s3EventNotification.json
```

Pouco depois chegou um e-mail com o evento **`s3:TestEvent`**: o próprio S3 manda esse **teste** para confirmar que a configuração funciona.

---

### Tarefa 5: Testar as notificações

Reconfigurei a CLI com as **credenciais do `mediacouser`** (do `.csv` baixado), para testar como o usuário externo:

```bash
aws configure
```

| Teste | Comando | Resultado |
|---|---|---|
| **PUT** (enviar imagem) | `aws s3api put-object --bucket <cafe-xxxnnn> --key images/Caramel-Delight.jpg --body ~/new-images/Caramel-Delight.jpg` | Retornou a **ETag** e chegou e-mail com `eventName: ObjectCreated:Put` |
| **GET** (baixar imagem) | `aws s3api get-object --bucket <cafe-xxxnnn> --key images/Donuts.jpg Donuts.jpg` | Funcionou, **sem e-mail** (a configuração só avisa criação e exclusão) |
| **DELETE** (excluir imagem) | `aws s3api delete-object --bucket <cafe-xxxnnn> --key images/Strawberry-Tarts.jpg` | Chegou e-mail com `eventName: ObjectRemoved:Delete` |
| **Não autorizado** | `aws s3api put-object-acl --bucket <cafe-xxxnnn> --key images/Donuts.jpg --acl public-read` | **`AccessDenied`**, como esperado |

> 💡 O e-mail traz a **chave do objeto** (`images/...`) e o **tipo de evento**, o que permite ao administrador acompanhar tudo que a empresa de mídia faz.

<!--
✏️ COMPLETE COM O QUE VOCÊ VIU NO SEU LAB (opcional):
- O nome do bucket e o e-mail que você usou (sem expor dados pessoais)
- Se algum e-mail demorou ou caiu no spam
- Qualquer erro e como resolveu
-->

---

## 🧭 Meu método de trabalho

1. **Criar a base primeiro** (bucket e imagens) e só depois mexer em permissões e eventos
2. **Ler as políticas do IAM** para entender o que cada declaração permite
3. **Testar o que deve funcionar** e também **o que deve ser negado**
4. **Dar ao S3 permissão para publicar** no SNS *antes* de configurar a notificação
5. **Confirmar a assinatura** do e-mail e usar o evento de teste para validar
6. **Testar de ponta a ponta** com as credenciais do usuário real
7. **Encerrar o laboratório** ao final

---

## 🧠 O que eu aprendi

- Como **criar e configurar um bucket** com `s3` e `s3api`
- O **menor privilégio** na prática: um usuário com acesso a **um prefixo**, e não ao bucket todo
- Usuários herdam as permissões do **grupo**, o que facilita gerenciar vários usuários
- Testar **também os casos negados** é parte de validar a segurança
- A **notificação de evento** exige dois lados: a **política de acesso do tópico** e a **configuração no bucket**
- Dá para **filtrar eventos por prefixo** e por tipo (`ObjectCreated`, `ObjectRemoved`)
- O S3 manda um **`s3:TestEvent`** quando a notificação é configurada
- Operações de leitura (`GET`) **não** geram notificação, se não forem incluídas nos eventos

## ✅ Boas práticas que levo daqui

- Aplicar o **menor privilégio** nas políticas
- Dar acesso por **grupo**, e não usuário por usuário
- Usar **senhas fortes**, **MFA** e **trocar chaves de acesso** periodicamente (e nunca deixá-las em repositórios)
- Restringir quem pode publicar no SNS com **`aws:SourceArn`**
- **Validar as permissões** testando tanto o que deve funcionar quanto o que deve falhar
- **Monitorar mudanças** em buckets com notificações
- **Encerrar o laboratório** ao final para liberar os recursos

---


## 📚 Próximos passos

- [ ] Criar a mesma solução com **AWS CloudFormation**
- [ ] Reescrever a política com **mais restrições** (por exemplo, só tipos de arquivo de imagem)
- [ ] Trocar a notificação por e-mail por uma **função Lambda** que processe os eventos
- [ ] Ativar **versionamento** e **criptografia** no bucket
- [ ] Usar **Amazon EventBridge** para eventos do S3
- [ ] Documentar os próximos labs do re/Start neste repositório

---

## 👤 Autor

**Werther Crisley**
🔗 [GitHub](https://github.com/WertherCrisley)