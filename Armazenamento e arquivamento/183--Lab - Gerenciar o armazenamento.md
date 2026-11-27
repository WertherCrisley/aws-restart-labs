# 🗃️ AWS re/Start — Gerenciando o Armazenamento (EBS Snapshots e S3 Sync)

Laboratório prático do programa **AWS re/Start** em que usei a **AWS CLI** para **automatizar backups de um volume EBS** (snapshots agendados com **cron**), **limpar snapshots antigos** com um **script Python** e, no desafio, **sincronizar arquivos com o Amazon S3**, usando o **versionamento** para **recuperar um arquivo excluído**.

![AWS](https://img.shields.io/badge/AWS-EBS-FF9900?logo=amazonaws&logoColor=white)
![S3](https://img.shields.io/badge/AWS-S3-569A31?logo=amazons3&logoColor=white)
![CLI](https://img.shields.io/badge/AWS-CLI-232F3E?logo=amazonaws&logoColor=white)
![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white)
![Status](https://img.shields.io/badge/status-conclu%C3%ADdo-success)

---

## 🎯 Objetivos do laboratório

- **Criar e manter snapshots** de instâncias do Amazon EC2
- **Usar o `s3 sync`** para copiar arquivos de um volume EBS para um bucket do S3
- **Usar o versionamento do S3** para recuperar arquivos excluídos

⏱️ Duração aproximada: **45 minutos**

## 🏗️ Ambiente

Uma **VPC** com uma **sub-rede pública** e duas instâncias EC2 já criadas:

| Recurso | Papel |
|---|---|
| **Command Host** | Instância usada para **administrar os recursos da AWS** (inclusive a Processor) pela CLI |
| **Processor** | Instância **alvo dos snapshots** e de onde sincronizo os arquivos com o S3 |
| **Bucket S3** | Criado por mim para receber os arquivos sincronizados |
| **Perfil `S3BucketAccess`** | Perfil do IAM que dá à Processor acesso ao S3 |

## 🧠 Conceitos usados

| Conceito | O que é | Neste lab |
|---|---|---|
| **Snapshot do EBS** | Backup de um volume, guardado no S3 | Snapshots do volume da Processor |
| **cron / `crontab`** | Agendador de tarefas do Linux | Snapshot **a cada minuto** (só para o lab) |
| **Política de retenção** | Regra de quantos backups guardar | Manter só os **2 snapshots mais recentes** |
| **Perfil de instância (IAM)** | Dá permissões à instância sem guardar credenciais nela | `S3BucketAccess` na Processor |
| **`aws s3 sync`** | Sincroniza uma pasta local com um bucket (envia só o que mudou) | Pasta `files/` → bucket |
| **Versionamento do S3** | Guarda **todas as versões** de cada objeto | Ativado no bucket |
| **Delete marker** | Marca que "esconde" um objeto excluído em bucket versionado | Criado pelo `sync --delete` |

---

## 🧩 O que eu fiz

### Tarefa 1: Criar e configurar recursos

#### 1.1 Criar o bucket do S3
Em **S3 → Criar bucket**, com um **nome único** (combinação de letras e números) e a **Região padrão**. Chamei o nome de `s3-bucket-name` nos comandos.

#### 1.2 Anexar o perfil de instância à Processor
Em **EC2 → Instâncias → Processor → Ações → Segurança → Modificar função do IAM**, escolhi o perfil **`S3BucketAccess`** e cliquei em **Atualizar função do IAM**.

> 💡 O perfil de instância dá à Processor **permissão para usar o S3 sem guardar chaves de acesso** nela.

---

### Tarefa 2: Gerar snapshots da instância

Conectei na **Command Host** pelo **EC2 Instance Connect** (**Instâncias → Command Host → Conectar-se**).

#### 2.2 Snapshot inicial

**1. ID do volume** da Processor:
```bash
aws ec2 describe-instances --filter 'Name=tag:Name,Values=Processor' \
  --query 'Reservations[0].Instances[0].BlockDeviceMappings[0].Ebs.{VolumeId:VolumeId}'
```

**2. ID da instância:**
```bash
aws ec2 describe-instances --filters 'Name=tag:Name,Values=Processor' \
  --query 'Reservations[0].Instances[0].InstanceId'
```

**3. Parei a Processor** para o snapshot ficar consistente e esperei o estado "parada":
```bash
aws ec2 stop-instances --instance-ids INSTANCE-ID
aws ec2 wait instance-stopped --instance-id INSTANCE-ID
```

**4. Criei o snapshot** e esperei ele terminar:
```bash
aws ec2 create-snapshot --volume-id VOLUME-ID
aws ec2 wait snapshot-completed --snapshot-id SNAPSHOT-ID
```

**5. Reiniciei a Processor:**
```bash
aws ec2 start-instances --instance-ids INSTANCE-ID
```

> 💡 Garantir que a instância esteja **parada** antes do snapshot ajuda a manter a **consistência dos dados**.

#### 2.3 Programar snapshots com o cron

Para ver o resultado rápido, agendei um snapshot **a cada minuto**:

```bash
echo "* * * * *  aws ec2 create-snapshot --volume-id VOLUME-ID 2>&1 >> /tmp/cronlog" > cronjob
crontab cronjob
```

Depois de 1 a 2 minutos, conferi os snapshots sendo criados (repeti o comando alguns minutos depois):
```bash
aws ec2 describe-snapshots --filters "Name=volume-id,Values=VOLUME-ID"
```

| Trecho do cron | Significado |
|---|---|
| `* * * * *` | Minuto, hora, dia do mês, mês e dia da semana, todos como "qualquer": **toda hora, todo minuto** |
| `crontab cronjob` | Instala o arquivo como agenda do usuário |

> ⚠️ Em produção, isso seria **a cada dia ou hora**, e não por minuto: snapshots demais geram **custo** e bagunça.

#### 2.4 Reter só os dois últimos snapshots

**1. Parei o cron:**
```bash
crontab -r
```

**2. Li o script** `snapshotter_v2.py` antes de executar:
```bash
more /home/ec2-user/snapshotter_v2.py
```
Ele lista os volumes da conta, **gera snapshots**, **ordena por data** e **exclui todos, menos os dois mais recentes**.

**3. Listei os snapshots antes:**
```bash
aws ec2 describe-snapshots --filters "Name=volume-id, Values=VOLUME-ID" --query 'Snapshots[*].SnapshotId'
```

**4. Executei o script:**
```bash
python3 snapshotter_v2.py
```
Ele imprimiu `Excluindo snapshot snap-...` para cada snapshot antigo.

**5. Conferi o resultado**, rodando de novo o `describe-snapshots`: sobraram **apenas dois** IDs ✅

> 💡 Excluir snapshots antigos é seguro porque eles são **incrementais**: a AWS mantém os blocos que os snapshots restantes ainda usam.

---

### Tarefa 3 (desafio): Sincronizar arquivos com o S3

Conectei na **Processor** pelo **EC2 Instance Connect** para estas etapas.

#### 3.1 Baixar e descompactar os arquivos de exemplo
```bash
wget https://aws-tc-largeobjects.s3.us-west-2.amazonaws.com/CUR-TF-100-RSJAWS-3-124627/183-lab-JAWS-managing-storage/s3/files.zip
unzip files.zip
```
A pasta `files/` tem `file1.txt`, `file2.txt` e `file3.txt`.

#### 3.2 Sincronizar, excluir e recuperar

**1. Ativar o versionamento** no bucket (antes de sincronizar):
```bash
aws s3api put-bucket-versioning --bucket S3-BUCKET-NAME --versioning-configuration Status=Enabled
```

**2. Sincronizar a pasta com o bucket** (confirmou o upload de 3 arquivos):
```bash
aws s3 sync files s3://S3-BUCKET-NAME/files/
aws s3 ls s3://S3-BUCKET-NAME/files/
```

**3. Excluir um arquivo local e refletir no S3** com `--delete`:
```bash
rm files/file1.txt
aws s3 sync files s3://S3-BUCKET-NAME/files/ --delete
aws s3 ls s3://S3-BUCKET-NAME/files/
```
O `sync` mostrou `excluir: s3://.../files/file1.txt`, e o arquivo sumiu da listagem.

**4. Ver as versões do arquivo excluído:**
```bash
aws s3api list-object-versions --bucket S3-BUCKET-NAME --prefix files/file1.txt
```
A saída tem um bloco **`DeleteMarkers`** (a marca de exclusão) e um bloco **`Versions`** (as versões existentes). Anotei o **`VersionId`**.

**5. Baixar a versão antiga:**
```bash
aws s3api get-object --bucket S3-BUCKET-NAME --key files/file1.txt \
  --version-id VERSION-ID files/file1.txt
ls files
```
Os 3 arquivos voltaram a aparecer localmente.

**6. Sincronizar de novo** para devolver o arquivo ao bucket:
```bash
aws s3 sync files s3://S3-BUCKET-NAME/files/
aws s3 ls s3://S3-BUCKET-NAME/files/
```
O `file1.txt` voltou a existir no bucket como **uma nova versão** ✅

> 💡 O S3 **não tem comando direto** para "restaurar versão". O caminho é **baixar a versão antiga** (`get-object` com `--version-id`) e **enviar de novo** (`sync`).

<!--
✏️ COMPLETE COM O QUE VOCÊ VIU NO SEU LAB (opcional):
- Quantos snapshots o cron criou antes de você parar
- Os IDs dos snapshots excluídos pelo script
- Qualquer erro e como resolveu
-->

---

## 🧭 Meu método de trabalho

1. **Ler o script** (`snapshotter_v2.py`) antes de executar
2. **Anotar os IDs** (volume, instância, snapshot) para usar nos próximos comandos
3. **Usar os `wait`** da CLI em vez de adivinhar quando um recurso ficou pronto
4. **Conferir antes e depois** (`describe-snapshots`, `ls`) para ver o efeito de cada comando
5. **Parar o cron** depois do teste, para não gerar snapshots sem fim
6. **Encerrar o laboratório** ao final

---

## 🧠 O que eu aprendi

- Como **automatizar snapshots** com `cron` e a AWS CLI
- Como aplicar uma **política de retenção** (guardar só os N mais recentes) com um script em Python
- Snapshots são **incrementais**, então apagar os antigos não quebra os novos
- O **`aws s3 sync`** envia só o que mudou, e com `--delete` também **remove no destino** o que foi apagado na origem
- O **versionamento do S3** guarda as versões e usa **delete markers**, o que permite **recuperar** arquivos excluídos
- Um **perfil de instância** dá acesso ao S3 sem guardar chaves na máquina
- Dá para **inspecionar versões** com `list-object-versions` e baixar uma específica com `get-object --version-id`

## ✅ Boas práticas que levo daqui

- **Automatizar backups** e definir uma **política de retenção** para controlar custo
- **Parar a instância** (ou garantir consistência) antes de um snapshot importante
- **Ativar o versionamento** em buckets com dados importantes, *antes* de sincronizar
- Usar **cuidado com `--delete`**: ele remove dados no destino
- Usar **perfis do IAM** nas instâncias, e não chaves de acesso
- **Parar agendamentos de teste** e apagar o que não é mais necessário
- **Encerrar o laboratório** ao final para liberar os recursos

---

## 📚 Próximos passos

- [ ] Trocar o cron por **Amazon Data Lifecycle Manager** (snapshots automáticos com retenção)
- [ ] Criar uma **regra de ciclo de vida** no S3 para versões antigas
- [ ] Reescrever o script de retenção com tratamento de erros e **logs**
- [ ] Copiar snapshots para **outra Região** para recuperação de desastres
- [ ] Documentar os próximos labs do re/Start neste repositório

---

## 👤 Autor

**Werther Crisley**
🔗 [GitHub](https://github.com/WertherCrisley)