# 🪣 AWS re/Start — Desafio Amazon S3

Laboratório de **desafio** do programa **AWS re/Start**, sem passo a passo: o enunciado só diz o que entregar. Criei um **bucket do Amazon S3**, enviei um **objeto**, confirmei que ele **não era acessível** pelo navegador, depois o tornei **público (só o objeto, não o bucket)**, acessei pelo navegador e **listei o conteúdo do bucket pela AWS CLI**.

![AWS](https://img.shields.io/badge/AWS-S3-569A31?logo=amazons3&logoColor=white)
![CLI](https://img.shields.io/badge/AWS-CLI-232F3E?logo=amazonaws&logoColor=white)
![IAM](https://img.shields.io/badge/AWS-IAM-DD344C?logo=amazonaws&logoColor=white)
![Status](https://img.shields.io/badge/status-conclu%C3%ADdo-success)

---

## 🎯 Objetivos do laboratório

- **Criar um bucket do S3**
- **Fazer upload de um objeto** para o bucket
- **Acessar o objeto** pelo navegador
- **Listar o conteúdo do bucket** com a AWS CLI

⏱️ Duração aproximada: **45 minutos**

## 📋 Requisitos do desafio

| Requisito | Como atendi |
|---|---|
| Criar um bucket do S3 | `aws s3api create-bucket` |
| Fazer upload de um objeto | `aws s3 cp` |
| **Testar** o acesso pelo navegador antes de liberar | URL do objeto retornou **Access Denied (403)** |
| Tornar **o objeto (não o bucket)** público | Política do bucket que libera **só aquele objeto** |
| Acessar o objeto pelo navegador | URL pública do objeto abriu |
| Listar o conteúdo pela CLI | `aws s3 ls` |
| Capturar **screenshots** para o instrutor | Prints de cada etapa |

## 🧠 Conceitos usados

| Conceito | O que é | Neste lab |
|---|---|---|
| **Amazon S3** | Armazenamento de **objetos** em buckets | Bucket com o objeto de teste |
| **Bucket** | "Contêiner" de objetos, com **nome único global** | `meu-bucket-<sufixo>` |
| **Objeto** | Um arquivo e seus metadados, identificado por uma **chave** | Arquivo enviado |
| **Block Public Access** | Trava que **impede acesso público** por padrão | Precisou ser ajustada |
| **Política de bucket** | Documento JSON que define quem pode fazer o quê | Libera `s3:GetObject` de **um objeto** |
| **ARN** | Identificador único de um recurso da AWS | `arn:aws:s3:::bucket/objeto` |
| **ACL de objeto** | Forma antiga de controlar acesso por objeto | Alternativa (desativada por padrão em buckets novos) |

> 💡 Por padrão, **todo bucket e objeto do S3 é privado**. Tornar algo público exige **duas permissões**: tirar a trava do *Block Public Access* **e** conceder a leitura (por política ou ACL).

---

## 🧩 O que eu fiz

### Tarefas 1 e 2: Conectar na CLI Host e configurar a CLI

1. Em **Detalhes → Mostrar**, copiei `AccessKey`, `SecretKey` e `PublicIP`
2. Conectei na instância **CLI Host** pelo **EC2 Instance Connect**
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

### Tarefa 3: Concluir o desafio

#### 1. Criar o bucket
O nome precisa ser **único no mundo todo** (letras minúsculas, números e hífens):

```bash
aws s3api create-bucket \
  --bucket <nome-do-bucket> \
  --region us-west-2 \
  --create-bucket-configuration LocationConstraint=us-west-2
```

#### 2. Fazer upload de um objeto
```bash
echo "Olá do S3!" > teste.txt          # ou usar qualquer arquivo/imagem
aws s3 cp teste.txt s3://<nome-do-bucket>/teste.txt
```

#### 3. Testar o acesso pelo navegador (ainda privado)
Abri a URL do objeto:

```
https://<nome-do-bucket>.s3.us-west-2.amazonaws.com/teste.txt
```

O resultado foi **`AccessDenied` (403)**, como esperado: o objeto ainda é privado.

#### 4. Tornar **o objeto** público (não o bucket)

**a) Liberar a trava *Block Public Access*** do bucket, para permitir uma política pública:
```bash
aws s3api put-public-access-block \
  --bucket <nome-do-bucket> \
  --public-access-block-configuration \
  BlockPublicAcls=false,IgnorePublicAcls=false,BlockPublicPolicy=false,RestrictPublicBuckets=false
```

**b) Criar uma política que libera a leitura somente do objeto** (`policy.json`):
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublicReadSingleObject",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::<nome-do-bucket>/teste.txt"
    }
  ]
}
```

**c) Aplicar a política:**
```bash
aws s3api put-bucket-policy --bucket <nome-do-bucket> --policy file://policy.json
```

> 💡 O `Resource` aponta **só para `teste.txt`**: o objeto fica público, mas o **bucket e os outros objetos continuam privados**, como o desafio pede.

#### 5. Acessar o objeto pelo navegador
Abri de novo a mesma URL e agora o conteúdo **apareceu** ✅

#### 6. Listar o conteúdo do bucket pela CLI
```bash
aws s3 ls s3://<nome-do-bucket>
```

A saída mostra a data, o tamanho e o nome do objeto (`teste.txt`).

<!--
✏️ COMPLETE COM O QUE VOCÊ FEZ NO SEU LAB:
- O nome do bucket e o arquivo que você enviou
- Se você usou o console ou a CLI, e se foi por política de bucket ou por ACL do objeto (public-read)
- Qualquer erro (ex.: AccessDenied ao aplicar a política) e como resolveu
Esta é uma solução possível para o desafio; ajuste ao que você fez.
-->

---

## 🔍 Pontos de atenção

| Sintoma | Causa provável | Onde conferir |
|---|---|---|
| `BucketAlreadyExists` ao criar | O nome do bucket **já existe** em outra conta | Trocar o nome |
| `IllegalLocationConstraintException` | Região do comando e do `LocationConstraint` diferentes | Usar `us-west-2` nos dois |
| Erro ao aplicar a política pública (*Access Denied*) | **Block Public Access** ainda ativo | `put-public-access-block` |
| Objeto continua com `403` depois da política | `Resource` com o ARN/nome do objeto errado, ou política não aplicada | `get-bucket-policy` e o ARN |
| `public-read` por ACL não funciona | Buckets novos vêm com **ACLs desativadas** (*Bucket owner enforced*) | Usar política de bucket, ou ativar ACLs em **Object Ownership** |

---

## 🧭 Meu método de trabalho

1. **Transformar o enunciado em uma lista de verificação**, com cada requisito virando uma etapa
2. **Testar o estado inicial** (acesso negado) antes de mudar qualquer permissão
3. **Liberar o mínimo necessário**: só aquele objeto, e não o bucket inteiro
4. **Testar de novo** depois da mudança, para ter o antes e o depois
5. **Capturar screenshots** de cada etapa para o instrutor
6. **Encerrar o laboratório** ao final

---

## 🧠 O que eu aprendi

- **Buckets e objetos do S3 são privados por padrão**
- Um **bucket** precisa de **nome único global**
- Para um objeto ficar público, preciso **retirar o bloqueio de acesso público** *e* **conceder a leitura**
- Uma **política de bucket** consegue liberar **um único objeto** pelo ARN, sem expor o resto
- Buckets novos têm **ACLs desativadas**, então a política é o caminho recomendado
- Como **criar, enviar e listar** objetos pela **AWS CLI**
- A URL de um objeto segue o padrão `https://<bucket>.s3.<regiao>.amazonaws.com/<chave>`

## ✅ Boas práticas que levo daqui

- Manter o **Block Public Access ativado** e liberá-lo só quando houver necessidade real
- Tornar público **só o necessário**, nunca o bucket inteiro
- Para sites ou arquivos públicos em produção, usar o **Amazon CloudFront** com o bucket **privado**
- **Revisar as permissões** depois de testar e **desfazer o acesso público** ao terminar
- Nunca guardar **dados sensíveis** em objetos públicos
- **Encerrar o laboratório** ao final para liberar os recursos

---


## 📚 Próximos passos

- [ ] Fazer o mesmo pelo **Console** e comparar com a CLI
- [ ] Hospedar um **site estático** no S3 com o **CloudFront**
- [ ] Ativar **versionamento** e **regras de ciclo de vida**
- [ ] Gerar **URLs pré-assinadas** para dar acesso temporário a objetos privados
- [ ] Criar o bucket com **AWS CloudFormation**
- [ ] Documentar os próximos labs do re/Start neste repositório

---

## 👤 Autor

**Werther Crisley**
🔗 [GitHub](https://github.com/WertherCrisley)