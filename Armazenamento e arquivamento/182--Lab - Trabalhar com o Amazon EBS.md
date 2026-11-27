# 💾 AWS re/Start — Trabalhando com o Amazon EBS

Laboratório prático do programa **AWS re/Start** sobre o **Amazon Elastic Block Store (EBS)**, o armazenamento em bloco das instâncias EC2. Criei um **volume**, **anexei** a uma instância, criei e **montei um sistema de arquivos** nele, tirei um **snapshot** (backup) e **restaurei** esse snapshot em um novo volume, confirmando que o arquivo apagado voltou.

![AWS](https://img.shields.io/badge/AWS-EBS-FF9900?logo=amazonaws&logoColor=white)
![EC2](https://img.shields.io/badge/AWS-EC2-FF9900?logo=amazonaws&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-ext3-FCC624?logo=linux&logoColor=black)
![Snapshot](https://img.shields.io/badge/EBS-Snapshot-232F3E)
![Status](https://img.shields.io/badge/status-conclu%C3%ADdo-success)

---

## 🎯 Objetivos do laboratório

- **Criar um volume do EBS**
- **Anexar e montar** o volume em uma instância EC2
- **Criar um snapshot** do volume
- **Criar um volume** a partir de um snapshot

⏱️ Duração aproximada: **45 minutos**

## 🏗️ Arquitetura

Uma instância EC2 (`Lab`) com um volume EBS anexado e um snapshot criado a partir dele.

```
 Instância EC2 "Lab" (us-west-2a)
 ├── /dev/xvda1  (8 GiB, volume raiz)  ──► /
 ├── /dev/sdf    (1 GiB, My Volume)    ──► /mnt/data-store
 └── /dev/sdg    (Restored Volume)     ──► /mnt/data-store2
                       │
                       ▼ snapshot (guardado no Amazon S3)
                 "My Snapshot"  ──► novo volume "Restored Volume"
```

## 🧠 Conceitos usados

| Conceito | O que é | Neste lab |
|---|---|---|
| **Amazon EBS** | Armazenamento em **bloco**, dimensionável e de alto desempenho, para o EC2 | `My Volume` (1 GiB) |
| **Volume** | "Disco virtual" que se anexa a uma instância | Tipo **gp2** (SSD de uso geral) |
| **Zona de Disponibilidade** | Local físico dentro da Região | O volume precisa estar **na mesma AZ** da instância |
| **Sistema de arquivos** | Organiza os dados no disco | `ext3` criado com `mkfs` |
| **Ponto de montagem** | Pasta onde o volume fica acessível | `/mnt/data-store` |
| **`/etc/fstab`** | Arquivo que lista o que é montado na inicialização | Garante a montagem após reiniciar |
| **Snapshot** | **Backup** de um volume, guardado no Amazon S3 | `My Snapshot` |
| **Restauração** | Criar um novo volume a partir de um snapshot | `Restored Volume` |

---

## 🧩 O que eu fiz

### Tarefa 1: Criar um volume do EBS

1. Em **EC2 → Instâncias**, anotei a **Zona de Disponibilidade** da instância `Lab` (ex.: `us-west-2a`)
2. Em **Elastic Block Store → Volumes**, vi o volume existente de **8 GiB** (o disco raiz da instância)
3. **Criar volume**:

| Configuração | Valor |
|---|---|
| Tipo de volume | **General Purpose SSD (gp2)** |
| Tamanho | **1 GiB** |
| Zona de disponibilidade | **A mesma da instância** `Lab` |
| Tag | `Name` = `My Volume` |

O estado passou de **Criando** para **Disponível**.

> 💡 O volume **precisa estar na mesma AZ** da instância para poder ser anexado.

---

### Tarefa 2: Anexar o volume à instância

**Ações → Anexar volume →** instância `Lab`, com o nome de dispositivo **`/dev/sdf`**. O estado do volume mudou para **Em uso**.

---

### Tarefa 3: Conectar na instância
Conectei na instância `Lab` pelo **EC2 Instance Connect** (**Instâncias → Lab → Conectar-se**).

---

### Tarefa 4: Criar e configurar o sistema de arquivos

**1. Ver o armazenamento atual** (o volume novo ainda não aparece):
```bash
df -h
```

**2. Criar um sistema de arquivos `ext3` no volume:**
```bash
sudo mkfs -t ext3 /dev/sdf
```

**3. Criar o ponto de montagem e montar:**
```bash
sudo mkdir /mnt/data-store
sudo mount /dev/sdf /mnt/data-store
echo "/dev/sdf   /mnt/data-store ext3 defaults,noatime 1 2" | sudo tee -a /etc/fstab
```

A última linha grava a montagem no **`/etc/fstab`**, para o volume ser montado de novo **depois de reiniciar** a instância.

**4. Conferir:**
```bash
cat /etc/fstab
df -h
```
O `df -h` agora mostra uma linha nova, `/dev/xvdf` (~1 GiB) montada em `/mnt/data-store`.

> 💡 O dispositivo anexado como `/dev/sdf` aparece no Linux como **`/dev/xvdf`**.

**5. Gravar um arquivo de teste:**
```bash
sudo sh -c "echo some text has been written > /mnt/data-store/file.txt"
cat /mnt/data-store/file.txt
```

---

### Tarefa 5: Criar um snapshot

1. **Volumes → My Volume → Ações → Criar snapshot**, com a tag `Name` = `My Snapshot`
2. Em **Snapshots**, o status começou em **Pendente** e mudou para **Concluído**

> 💡 Os snapshots ficam no **Amazon S3**. Só os **blocos usados** são copiados, então espaço vazio não ocupa armazenamento do snapshot. Eles também podem ser **compartilhados entre contas** ou **copiados entre Regiões**.

**Simulei a perda de dados**, apagando o arquivo depois do snapshot:
```bash
sudo rm /mnt/data-store/file.txt
ls /mnt/data-store/file.txt
```
A mensagem *"Arquivo ou diretório inexistente"* confirmou que o arquivo sumiu do volume.

---

### Tarefa 6: Restaurar o snapshot

#### 6.1 Criar um volume a partir do snapshot
**Snapshots → My Snapshot → Ações → Criar volume com o snapshot**:

| Configuração | Valor |
|---|---|
| Zona de disponibilidade | A mesma de antes |
| Tag | `Name` = `Restored Volume` |

> 💡 Ao restaurar, dá para **mudar o tipo, o tamanho ou a AZ** do novo volume.

#### 6.2 Anexar à instância
**Volumes → Restored Volume → Ações → Anexar volume →** instância `Lab`, dispositivo **`/dev/sdg`**.

#### 6.3 Montar o volume restaurado
```bash
sudo mkdir /mnt/data-store2
sudo mount /dev/sdg /mnt/data-store2
ls /mnt/data-store2/file.txt
```

O `file.txt`, que eu havia apagado, **estava lá**: o dado foi recuperado pelo snapshot ✅

> ⚠️ Neste volume **não** rodei `mkfs`: ele já nasceu com o sistema de arquivos e os dados do snapshot. Formatar de novo **apagaria tudo**.

<!--
✏️ COMPLETE COM O QUE VOCÊ VIU NO SEU LAB (opcional):
- A Região e a AZ usadas
- O tempo que o snapshot levou para ficar "Concluído"
- Se apareceu algum erro ao montar e como resolveu
-->

---

## 🧭 Meu método de trabalho

1. **Anotar a AZ da instância** antes de criar o volume
2. **Seguir a ordem**: criar → anexar → formatar → montar → usar
3. **Conferir cada etapa** (`df -h`, `cat`, `ls`)
4. **Criar o snapshot antes de apagar** o dado, para ter de onde restaurar
5. **Testar a restauração de verdade**, e não só criar o backup
6. **Encerrar o laboratório** ao final

---

## 🧠 O que eu aprendi

- O **EBS** é um disco de rede que se anexa a instâncias EC2 e **mantém os dados fora da vida da instância**
- Um volume só se anexa a instâncias **na mesma Zona de Disponibilidade**
- Um volume novo precisa de **sistema de arquivos** (`mkfs`) e **montagem** (`mount`) antes do uso
- O **`/etc/fstab`** deixa a montagem **permanente** após reinicializações
- **Snapshots** são backups guardados no S3, com **só os blocos usados**
- Dá para **restaurar** um snapshot em um novo volume, mudando tipo, tamanho ou AZ
- Um volume restaurado **já tem o sistema de arquivos**, e não deve ser formatado de novo
- O nome do dispositivo (`/dev/sdf`) pode aparecer diferente no Linux (`/dev/xvdf`)

## ✅ Boas práticas que levo daqui

- Fazer **snapshots regulares** de volumes importantes
- **Testar a restauração** dos backups
- Configurar o **`/etc/fstab`** para montagens permanentes (em ambientes reais, usar o **UUID** do volume e a opção `nofail`, para a instância não travar na inicialização se o volume faltar)
- **Marcar com tags** volumes e snapshots (`My Volume`, `My Snapshot`)
- Usar **tamanho e tipo de volume adequados**, que podem ser ajustados na restauração
- **Encerrar o laboratório** e apagar o que não for mais necessário para não gerar custo

---


## 📚 Próximos passos

- [ ] Fazer o mesmo pela **AWS CLI** (`create-volume`, `attach-volume`, `create-snapshot`)
- [ ] Automatizar os snapshots com o **Amazon Data Lifecycle Manager**
- [ ] Ampliar o tamanho de um volume e do sistema de arquivos **sem desmontar**
- [ ] Copiar um snapshot para **outra Região**
- [ ] Documentar os próximos labs do re/Start neste repositório

---

## 👤 Autor

**Werther Crisley**
🔗 [GitHub](https://github.com/WertherCrisley)