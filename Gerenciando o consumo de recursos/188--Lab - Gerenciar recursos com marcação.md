# 🏷️ AWS re/Start — Gerenciamento de Recursos com Tags

Laboratório prático do programa **AWS re/Start** sobre **marcação (tagging) de recursos**. Usei a **AWS CLI** para **encontrar instâncias EC2 por tags**, **alterar tags em lote**, **interromper e reiniciar** um ambiente inteiro com um script (`stopinator.php`) e, no desafio, entendi como **terminar automaticamente** instâncias que não tenham a tag `Environment` (uma política *"tag-or-terminate"*).

![AWS](https://img.shields.io/badge/AWS-EC2-FF9900?logo=amazonaws&logoColor=white)
![CLI](https://img.shields.io/badge/AWS-CLI-232F3E?logo=amazonaws&logoColor=white)
![JMESPath](https://img.shields.io/badge/JMESPath-%2D%2Dquery-4479A1)
![PHP](https://img.shields.io/badge/AWS%20SDK-PHP-777BB4?logo=php&logoColor=white)
![Status](https://img.shields.io/badge/status-conclu%C3%ADdo-success)

---

## 🎯 Objetivos do laboratório

- **Aplicar tags** a recursos existentes da AWS
- **Encontrar recursos** com base em tags
- Usar a **AWS CLI** ou o **AWS SDK para PHP** para **interromper e terminar** instâncias EC2 com base em atributos do recurso

⏱️ Duração aproximada: **45 minutos**

## 🏗️ Ambiente

| Recurso | Papel |
|---|---|
| **Lab VPC** | Rede do laboratório |
| **Sub-rede pública** | Abriga a **Command Host** |
| **Sub-rede privada** | Abriga **8 instâncias Linux** com tags |
| **Command Host** | Instância com a AWS CLI pré-configurada, de onde rodo tudo |

As instâncias privadas têm **três tags**:

| Tag | Conteúdo |
|---|---|
| **Project** | `ERPSystem` ou `Experiment1` |
| **Version** | Todas começam em `1.0` |
| **Environment** | `development`, `staging` ou `production` |

## 🧠 Conceitos usados

| Conceito | O que é | Neste lab |
|---|---|---|
| **Tag** | Par **chave/valor** que se atribui a um recurso para organizá-lo | `Project`, `Version`, `Environment` |
| **Filtro (`--filter`)** | Seleciona recursos **no lado do servidor** | `Name=tag:Project,Values=ERPSystem` |
| **`--query` (JMESPath)** | Seleciona e formata campos da saída **no lado do cliente** | IDs, AZ e valores das tags |
| **`--output text`** | Saída em texto simples, fácil de passar a outros comandos | Lista de IDs no script |
| **`create-tags`** | Cria uma tag ou **substitui** uma existente | Muda `Version` para `1.1` |
| **AWS SDK para PHP** | Biblioteca para chamar a AWS pelo código PHP | `stopinator.php` e `terminate-instances.php` |
| **Política "tag-or-terminate"** | Recurso sem a tag exigida é terminado | Desafio |

---

## 🧩 O que eu fiz

### Tarefa 1: Usar tags para gerenciar recursos

#### Conectar na Command Host
Conectei por SSH, usando a chave do lab (`labsuser.pem` no macOS/Linux, ou `.ppk` com o PuTTY no Windows):

```bash
chmod 400 labsuser.pem
ssh -i labsuser.pem ec2-user@<public-ip>
```

> 🔐 A chave privada **nunca** vai para o repositório nem para prints.

#### Encontrar instâncias por tag

**1. Todas as instâncias do projeto `ERPSystem`** (saída enorme):
```bash
aws ec2 describe-instances --filter "Name=tag:Project,Values=ERPSystem"
```

**2. Só os IDs**, com `--query` (JMESPath):
```bash
aws ec2 describe-instances --filter "Name=tag:Project,Values=ERPSystem" \
  --query 'Reservations[*].Instances[*].InstanceId'
```

**3. ID e Zona de Disponibilidade**, com **alias** para cada campo:
```bash
aws ec2 describe-instances --filter "Name=tag:Project,Values=ERPSystem" \
  --query 'Reservations[*].Instances[*].{ID:InstanceId,AZ:Placement.AvailabilityZone}'
```

**4. Incluindo o valor da tag `Project`:**
```bash
aws ec2 describe-instances --filter "Name=tag:Project,Values=ERPSystem" \
  --query 'Reservations[*].Instances[*].{ID:InstanceId,AZ:Placement.AvailabilityZone,Project:Tags[?Key==`Project`] | [0].Value}'
```

**5. Com as três tags** (`Project`, `Environment` e `Version`):
```bash
aws ec2 describe-instances --filter "Name=tag:Project,Values=ERPSystem" \
  --query 'Reservations[*].Instances[*].{ID:InstanceId,AZ:Placement.AvailabilityZone,Project:Tags[?Key==`Project`] | [0].Value,Environment:Tags[?Key==`Environment`] | [0].Value,Version:Tags[?Key==`Version`] | [0].Value}'
```

**6. Um segundo filtro**, para só o ambiente `development`:
```bash
aws ec2 describe-instances \
  --filter "Name=tag:Project,Values=ERPSystem" "Name=tag:Environment,Values=development" \
  --query 'Reservations[*].Instances[*].{ID:InstanceId,AZ:Placement.AvailabilityZone,Project:Tags[?Key==`Project`] | [0].Value,Environment:Tags[?Key==`Environment`] | [0].Value,Version:Tags[?Key==`Version`] | [0].Value}'
```
Voltaram **apenas duas instâncias**, com `Project=ERPSystem` e `Environment=development`.

**Como o JMESPath funciona aqui:**

| Trecho | Significado |
|---|---|
| `Reservations[*].Instances[*]` | Percorre **todas as reservas e instâncias** |
| `{Alias:Propriedade, ...}` | Escolhe vários campos e dá **nomes curtos** a eles |
| `Tags[?Key==`Project`]` | Filtra, na lista de tags, a que tem a chave `Project` |
| `\| [0].Value` | Pega a primeira (e única) correspondência e o seu **valor** |

> 💡 **`--filter`** filtra **no servidor** (quais instâncias vêm) e **`--query`** formata **no cliente** (quais campos aparecem).

#### Alterar a tag `Version` em lote

O script `change-resource-tags.sh` faz isso em duas etapas:

```bash
#!/bin/bash

ids=$(aws ec2 describe-instances \
  --filter "Name=tag:Project,Values=ERPSystem" "Name=tag:Environment,Values=development" \
  --query 'Reservations[*].Instances[*].InstanceId' --output text)

aws ec2 create-tags --resources $ids --tags 'Key=Version,Value=1.1'
```

| Etapa | O que faz |
|---|---|
| `ids=$(...)` | Guarda os **IDs das instâncias de desenvolvimento** do `ERPSystem`, em **texto** (`--output text`) |
| `create-tags` | Aplica `Version=1.1` a **todas** de uma vez (cria a tag ou **substitui** a existente) |

Executei e **verifiquei** com a consulta do passo 5:
```bash
./change-resource-tags.sh
```
Só as instâncias de **desenvolvimento** foram para `1.1`. As de `staging` e `production` **continuaram em `1.0`**, então o filtro funcionou.

---

### Tarefa 2: Interromper e iniciar recursos por tag

#### O script `stopinator.php`
Usa o **AWS SDK para PHP** para **interromper e reiniciar** instâncias com base em tags (por exemplo, desligar o ambiente de desenvolvimento no fim do dia e ligar de manhã). Ele **procura em todas as Regiões** da AWS.

| Argumento | Função |
|---|---|
| `-t` | Tags no formato `nome=valor;nome=valor` |
| `-s` | Sem valor: **inicia** as instâncias em vez de interrompê-las |

> ⚠️ **Cuidado:** sem o `-t`, o script identifica e **interrompe todas as instâncias EC2 em execução da conta**. Sempre informe as tags.

#### Interromper e reiniciar o `development` do `ERPSystem`
```bash
cd aws-tools
./stopinator.php -t"Project=ERPSystem;Environment=development"        # interrompe
./stopinator.php -t"Project=ERPSystem;Environment=development" -s     # reinicia
```

O script percorreu as Regiões e **identificou as duas instâncias** em `us-west-2`. No **console do EC2**, confirmei que elas foram para **Interrompendo/Interrompido** e, depois do `-s`, voltaram a **iniciar** ✅

---

### Tarefa 3 (desafio): Terminar instâncias fora da conformidade

**Desafio:** a empresa quer uma política **"tag-or-terminate"**: **terminar** todas as instâncias da sub-rede privada que **não têm** a tag `Environment`.

**Lógica da solução:**

1. **Listar** as instâncias que **têm** a tag `Environment` (com qualquer valor)
2. **Comparar** com **todas** as instâncias da sub-rede
3. As que **não estão** na lista do passo 1 são as **não conformes**
4. **Terminá-las** (`aws ec2 terminate-instances` na CLI, ou `terminateInstances()` no PHP)

#### O script `terminate-instances.php`

| Parte do script | O que faz |
|---|---|
| **Parâmetros** | Recebe `-region` e `-subnetid` (onde procurar) |
| **1º bloco** | `describeInstances()` com um filtro que pega as instâncias **com a tag `Environment`**, independente do valor, e guarda os IDs |
| **2º bloco** | Percorre **todas as instâncias da sub-rede** e adiciona à lista de terminação as que **não estão** no conjunto anterior |
| **Último trecho** | Chama `terminateInstances` com a lista de IDs não conformes |

#### Preparar o teste
No console do EC2, **removi a tag `Environment`** de **duas instâncias** da sub-rede privada (aba **Tags → Adicionar/editar tags → remover**).

#### Executar
Peguei a **Região** (a Zona de Disponibilidade sem a última letra) e o **ID da sub-rede** de uma das instâncias:

```bash
./terminate-instances.php -region <region> -subnetid <subnet-id>
```

O script imprimiu `Verificando i-...` para cada instância, depois **`Encerrando instâncias...`** e **`Instâncias encerradas.`** ✅ As duas sem a tag foram terminadas.

> ⚠️ **Terminar** uma instância é **irreversível**: ela e seus dados do volume efêmero somem. Por isso, em ambientes reais, essa automação exige muito cuidado e testes (ou uma **etapa de aviso/interrupção** antes de terminar).


---

## 🧭 Meu método de trabalho

1. **Primeiro consultar, depois mudar**: ver quais recursos o filtro pega antes de alterá-los
2. **Ir refinando a consulta** aos poucos (filtro, depois campos, depois tags)
3. **Conferir antes e depois** de uma alteração em lote, e ver se só os recursos certos mudaram
4. **Ler os scripts** antes de executar (principalmente os que interrompem ou terminam)
5. **Testar com poucos recursos** (removi a tag de apenas duas instâncias)
6. **Encerrar o laboratório** ao final

---

## 🧠 O que eu aprendi

- **Tags** organizam e permitem **automatizar** a gestão de recursos (por projeto, ambiente ou versão)
- **`--filter`** (servidor) e **`--query`** (cliente, JMESPath) cumprem papéis diferentes e se combinam
- Dá para **dar alias** a campos e **extrair o valor de uma tag** específica com JMESPath
- **`--output text`** facilita passar o resultado de um comando para o outro
- O **`create-tags`** altera **muitos recursos de uma vez** e **substitui** tags existentes
- Com **scripts + tags**, desligar e ligar ambientes inteiros vira uma linha de comando (e **economiza custo**)
- Uma política **tag-or-terminate** impõe a marcação, mas **é destrutiva** e precisa de cuidado
- O SDK (PHP, Python, etc.) e a CLI permitem **automatizar** o mesmo tipo de tarefa

## ✅ Boas práticas que levo daqui

- Definir um **padrão de tags** (`Project`, `Environment`, `Version`, e talvez `Owner` e `CostCenter`)
- **Marcar os recursos na criação** e verificar a conformidade com frequência
- **Desligar ambientes de desenvolvimento** fora do expediente para reduzir custo
- Usar **filtros precisos** antes de qualquer ação em lote
- **Testar scripts destrutivos** em poucos recursos e **nunca rodar sem o filtro de tags** (como o `stopinator` sem `-t`)
- Preferir **parar (stop)** a **terminar** quando houver dúvida
- **Encerrar o laboratório** ao final para liberar os recursos

---


## 📚 Próximos passos

- [ ] Resolver o desafio **só com a AWS CLI** (`describe-instances` + `terminate-instances`)
- [ ] Usar o **AWS Config** (regra `required-tags`) para **detectar** recursos sem tag, em vez de terminar
- [ ] Agendar o stop/start do desenvolvimento com **EventBridge Scheduler** ou **Lambda**
- [ ] Aplicar **políticas de tags** no **AWS Organizations**
- [ ] Usar tags de alocação de custo no **Cost Explorer**
- [ ] Documentar os próximos labs do re/Start neste repositório

---

## 👤 Autor

**Werther Crisley**
🔗 [GitHub](https://github.com/WertherCrisley)