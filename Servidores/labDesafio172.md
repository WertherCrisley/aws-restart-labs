# 🏁 AWS re/Start — Desafio: Aplicativo Web em uma Instância EC2

Laboratório de **desafio** do programa **AWS re/Start** em que apliquei o que aprendi sobre o **Amazon EC2** e redes na AWS para **montar do zero** um ambiente: uma **VPC própria**, uma **sub-rede pública**, **gateway de internet**, **rotas**, **grupo de segurança** e uma **instância EC2** rodando um **servidor web Apache**, com uma página HTML publicada por mim.

![AWS](https://img.shields.io/badge/AWS-EC2-FF9900?logo=amazonaws&logoColor=white)
![VPC](https://img.shields.io/badge/AWS-VPC-FF9900?logo=amazonaws&logoColor=white)
![Apache](https://img.shields.io/badge/Apache-httpd-D22128?logo=apache&logoColor=white)
![Status](https://img.shields.io/badge/status-conclu%C3%ADdo-success)

---

## 🎯 O desafio

Criar uma instância **Amazon Linux** para executar um aplicativo web, seguindo estes requisitos:

| Requisito | Detalhe |
|---|---|
| Criação | Pelo **Console de Gerenciamento** |
| Instância | **Tipo T3** de tamanho **menor que médio** (`nano`, `micro` ou `small`) |
| Rede | **Nova VPC** e **nova sub-rede**, com **IPv4 público atribuído automaticamente** |
| *User data* | **Instalar e iniciar o `httpd`** e dar **permissão de gravação** em `/var/www/html` |
| Disco raiz | SSD de uso geral **gp2** |
| Acesso | Conexão por **SSH** (com o **EC2 Instance Connect**) |
| Evidência 1 | *Screenshot* do **log do sistema** mostrando a instalação do `httpd` |
| Evidência 2 | *Screenshot* da **página `projects.html`** aberta no navegador |

**Dicas do lab:** criar o **gateway de internet** e configurar a **tabela de rotas** antes de iniciar a instância, liberar **SSH e HTTP** no grupo de segurança, usar o **IPv4 público** para acessar a página e usar `sudo` para copiar arquivos em `/var/www/html/`.

---

## 🏗️ A arquitetura

```
Internet
   │
Internet Gateway ──► Tabela de rotas (0.0.0.0/0 → IGW)
                          │
                    VPC (10.0.0.0/16)
                          │
                Sub-rede pública (10.0.1.0/24)
                          │
              Instância EC2 (t3.micro, Amazon Linux)
              ├── Grupo de segurança: SSH (22) + HTTP (80)
              └── Apache (httpd) → /var/www/html/projects.html
```

> Os blocos CIDR acima são os que escolhi. O lab não os define, então podem ser outros.

---

## 🧩 Como eu resolvi

### 1. Criar a rede (antes da instância)
| Recurso | Configuração |
|---|---|
| **VPC** | Nome à escolha, CIDR `10.0.0.0/16` |
| **Sub-rede** | Dentro da VPC, CIDR `10.0.1.0/24`, com **atribuição automática de IPv4 público** habilitada |
| **Gateway de internet** | Criado e **anexado à VPC** |
| **Tabela de rotas** | Rota **`0.0.0.0/0` → gateway de internet**, **associada à sub-rede** |

> 💡 Foi a combinação **IGW + rota `0.0.0.0/0` + IP público** que fez a sub-rede se tornar **pública**. Sem qualquer uma dessas peças, a instância não é alcançável da internet.

*(Atalho possível: o assistente "VPC e muito mais" cria VPC, sub-rede, gateway e tabela de rotas de uma vez.)*

### 2. Criar o grupo de segurança

| Direção | Tipo | Porta | Origem |
|---|---|---|---|
| Entrada | **SSH** | 22 | Para o EC2 Instance Connect |
| Entrada | **HTTP** | 80 | Qualquer lugar |

### 3. Iniciar a instância

| Opção | Valor |
|---|---|
| AMI | Amazon Linux |
| Tipo | `t3.micro` |
| Par de chaves | Sem par de chaves (o acesso é pelo Instance Connect) |
| Rede | A **VPC** e a **sub-rede** que criei, com **IP público** habilitado |
| Grupo de segurança | O que criei (SSH + HTTP) |
| Armazenamento | Volume raiz com tipo **SSD de uso geral (`gp2`)** |
| Detalhes avançados → *User data* | O script abaixo |

**Script de *user data*:**

```bash
#!/bin/bash
# Instala, habilita e inicia o servidor web Apache
yum install -y httpd
systemctl enable httpd
systemctl start httpd

# Permite que o usuário ec2-user grave em /var/www/html
usermod -a -G apache ec2-user
chown -R ec2-user:apache /var/www/html
chmod -R 775 /var/www/html
```

| Comando | O que faz |
|---|---|
| `yum install -y httpd` | Instala o Apache |
| `systemctl enable/start httpd` | Liga o serviço **agora** e **a cada boot** |
| `usermod -a -G apache ec2-user` | Coloca o `ec2-user` no grupo `apache` |
| `chown -R ec2-user:apache` | Define dono e grupo da pasta do site |
| `chmod -R 775` | Dono e grupo **leem, gravam e executam**; outros só leem e executam |

> 💡 Usei **permissão de grupo (775)** em vez de abrir a pasta para **todos** (777), que seria menos seguro. Mesmo com a permissão de gravação, o `sudo` também funciona.

### 4. Evidência 1: log do sistema
Em **EC2 → selecionar a instância → Ações → Monitorar e solucionar problemas → Obter log do sistema**, conferi no log as linhas da **instalação do `httpd`** e tirei o *screenshot*. ✅

### 5. Conectar e publicar a página
**1. Conectar** pelo **EC2 Instance Connect** (**Connect → EC2 Instance Connect**).

**2. Criar o arquivo `projects.html`:**

```bash
vi projects.html
```

```html
<!DOCTYPE html>
<html>
<body>
<h1>Werther's re/Start Project Work</h1>
<p>EC2 Instance Challenge Lab</p>
</body>
</html>
```

**3. Colocar o arquivo na pasta do servidor web:**

```bash
sudo cp projects.html /var/www/html/
```

**4. Abrir no navegador:**

```
http://<IPv4-público-da-instância>/projects.html
```

A página apareceu, e tirei o *screenshot* final. ✅

> ⚠️ Use **`http://`** (e não `https://`), porque o servidor só está configurado para a porta **80**.

---

## 🔍 Se algo não funcionar (checklist de troubleshooting)

| Sintoma | O que verificar |
|---|---|
| Instance Connect não conecta | Porta **22** liberada no grupo de segurança? Instância com **IP público**? |
| Página não abre | Porta **80** liberada? **`httpd` em execução** (`sudo systemctl status httpd`)? **Rota `0.0.0.0/0 → IGW`** associada à sub-rede? |
| "Permission denied" ao copiar o arquivo | Usar **`sudo`** ou conferir as permissões de `/var/www/html` |
| Página do Apache em vez do meu HTML | Abrir **`/projects.html`** no URL (o servidor mostra outra página na raiz) |
| `httpd` não instalado | Ver o **log do sistema** para erros do *user data* |

---

## 🧠 O que eu aprendi

- **Montar uma rede completa** e colocar um recurso nela, **sem receber o passo a passo**
- **Uma sub-rede pública precisa de várias peças juntas**: gateway de internet, rota e IP público
- **O *user data* automatiza** a configuração da instância no primeiro boot
- **O log do sistema** ajuda a diagnosticar a instalação sem precisar conectar
- **Permissões de Linux** (dono, grupo, `chmod`) controlam quem pode gravar nos arquivos do site
- **Grupos de segurança** controlam o tráfego por porta (22 para SSH, 80 para HTTP)
- **O EC2 Instance Connect** dispensa o gerenciamento de chaves SSH

## ✅ Boas práticas que levo daqui

- **Planejar a rede antes de criar a instância**
- **Liberar só as portas necessárias**
- **Evitar permissões amplas demais** (como `777`)
- **Automatizar** a configuração com *user data*
- **Testar e registrar evidências** (*screenshots*)
- **Encerrar o laboratório** ao final para liberar os recursos

---

## 📚 Próximos passos

- [ ] Fazer o mesmo ambiente com o **AWS CloudFormation**
- [ ] Colocar **HTTPS** com um **Load Balancer** ou o **CloudFront**
- [ ] Usar o **Session Manager** em vez de abrir a porta 22
- [ ] Adicionar uma **sub-rede privada** e um **NAT gateway**
- [ ] Documentar os próximos labs do re/Start neste repositório

---

## 👤 Autor

**Werther Crisley**
🔗 [GitHub](https://github.com/WertherCrisley)