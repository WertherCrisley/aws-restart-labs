# 🧩 AWS re/Start — Desafio: VPC e EC2 com o AWS CloudFormation

Laboratório de **desafio** do programa **AWS re/Start**, sem passo a passo: o enunciado só lista **o que o modelo deve criar**. Escrevi um **modelo do AWS CloudFormation (YAML)** que cria uma **VPC**, um **gateway de internet**, um **grupo de segurança** com SSH, uma **sub-rede privada** e uma **instância EC2 `t3.micro`** nessa sub-rede, e fui **iterando** (validar → implantar → corrigir) até a pilha ser criada **sem erros**.

![AWS](https://img.shields.io/badge/AWS-CloudFormation-FF4F8B?logo=amazonaws&logoColor=white)
![VPC](https://img.shields.io/badge/AWS-VPC-8C4FFF?logo=amazonaws&logoColor=white)
![EC2](https://img.shields.io/badge/AWS-EC2-FF9900?logo=amazonaws&logoColor=white)
![YAML](https://img.shields.io/badge/Modelo-YAML-CB171E?logo=yaml&logoColor=white)
![Status](https://img.shields.io/badge/status-conclu%C3%ADdo-success)

---

## 🎯 Objetivo do desafio

Criar um **modelo do CloudFormation** com estes componentes:

| Requisito | Como atendi |
|---|---|
| **Uma Amazon VPC** | `AWS::EC2::VPC` |
| **Um gateway de internet conectado à VPC** | `AWS::EC2::InternetGateway` + `AWS::EC2::VPCGatewayAttachment` |
| **Grupo de segurança** que permite **SSH de qualquer lugar** | `AWS::EC2::SecurityGroup` com a porta 22 e `0.0.0.0/0` |
| **Uma sub-rede privada** na VPC | `AWS::EC2::Subnet` |
| **Uma instância EC2 (`t3.micro`)** na sub-rede privada | `AWS::EC2::Instance` |

Não é preciso acessar a instância (SSH ou área de trabalho remota). Basta o modelo **criar tudo sem erro**, para o instrutor revisar.

## 📋 Restrições e ambiente

- O acesso aos serviços é **limitado** ao necessário para construir esses recursos
- O laboratório oferece um **terminal no navegador**, já com a **AWS CLI** configurada e o **Python 3** com o **boto3**
- Teste de identidade: `aws sts get-caller-identity`

## 🧠 Conceitos usados

| Conceito | O que é | Neste desafio |
|---|---|---|
| **Infraestrutura como código** | A infraestrutura descrita em arquivo | O modelo `template.yaml` |
| **Pilha (*stack*)** | Recursos criados e gerenciados juntos | `challengeStack` |
| **`!Ref`** | Referência a um recurso ou parâmetro do mesmo modelo | `VpcId: !Ref VPC` |
| **`VPCGatewayAttachment`** | **Liga** o gateway de internet à VPC | Sem ele, o gateway existe mas não está conectado |
| **Grupo de segurança** | Firewall da instância | SSH (22) de qualquer lugar |
| **Parâmetro do SSM** | Fornece a **AMI mais recente** sem fixar o ID | `AmazonLinuxAMIID` |
| **Dependências** | O CloudFormation cria os recursos na ordem certa | Detectadas pelos `!Ref` |

---

## 🧩 O que eu fiz

### Passo 1: Entender os recursos e as dependências

Antes de escrever, desenhei quem **depende** de quem:

```
VPC
 ├── InternetGateway ──► VPCGatewayAttachment (liga o gateway à VPC)
 ├── PrivateSubnet
 ├── SecurityGroup (SSH)
 └── Instance (t3.micro) ──► usa PrivateSubnet + SecurityGroup + AMI
```

O `!Ref` entre os recursos faz o CloudFormation criar tudo **na ordem correta** (a VPC antes da sub-rede, e a sub-rede antes da instância).

### Passo 2: Escrever o modelo

```yaml
AWSTemplateFormatVersion: '2010-09-09'
Description: VPC com gateway de internet, grupo de segurança com SSH, sub-rede privada e uma instância EC2 t3.micro

Parameters:
  VpcCidr:
    Type: String
    Default: 10.0.0.0/16
    Description: Bloco CIDR da VPC
  PrivateSubnetCidr:
    Type: String
    Default: 10.0.1.0/24
    Description: Bloco CIDR da sub-rede privada
  AmazonLinuxAMIID:
    Type: AWS::SSM::Parameter::Value<AWS::EC2::Image::Id>
    Default: /aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64
    Description: AMI mais recente do Amazon Linux 2023 da Região da pilha

Resources:
  VPC:
    Type: AWS::EC2::VPC
    Properties:
      CidrBlock: !Ref VpcCidr
      EnableDnsSupport: true
      EnableDnsHostnames: true
      Tags:
        - Key: Name
          Value: Challenge VPC

  InternetGateway:
    Type: AWS::EC2::InternetGateway
    Properties:
      Tags:
        - Key: Name
          Value: Challenge IGW

  AttachGateway:
    Type: AWS::EC2::VPCGatewayAttachment
    Properties:
      VpcId: !Ref VPC
      InternetGatewayId: !Ref InternetGateway

  PrivateSubnet:
    Type: AWS::EC2::Subnet
    Properties:
      VpcId: !Ref VPC
      CidrBlock: !Ref PrivateSubnetCidr
      AvailabilityZone: !Select [0, !GetAZs '']
      MapPublicIpOnLaunch: false
      Tags:
        - Key: Name
          Value: Private Subnet

  SshSecurityGroup:
    Type: AWS::EC2::SecurityGroup
    Properties:
      GroupDescription: Permite SSH de qualquer lugar
      VpcId: !Ref VPC
      SecurityGroupIngress:
        - IpProtocol: tcp
          FromPort: 22
          ToPort: 22
          CidrIp: 0.0.0.0/0
      Tags:
        - Key: Name
          Value: SSH Security Group

  Instance:
    Type: AWS::EC2::Instance
    Properties:
      ImageId: !Ref AmazonLinuxAMIID
      InstanceType: t3.micro
      SubnetId: !Ref PrivateSubnet
      SecurityGroupIds:
        - !Ref SshSecurityGroup
      Tags:
        - Key: Name
          Value: Private Instance

Outputs:
  VpcId:
    Description: ID da VPC
    Value: !Ref VPC
  PrivateSubnetId:
    Description: ID da sub-rede privada
    Value: !Ref PrivateSubnet
  InstanceId:
    Description: ID da instância EC2
    Value: !Ref Instance
```

**Decisões do modelo:**

| Trecho | Motivo |
|---|---|
| `Parameters` com **valores padrão** | Dá para reaproveitar o modelo mudando só os CIDRs |
| `AmazonLinuxAMIID` via **SSM** | Busca a **AMI mais recente** da Região, sem ID fixo |
| `EnableDnsHostnames` | As instâncias recebem nome de host DNS |
| `!Select [0, !GetAZs '']` | Escolhe a **primeira AZ** da Região, sem fixar o nome |
| `AttachGateway` | O gateway de internet **precisa ser ligado** à VPC |
| `MapPublicIpOnLaunch: false` | A sub-rede é **privada**: a instância não recebe IP público |
| `Outputs` | Mostra os IDs criados, o que ajuda a conferir |

### Passo 3: Validar, implantar e acompanhar

No terminal do laboratório:

```bash
# Confere a sintaxe do modelo
aws cloudformation validate-template --template-body file://template.yaml

# Cria a pilha
aws cloudformation create-stack \
  --stack-name challengeStack \
  --template-body file://template.yaml

# Acompanha o status
aws cloudformation describe-stacks --stack-name challengeStack \
  --query 'Stacks[0].StackStatus' --output text

# Se algo falhar, mostra o motivo
aws cloudformation describe-stack-events --stack-name challengeStack \
  --query "StackEvents[?ResourceStatus=='CREATE_FAILED'].[LogicalResourceId,ResourceStatusReason]" \
  --output table
```

**Resultado esperado:** a pilha vai de `CREATE_IN_PROGRESS` para **`CREATE_COMPLETE`**, com os `Outputs` preenchidos ✅

**Conferi os recursos criados:**
```bash
aws cloudformation describe-stack-resources --stack-name challengeStack \
  --query 'StackResources[*].[LogicalResourceId,ResourceType,ResourceStatus]' \
  --output table
```

### Passo 4: Iterar até funcionar

O desafio pede para **iterar** até tudo ser criado. O ciclo foi:

1. **Validar** o modelo (`validate-template`)
2. **Criar** a pilha
3. Se falhar, **ler os eventos** e **corrigir** o modelo
4. **Excluir** a pilha com falha (e recriar) ou **atualizar** com `update-stack`

```bash
aws cloudformation delete-stack --stack-name challengeStack      # se precisar recomeçar
aws cloudformation update-stack --stack-name challengeStack --template-body file://template.yaml
```

> 💡 Para investigar uma falha sem o rollback apagar tudo, dá para criar a pilha com `--on-failure DO_NOTHING`.



## 🔍 Pontos de atenção

| Sintoma | Causa provável | Onde conferir |
|---|---|---|
| `ValidationError` ao validar | **Recuo** ou sintaxe de YAML errados | `validate-template` aponta a linha |
| Falha na **instância** (`InvalidAMIID`/parâmetro) | O parâmetro do SSM da AMI não existe, ou o laboratório não deixa ler | Usar outro caminho do SSM ou informar um **ID de AMI** da Região por parâmetro |
| Erro de **permissão** | O laboratório limita os serviços | Ler o `ResourceStatusReason` dos eventos |
| `Resource handler returned message: ... already exists` | Sobrou **pilha ou recurso** de uma tentativa anterior | Excluir a pilha antiga |
| Pilha em `ROLLBACK_COMPLETE` | A criação falhou e foi desfeita | Excluir a pilha e recriar depois de corrigir o modelo |
| Gateway de internet "não aparece" conectado | Faltou o **`VPCGatewayAttachment`** | Conferir o recurso `AttachGateway` |

---

## 🧭 Meu método de trabalho

1. **Transformar o enunciado em uma lista de recursos** e desenhar as dependências
2. **Escrever o modelo em partes** e validar a sintaxe antes de implantar
3. **Usar parâmetros** e referências (`!Ref`), sem valores fixos
4. **Ler os eventos da pilha** em caso de erro, em vez de tentar às cegas
5. **Corrigir uma coisa por vez** e repetir
6. **Conferir os recursos** criados e os `Outputs`
7. **Excluir a pilha** e **encerrar o laboratório** ao final

---

## 🧠 O que eu aprendi

- Montar um modelo do CloudFormation **do zero**, só pelas exigências, consultando a documentação dos tipos de recurso
- O gateway de internet **precisa ser ligado à VPC** com `VPCGatewayAttachment`
- Dá para usar **`!Ref`**, **`!Select`** e **`!GetAZs`** para tornar o modelo independente da AZ e da Região
- O **parâmetro do SSM** entrega a AMI mais recente, sem ID fixo
- `validate-template` e a leitura dos **eventos da pilha** aceleram a iteração
- Uma **sub-rede privada** não tem rota para o gateway de internet, e o gateway sozinho **não** torna a sub-rede pública

> ℹ️ O enunciado pede um gateway de internet na VPC, mas **não pede tabelas de rotas nem NAT**. Por isso a instância fica na sub-rede privada **sem rota para a internet**, o que atende ao desafio. Para dar saída à internet, seriam necessários uma **tabela de rotas** e um **gateway NAT** (como no laboratório de VPC).

## ✅ Boas práticas que levo daqui

- **Parametrizar** o modelo e **marcar os recursos com tags** (`Name`)
- Usar **parâmetros do SSM** para AMIs, em vez de fixar IDs
- **Validar** o modelo antes de implantar
- ⚠️ **Evitar SSH aberto para `0.0.0.0/0`**: o desafio exige, mas em ambientes reais o ideal é **restringir a IPs conhecidos** ou usar o **Session Manager**
- **Guardar o modelo em controle de versão** (Git)
- **Excluir a pilha** ao terminar o teste e **encerrar o laboratório** ao final

---

## 📚 Próximos passos

- [ ] Adicionar **tabela de rotas** e **gateway NAT** para a instância privada acessar a internet
- [ ] Restringir o SSH ao **meu IP** (por parâmetro) ou trocar pelo **Session Manager**
- [ ] Criar uma **sub-rede pública** e um **bastion**
- [ ] Usar **`Outputs`** com `Export` para reaproveitar valores em outras pilhas
- [ ] Validar com **`cfn-lint`** e usar **change sets** nas atualizações
- [ ] Documentar os próximos labs do re/Start neste repositório

---

## 👤 Autor

**Werther Crisley**
🔗 [GitHub](https://github.com/WertherCrisley)