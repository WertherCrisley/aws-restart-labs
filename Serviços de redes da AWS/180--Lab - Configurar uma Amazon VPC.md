# 🌐 AWS re/Start — Configurando uma VPC

Laboratório prático do programa **AWS re/Start** em que montei uma **rede na AWS do zero**: uma **VPC** com **sub-rede pública** e **sub-rede privada**, **gateway de internet**, **gateway NAT** e **tabelas de rota**. Depois iniciei um **servidor bastion** na sub-rede pública e o usei para acessar uma **instância na sub-rede privada**, confirmando que ela chega à internet pelo NAT.

![AWS](https://img.shields.io/badge/AWS-VPC-8C4FFF?logo=amazonaws&logoColor=white)
![EC2](https://img.shields.io/badge/AWS-EC2-FF9900?logo=amazonaws&logoColor=white)
![NAT](https://img.shields.io/badge/NAT-Gateway-232F3E)
![Rede](https://img.shields.io/badge/Redes-Sub--redes%20%26%20Rotas-4479A1)
![Status](https://img.shields.io/badge/status-conclu%C3%ADdo-success)

---

## 🎯 Objetivos do laboratório

- **Criar uma VPC** com sub-rede privada e pública, **gateway de internet** e **gateway NAT**
- **Configurar as tabelas de rota** para o tráfego local e para o tráfego vinculado à internet (pelo gateway de internet e pelo NAT)
- **Iniciar um servidor bastion** na sub-rede pública
- **Usar o bastion** para entrar em uma instância na sub-rede privada
- *(Desafio opcional)* Criar a instância privada e conectar a ela pelo bastion

⏱️ Duração aproximada: **45 minutos**

## 🏗️ Arquitetura

Uma VPC com duas sub-redes na **mesma Zona de Disponibilidade**, cada uma com uma instância EC2, e um **gateway NAT** na sub-rede pública.

| Recurso | Valor | Papel |
|---|---|---|
| **Lab VPC** | `10.0.0.0/16` | Rede virtual isolada |
| **Public Subnet** | `10.0.0.0/24` | Recursos acessíveis pela internet (bastion, NAT) |
| **Private Subnet** | `10.0.2.0/23` | Recursos isolados da internet |
| **Lab IGW** | Gateway de internet | Liga a VPC à internet |
| **Lab NAT gateway** | Na sub-rede pública | Dá saída à internet para a sub-rede privada |
| **Public Route Table** | `0.0.0.0/0` → Lab IGW | Rotas da sub-rede pública |
| **Private Route Table** | `0.0.0.0/0` → NAT | Rotas da sub-rede privada |

```
                          Internet
                              │
                       ┌──────┴──────┐
                       │  Lab IGW    │
                       └──────┬──────┘
   ┌───────────────────── Lab VPC 10.0.0.0/16 ─────────────────────┐
   │   Public Subnet 10.0.0.0/24         Private Subnet 10.0.2.0/23  │
   │   ┌───────────────────────┐         ┌───────────────────────┐  │
   │   │ Bastion Server        │──SSH───►│ Private Instance      │  │
   │   │ Lab NAT gateway ◄─────┼─────────┼── tráfego p/ internet │  │
   │   └───────────────────────┘         └───────────────────────┘  │
   └─────────────────────────────────────────────────────────────────┘
```

## 🧠 Conceitos usados

| Conceito | O que é | Neste lab |
|---|---|---|
| **VPC** | Seção da nuvem isolada logicamente, com rede definida por mim | `Lab VPC` |
| **Bloco CIDR** | Faixa de endereços IP | `/16` na VPC, `/24` na pública e `/23` na privada |
| **Sub-rede pública** | Sub-rede com rota para a internet por um gateway de internet | `Public Subnet` |
| **Sub-rede privada** | Sub-rede **sem** acesso direto da internet | `Private Subnet` |
| **Gateway de internet (IGW)** | Permite a comunicação entre a VPC e a internet | `Lab IGW` |
| **Gateway NAT** | Deixa recursos privados **saírem** para a internet, sem receber conexões de fora | `Lab NAT gateway` (com IP elástico) |
| **Tabela de rotas** | Regras que dizem para onde o tráfego vai | Pública (→ IGW) e privada (→ NAT) |
| **Servidor bastion (*jump box*)** | Instância pública configurada com segurança para dar acesso a recursos privados | `Bastion Server` |
| **Grupo de segurança** | Firewall da instância | `Bastion Security Group` e `Private Instance SG` |

> 💡 O CIDR da VPC (`10.0.0.0/16`) tem 65.536 endereços. A sub-rede privada (`/23`, cobrindo `10.0.2.x` e `10.0.3.x`) é **duas vezes maior** que a pública, porque a maioria dos recursos deve ficar em sub-redes privadas, a não ser que precisem ser acessíveis pela internet.

---

## 🧩 O que eu fiz

### Tarefa 1: Criar a VPC
Em **VPC → Suas VPCs → Criar VPC**:

| Configuração | Valor |
|---|---|
| Recursos a criar | **Somente VPC** |
| Tag de nome | `Lab VPC` |
| Bloco CIDR IPv4 | Entrada manual: `10.0.0.0/16` |
| Bloco CIDR IPv6 | Nenhum |
| Locação | **Padrão** |

Depois, em **Ações → Editar configurações da VPC**, ativei **Habilitar nomes de host DNS**, para que as instâncias recebam um nome de host DNS público.

---

### Tarefa 2: Criar as sub-redes

| Configuração | Sub-rede pública | Sub-rede privada |
|---|---|---|
| VPC | `Lab VPC` | `Lab VPC` |
| Nome | `Public Subnet` | `Private Subnet` |
| Zona de disponibilidade | A **primeira da lista** | A **mesma** da pública |
| Bloco CIDR | `10.0.0.0/24` | `10.0.2.0/23` |

Na **Public Subnet**, ainda fiz **Ações → Editar configurações da sub-rede → Ativar a atribuição automática de endereço IPv4 público**.

> ⚠️ Apesar do nome, a "Public Subnet" **ainda não é pública**: falta o gateway de internet e a rota. Neste ponto a VPC está totalmente isolada.

---

### Tarefa 3: Criar o gateway de internet
Em **Gateways da internet → Criar**, com a tag `Lab IGW`. Depois, **Ações → Associar a uma VPC → `Lab VPC`**.

---

### Tarefa 4: Configurar as tabelas de rota

1. Em **Tabelas de rotas**, peguei a tabela da `Lab VPC` (a principal, criada junto com a VPC) e a **renomeei para `Private Route Table`**. Ela só tem a rota **local** (`10.0.0.0/16`), que permite as sub-redes conversarem entre si
2. Criei a **`Public Route Table`** na `Lab VPC`
3. Em **Rotas → Editar rotas**, adicionei:

| Destino | Alvo |
|---|---|
| `0.0.0.0/0` | **Gateway da Internet** → `Lab IGW` |

4. Em **Associações de sub-rede → Editar**, associei a **Public Subnet** a essa tabela

> ✅ Agora a sub-rede pública é **pública de fato**: tem uma rota que manda o tráfego para a internet pelo gateway de internet.

---

### Tarefa 5: Iniciar o servidor bastion
Em **EC2 → Executar instâncias**:

| Configuração | Valor |
|---|---|
| Nome | `Bastion Server` |
| AMI | **Amazon Linux 2023** |
| Tipo | `t3.micro` |
| Par de chaves | Sem par de chaves (acesso pelo **EC2 Instance Connect**) |
| VPC / Sub-rede | `Lab VPC` / `Public Subnet` |
| IP público automático | **Habilitar** |
| Grupo de segurança | `Bastion Security Group` (descrição `Allow SSH`) |
| Regra de entrada | **SSH**, origem **Qualquer lugar** |

> ⚠️ **Segurança:** liberar o SSH para **qualquer lugar** facilita o lab, mas em ambientes reais o ideal é **restringir a origem a IPs conhecidos** ou usar o **Session Manager**.

---

### Tarefa 6: Criar o gateway NAT

Em **Gateways NAT → Criar gateway NAT**:

| Configuração | Valor |
|---|---|
| Nome | `Lab NAT gateway` |
| Sub-rede | **`Public Subnet`** |
| IP elástico | **Alocar IP elástico** |

Depois, na **`Private Route Table`**, adicionei a rota:

| Destino | Alvo |
|---|---|
| `0.0.0.0/0` | **Gateway NAT** (`nat-...`) |

> 💡 O NAT fica na sub-rede **pública** (para ter saída pelo IGW), e a rota na tabela **privada** manda o tráfego da sub-rede privada para ele. As respostas voltam pelo NAT, mas **ninguém de fora inicia conexões** com a sub-rede privada.

---

### Desafio opcional: Testar a sub-rede privada

#### Iniciar a instância privada

| Configuração | Valor |
|---|---|
| Nome | `Private Instance` |
| AMI / Tipo | Amazon Linux 2023 / `t3.micro` |
| Par de chaves | Sem par de chaves |
| VPC / Sub-rede | `Lab VPC` / **`Private Subnet`** |
| Grupo de segurança | `Private Instance SG` (descrição `Allow SSH from Bastion`) |
| Regra de entrada | **SSH**, origem personalizada `10.0.0.0/16` (a VPC) |

Nos **dados do usuário**, usei o script do lab que **habilita a autenticação por senha** no SSH (define uma senha para o `ec2-user` e ajusta o `sshd_config`).

> ⚠️ Esse script só existe para **encurtar o lab**. Não é recomendado em instâncias reais: prefira **chaves SSH** ou o **Session Manager**.

#### Entrar pelo bastion
1. Em **EC2 → Instâncias → Bastion Server → Conectar-se → EC2 Instance Connect**
2. Copiei o **IPv4 privado** da `Private Instance` (`10.0.2.x` ou `10.0.3.x`), que não é acessível pela internet
3. No terminal do bastion:

```bash
ssh <ip-privado-da-instancia>
```

4. Respondi `yes` à pergunta de confiança do host e informei a **senha do lab**

Pronto: **bastion (sub-rede pública) → instância privada (sub-rede privada)**.

#### Testar o NAT
Na instância privada:

```bash
ping -c 3 amazon.com
```

As 3 respostas (`64 bytes from ...`) confirmam que a instância **sem IP público** chega à internet **pelo gateway NAT**.


---

## 🧭 Meu método de trabalho

1. **Construir a rede em camadas**: VPC → sub-redes → gateway → rotas → instâncias
2. **Entender o papel de cada recurso**: uma sub-rede só é pública com **IGW + rota**
3. **Nomear tudo** (`Lab VPC`, `Public Route Table`...) para não me perder
4. **Conferir as rotas** e as associações de sub-rede depois de cada mudança
5. **Testar de ponta a ponta**: bastion → instância privada → internet pelo NAT
6. **Encerrar o laboratório** ao final

---

## 🧠 O que eu aprendi

- Uma **sub-rede é pública** quando a tabela de rotas dela tem uma rota `0.0.0.0/0` para um **gateway de internet**
- A **rota local** da VPC deixa todas as sub-redes se comunicarem
- O **gateway NAT** dá saída à internet à sub-rede privada, **sem expô-la** a conexões de fora
- O NAT fica na **sub-rede pública** e precisa de um **IP elástico**
- Um **servidor bastion** é o ponto de entrada controlado para recursos privados
- Dá para usar **grupo de segurança** e **CIDR** para controlar quem acessa o quê
- Escolher o **tamanho dos blocos CIDR** faz parte do planejamento da rede
- Habilitar os **nomes de host DNS** da VPC faz as instâncias receberem um DNS público

## ✅ Boas práticas que levo daqui

- Manter **tudo que não precisa de internet em sub-redes privadas**
- **Restringir o SSH** a origens conhecidas, e não a "qualquer lugar"
- Preferir **chaves** ou **Session Manager** a senhas
- Usar um **bastion** (ou o Session Manager) para acessar instâncias privadas
- **Marcar os recursos com nomes e tags** claras
- Lembrar que o **NAT gateway gera custo**: **encerrar o laboratório** e apagar o que não usar

---


## 📚 Próximos passos

- [ ] Criar a mesma rede com o **AWS CloudFormation** ou o **Terraform**
- [ ] Adicionar uma **segunda sub-rede em outra AZ** para alta disponibilidade
- [ ] Restringir o SSH do bastion ao **meu IP**
- [ ] Trocar o bastion pelo **AWS Systems Manager Session Manager**
- [ ] Explorar **NACLs** e **VPC Flow Logs**
- [ ] Documentar os próximos labs do re/Start neste repositório

---

## 👤 Autor

**Werther Crisley**
🔗 [GitHub](https://github.com/WertherCrisley)