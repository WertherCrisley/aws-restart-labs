# 🧱 AWS re/Start — Automação com o AWS CloudFormation

Laboratório prático do programa **AWS re/Start** sobre **infraestrutura como código**. Implantei uma **pilha (*stack*) do AWS CloudFormation** que cria uma **VPC** e um **grupo de segurança**, depois **editei o modelo YAML** para adicionar um **bucket do Amazon S3** e uma **instância EC2**, atualizei a pilha e, no fim, **excluí a pilha** para o CloudFormation apagar tudo sozinho.

![AWS](https://img.shields.io/badge/AWS-CloudFormation-FF4F8B?logo=amazonaws&logoColor=white)
![YAML](https://img.shields.io/badge/Modelo-YAML-CB171E?logo=yaml&logoColor=white)
![IaC](https://img.shields.io/badge/Infra-como%20C%C3%B3digo-232F3E)
![EC2](https://img.shields.io/badge/AWS-EC2-FF9900?logo=amazonaws&logoColor=white)
![Status](https://img.shields.io/badge/status-conclu%C3%ADdo-success)

---

## 🎯 Objetivos do laboratório

- **Implantar uma pilha** do CloudFormation com uma **VPC** e um **grupo de segurança**
- **Configurar a pilha** com mais recursos, como um **bucket do S3** e uma **instância EC2**
- **Terminar a pilha** e os recursos que ela criou

⏱️ Duração aproximada: **45 minutos**

## 💡 Por que usar o CloudFormation?

Implantar infraestrutura **de forma consistente e confiável** é difícil quando depende de pessoas seguindo procedimentos à mão, sem atalhos não documentados, e às vezes **fora do horário comercial**. O CloudFormation resolve isso: a infraestrutura é **definida em um modelo** que pode ser **implantado automaticamente**, até em **horários agendados**.

## 🧠 Conceitos usados

| Conceito | O que é | Neste lab |
|---|---|---|
| **Infraestrutura como código (IaC)** | Definir a infraestrutura em arquivos, em vez de clicar no console | Modelo `task1.yaml` |
| **Modelo (*template*)** | Arquivo YAML ou JSON que descreve os recursos | `task1.yaml` → `task2.yaml` → `task3.yaml` |
| **Pilha (*stack*)** | Conjunto de recursos criados e gerenciados **juntos** a partir de um modelo | Pilha `Lab` |
| **`Parameters`** | Entradas pedidas na hora da implantação | CIDRs da VPC e da sub-rede; `AmazonLinuxAMIID` |
| **`Resources`** | A infraestrutura a ser criada | VPC, grupo de segurança, bucket, instância |
| **`Outputs`** | Informações selecionadas sobre os recursos da pilha | Grupo de segurança padrão da VPC |
| **`!Ref`** | Referência a outro recurso ou parâmetro do mesmo modelo | `VpcId: !Ref VPC` |
| **Atualização de pilha** | Aplica um modelo novo, mexendo **só no que mudou** | Adicionar bucket e instância |
| **Conjunto de alterações (*change set*)** | Pré-visualização do que a atualização vai fazer | Mostra "Adicionar" no bucket/instância |
| **SSM Parameter Store** | Guarda valores, inclusive **IDs de AMI atualizados** | Busca a AMI mais recente |

---

## 🧩 O que eu fiz

### Tarefa 1: Implantar uma pilha do CloudFormation

#### Analisar o modelo
Baixei o `task1.yaml` e li no **editor de texto** (não em processador de texto). Ele tem três seções:

| Seção | O que o modelo define |
|---|---|
| **`Parameters`** | Pede **dois intervalos CIDR** (VPC e sub-rede), com **valores padrão** |
| **`Resources`** | A **VPC** e um **grupo de segurança** |
| **`Outputs`** | O **grupo de segurança padrão** da VPC criada |

> 💡 O **YAML** depende de **recuo e hifens**. Os modelos também podem ser escritos em **JSON**.

#### Criar a pilha
Em **CloudFormation → Criar pilha → Fazer upload de um arquivo de modelo**:

| Etapa | Configuração |
|---|---|
| Modelo | `task1.yaml` |
| Nome da pilha | `Lab` |
| Parâmetros | Valores padrão (CIDR da VPC e da sub-rede) |
| Opções | Padrão |
| Revisão | Concordei com o uso de **nomes personalizados** (`CAPABILITY_NAMED_IAM`, por haver recursos com nome próprio) |

O status foi de **`CREATE_IN_PROGRESS`** para **`CREATE_COMPLETE`**.

- **Eventos**: mostra, em ordem inversa, o que o CloudFormation fez (começar e concluir cada recurso) e **os erros**, se houver
- **Recursos**: lista o que foi criado. O CloudFormation descobre **a ordem certa** (a VPC antes da sub-rede)

---

### Tarefa 2: Adicionar um bucket do S3 à pilha

Aqui não havia passo a passo: precisei **descobrir pela documentação** (*Trechos de modelo do Amazon S3*). Um bucket sem propriedades precisa de **só duas linhas**, na seção `Resources`:

```yaml
Resources:
  # ... (recursos que já existiam)

  MyBucket:
    Type: AWS::S3::Bucket
```

| Linha | Significado |
|---|---|
| `MyBucket:` | O **identificador lógico** do recurso no modelo (nome livre) |
| `Type: AWS::S3::Bucket` | O **tipo** do recurso |

> ⚠️ O **recuo** são **dois espaços** por nível, e o bucket precisa ficar **dentro de `Resources`**.

**Atualizar a pilha:** **Lab → Atualizar → Substituir modelo atual → Fazer upload de um arquivo de modelo** (o `task1.yaml` editado) e fui avançando.

Na pré-visualização apareceu **só a adição de um bucket do S3**, com tudo o mais **inalterado**. Depois de um minuto, o status foi para **`UPDATE_COMPLETE`**, e o bucket apareceu em **Recursos**, com um **nome aleatório** gerado pelo CloudFormation para não conflitar com outros buckets.

> 💡 Adicionar recursos a uma pilha existente é rápido, porque o que já existe **não é recriado**.

---

### Tarefa 3: Adicionar uma instância EC2 à pilha

Uma instância é mais complexa que um bucket: precisa de **AMI, grupo de segurança e sub-rede**.

#### 1. Parâmetro da AMI
Na seção `Parameters`, adicionei:

```yaml
  AmazonLinuxAMIID:
    Type: AWS::SSM::Parameter::Value<AWS::EC2::Image::Id>
    Default: /aws/service/ami-amazon-linux-latest/amzn2-ami-hvm-x86_64-gp2
```

Esse parâmetro consulta o **Systems Manager Parameter Store** e traz a **AMI mais recente do Amazon Linux 2** da Região da pilha. Assim, o mesmo modelo funciona em **qualquer Região**, sem um ID de AMI para cada uma.

#### 2. Recurso da instância
Na seção `Resources`, usando `!Ref` para os recursos que já existiam no modelo:

```yaml
  AppServer:
    Type: AWS::EC2::Instance
    Properties:
      ImageId: !Ref AmazonLinuxAMIID
      InstanceType: t3.micro
      SecurityGroupIds:
        - !Ref AppSecurityGroup
      SubnetId: !Ref PublicSubnet
      Tags:
        - Key: Name
          Value: App Server
```

| Propriedade | Valor |
|---|---|
| `ImageId` | Referência ao parâmetro `AmazonLinuxAMIID` |
| `InstanceType` | `t3.micro` |
| `SecurityGroupIds` | **Lista** com `AppSecurityGroup` (definido no modelo) |
| `SubnetId` | Referência a `PublicSubnet` (definida no modelo) |
| `Tags` | `Name` = `App Server` |

> 💡 O `!Ref` liga os recursos entre si. Assim o CloudFormation entende as **dependências** e cria tudo **na ordem correta**.
> ⚠️ `SecurityGroupIds` espera uma **lista** (por isso o hífen na linha de baixo), mesmo com um só grupo.

Atualizei a pilha como na tarefa anterior, conferindo a **pré-visualização** (só a **instância** como adição). A instância **App Server** apareceu em **Recursos** (e no console do EC2).


---

### Tarefa 4: Excluir a pilha

**CloudFormation → Lab → Excluir → Excluir pilha.** O status foi para **`DELETE_IN_PROGRESS`** e, depois de alguns minutos, a pilha desapareceu.

O CloudFormation **excluiu automaticamente tudo que criou**: o **bucket**, a **instância EC2** e a **VPC** com seus componentes. Conferi nos consoles do S3, do EC2 e da VPC ✅

> 💡 Excluir uma pilha **limpa tudo de uma vez**, sem sobrar recurso esquecido gerando custo.
> ⚠️ Um bucket **com objetos** não é excluído sozinho: o bucket precisa estar **vazio** (ou ter política de retenção própria).

---

## 🧭 Meu método de trabalho

1. **Ler o modelo inteiro** (parâmetros, recursos e saídas) antes de implantar
2. **Fazer mudanças pequenas** e atualizar a pilha **uma coisa por vez**
3. **Olhar a pré-visualização** (change set) antes de confirmar uma atualização
4. **Consultar a documentação** de cada tipo de recurso (`AWS::S3::Bucket`, `AWS::EC2::Instance`)
5. **Cuidar do recuo e das referências** (`!Ref`) no YAML
6. **Acompanhar** a aba **Eventos** quando algo falha
7. **Excluir a pilha** e **encerrar o laboratório** ao final

---

## 🧠 O que eu aprendi

- O **CloudFormation** transforma a infraestrutura em um **arquivo reutilizável, versionável e repetível**
- Um modelo tem **`Parameters`**, **`Resources`** e **`Outputs`**
- O **YAML** é sensível a **recuo**, e cada recurso tem **identificador** e **tipo**
- O **`!Ref`** liga recursos e define a **ordem de criação**
- Uma **atualização** altera **só o que mudou**, e a **pré-visualização** mostra isso antes
- O parâmetro do **SSM** (`AWS::SSM::Parameter::Value`) busca a **AMI mais recente** e deixa o modelo **independente da Região**
- **Excluir a pilha** exclui **todos os recursos** criados por ela
- A documentação da AWS é a principal fonte para **descobrir como escrever cada recurso**

## ✅ Boas práticas que levo daqui

- Tratar a infraestrutura **como código**, em **controle de versão** (Git)
- **Revisar a pré-visualização** antes de atualizar pilhas importantes
- Usar **parâmetros** para evitar valores fixos no modelo (Região, CIDR, AMI)
- **Marcar os recursos com tags** (como `Name`) para identificá-los
- **Não editar à mão**, pelo console, recursos gerenciados por uma pilha (evita o **desvio de configuração**)
- **Excluir a pilha** ao terminar um ambiente de teste, para não gerar custo
- **Encerrar o laboratório** ao final para liberar os recursos

---



## 📚 Próximos passos

- [ ] Criar a pilha **pela AWS CLI** (`aws cloudformation deploy`)
- [ ] Guardar os modelos em um **repositório Git** e validar com **cfn-lint**
- [ ] Usar **`Outputs`** para expor IDs e **`Fn::Sub`** / **`!GetAtt`** para ligar recursos
- [ ] Adicionar **mapeamentos (`Mappings`)** e **condições (`Conditions`)** ao modelo
- [ ] Reconstruir os labs anteriores de rede (VPC, bastion, NAT) como **modelos do CloudFormation**
- [ ] Documentar os próximos labs do re/Start neste repositório

---

## 👤 Autor

**Werther Crisley**
🔗 [GitHub](https://github.com/WertherCrisley)