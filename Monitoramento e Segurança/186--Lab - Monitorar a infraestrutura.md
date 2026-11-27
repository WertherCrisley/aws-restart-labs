# 📡 AWS re/Start — Infraestrutura de Monitoramento (CloudWatch, Events e AWS Config)

Laboratório prático do programa **AWS re/Start** que reúne várias camadas de **monitoramento e conformidade**: instalei o **agente do CloudWatch** em uma instância EC2 com o **Systems Manager**, coletei **logs e métricas**, criei um **filtro de métrica e um alarme** a partir dos logs, configurei **notificações em tempo real** com o **CloudWatch Events** e verifiquei a **conformidade da infraestrutura** com o **AWS Config**.

![CloudWatch](https://img.shields.io/badge/AWS-CloudWatch-FF4F8B?logo=amazoncloudwatch&logoColor=white)
![Systems Manager](https://img.shields.io/badge/AWS-Systems_Manager-FF9900?logo=amazonaws&logoColor=white)
![AWS Config](https://img.shields.io/badge/AWS-Config-FF9900?logo=amazonaws&logoColor=white)
![Status](https://img.shields.io/badge/status-conclu%C3%ADdo-success)

---

## 🎯 Objetivos do laboratório

- Usar o **Systems Manager Run Command** para instalar o **agente do CloudWatch** em instâncias EC2
- Monitorar **logs de aplicação** com o **CloudWatch Agent** e o **CloudWatch Logs**
- Monitorar **métricas do sistema** com o agente e as **métricas do CloudWatch**
- Criar **notificações em tempo real** com o **CloudWatch Events**
- Acompanhar a **conformidade** da infraestrutura com o **AWS Config**

## 🧠 As quatro peças do monitoramento

| Serviço / recurso | O que faz | Exemplo neste lab |
|---|---|---|
| **CloudWatch Logs** | Coleta e guarda **logs** | Logs de acesso e de erro do Apache |
| **CloudWatch Metrics** | Armazena **métricas** de desempenho | CPU, disco e memória |
| **CloudWatch Events** (hoje, **Amazon EventBridge**) | Reage a **mudanças** nos recursos quase em tempo real | Aviso quando uma instância é interrompida |
| **AWS Config** | **Registra configurações** e avalia **conformidade** | Todos os recursos têm a tag `project`? |

> 💡 **Monitoramento x conformidade:** o CloudWatch responde "**como o sistema está agora?**", enquanto o AWS Config responde "**os recursos estão configurados como deveriam?**".

---

## 🧩 O que eu fiz

### Tarefa 1: Instalar e configurar o agente do CloudWatch

O **agente do CloudWatch** roda **dentro da instância** e coleta o que o CloudWatch padrão não enxerga:
- Métricas em nível de sistema (**memória**, **espaço em disco**, CPU detalhada)
- **Logs** de sistema e de aplicação (Linux e Windows)
- Métricas personalizadas (StatsD e collectd)
- Também serve para servidores **on-premises** (ambientes híbridos)

**1. Instalar o agente com o *Run Command*** (Systems Manager → Run Command):

| Campo | Valor |
|---|---|
| Documento | `AWS-ConfigureAWSPackage` |
| Ação | **Install** |
| Nome | `AmazonCloudWatchAgent` |
| Versão | `latest` |
| Destino | Instância `Web Server` (escolhida manualmente) |

O status geral foi para **Com êxito**, e na saída vi o pacote **instalado com sucesso**. (A etapa que "pula" a pasta de download é **só para Windows**, e pode ser ignorada em instância Linux.)

**2. Guardar a configuração do agente no *Parameter Store***
Em **Parameter Store → Create parameter**:

| Campo | Valor |
|---|---|
| Nome | `Monitor-Web-Server` |
| Descrição | `Collect web logs and system metrics` |
| Valor | A configuração JSON do agente (resumida abaixo) |

```json
{
  "logs": { "logs_collected": { "files": { "collect_list": [
    { "log_group_name": "HttpAccessLog", "file_path": "/var/log/httpd/access_log", "log_stream_name": "{instance_id}" },
    { "log_group_name": "HttpErrorLog",  "file_path": "/var/log/httpd/error_log",  "log_stream_name": "{instance_id}" }
  ]}}},
  "metrics": { "metrics_collected": {
    "cpu":    { "measurement": ["cpu_usage_idle","cpu_usage_iowait","cpu_usage_user","cpu_usage_system"], "metrics_collection_interval": 10 },
    "disk":   { "measurement": ["used_percent","inodes_free"], "metrics_collection_interval": 10 },
    "diskio": { "measurement": ["io_time"], "metrics_collection_interval": 10 },
    "mem":    { "measurement": ["mem_used_percent"], "metrics_collection_interval": 10 },
    "swap":   { "measurement": ["swap_used_percent"], "metrics_collection_interval": 10 }
  }}
}
```

| Parte | O que configura |
|---|---|
| `logs` | Envia o **log de acesso** e o **log de erro** do Apache para **dois grupos de logs** |
| `log_stream_name: {instance_id}` | Cada instância gera seu **próprio fluxo**, com o ID dela no nome |
| `metrics` | Coleta **CPU, disco, I/O de disco, memória e swap** a cada **10 segundos** |

**3. Iniciar o agente com a configuração salva** (Run Command):

| Campo | Valor |
|---|---|
| Documento | `AmazonCloudWatch-ManageAgent` |
| Ação | **configure** |
| Modo | `ec2` |
| Origem da configuração | `ssm` |
| Local da configuração | `Monitor-Web-Server` |
| Reinício | **sim** |
| Destino | `Web Server` |

> O documento de comando lê o **Parameter Store** para buscar a configuração. Assim, **a configuração fica centralizada** e pode ser reaplicada a várias instâncias.

### Tarefa 2: Monitorar logs com o CloudWatch Logs

**Gerando dados de log:** abri o **IP do servidor web** no navegador (página de teste do Apache) e depois uma página **inexistente** (`/start`), o que gera um **erro 404**.

**Conferindo no CloudWatch → Log groups:** apareceram **`HttpAccessLog`** e **`HttpErrorLog`**. No fluxo (nomeado com o **ID da instância**), vi as requisições `GET`, inclusive a de `/start` com código **404**.

> **Lição:** os logs chegam ao CloudWatch **sem eu precisar entrar na máquina**, e dá para reunir logs de **vários servidores** (por exemplo, uma frota com Auto Scaling) em um só lugar.

**Criando um filtro de métrica** (`HttpAccessLog` → Ações → Criar filtro de métrica):

```
[ip, id, user, timestamp, request, status_code=404, size]
```

- O padrão **descreve os campos** de cada linha do log e filtra só as de **`status_code = 404`** (página não encontrada)
- Testei o padrão com o fluxo da instância e vi o resultado com **404**

| Campo | Valor |
|---|---|
| Nome do filtro | `404Errors` |
| Namespace da métrica | `LogMetrics` |
| Nome da métrica | `404Errors` |
| Valor da métrica | `1` (cada linha encontrada conta 1) |

**Criando um alarme a partir da métrica:**

| Campo | Valor |
|---|---|
| Período | 1 minuto |
| Condição | `404Errors` **maior ou igual a 5** |
| Notificação | **Novo tópico SNS** com meu e-mail |
| Nome | `404 Errors` |
| Descrição | `Alert when too many 404s detected on an instance` |

Confirmei a assinatura pelo e-mail. O alarme apareceu primeiro como **Dados insuficientes** (laranja), por ainda não ter recebido dados. Depois, acessei **pelo menos cinco páginas inexistentes**, esperei **1 a 2 minutos**, e o alarme passou para **Em alarme** (vermelho). Recebi o **e-mail de alerta** ✅.

> **Lição:** dá para transformar **qualquer padrão encontrado nos logs** em uma **métrica** e, depois, em um **alarme**, **sem mudar o código da aplicação**.

### Tarefa 3: Monitorar métricas da instância

| Origem | O que mostra |
|---|---|
| **EC2 → aba Monitoramento** (métricas padrão) | A instância vista **"de fora"**, como máquina virtual: CPU, rede e disco |
| **CloudWatch → Métricas → namespace `CWAgent`** (agente) | O que acontece **"por dentro"**: **espaço em disco** (dispositivo, tipo de sistema de arquivos, host, caminho) e **memória** (por host) |

> **Lição:** as métricas padrão **não mostram memória livre nem espaço em disco**, porque são dados de **dentro do sistema operacional**. Por isso o **agente** é necessário.

### Tarefa 4: Notificações em tempo real (CloudWatch Events)

Em **Events → Rules → Create rule**:

| Campo | Valor |
|---|---|
| Serviço | **Elastic Compute Cloud (EC2)** |
| Tipo de evento | **Notificação de alteração do estado da instância EC2** |
| Estados | **stopped** e **terminated** |
| Destino | **Tópico SNS** (o tópico padrão de alarmes) |
| Nome da regra | `Instance_Stopped_Terminated` |

**Teste:** **interrompi** a instância `Web Server`. Depois de cerca de um minuto, ela foi para **Stopped** e chegou um **e-mail com os detalhes do evento**, em **JSON**.

> 💡 Para uma mensagem **mais legível**, dá para colocar uma **função AWS Lambda** entre a regra e o SNS para formatar o texto.
> 📱 O SNS também pode enviar **SMS**, mas isso exige configuração adicional na conta.

### Tarefa 5: Conformidade com o AWS Config

O **AWS Config** **grava continuamente** as configurações dos recursos e **avalia** se estão de acordo com as regras. Ele ajuda em **auditoria**, **análise de segurança**, **gerenciamento de mudanças** e **troubleshooting**.

Ativei o serviço (*Get started*) e adicionei **duas regras gerenciadas**:

| Regra | O que verifica | Parâmetro |
|---|---|---|
| **`required-tags`** | Recursos **sem uma tag obrigatória** | `tag1Key` = `project` |
| **`ec2-volume-inuse-check`** | **Volumes EBS não anexados** a uma instância | — |

**Resultados esperados** (depois de alguns minutos de avaliação):
- `required-tags`: a instância **`Web Server` é compatível** (tem a tag `project`) e **vários outros recursos não são**
- `ec2-volume-inuse-check`: **um volume compatível** (anexado) e **um não compatível** (sem anexo)

> Existe uma **biblioteca grande de regras prontas**, e também dá para **criar regras próprias** com o **Lambda**.

---

## 💡 O que eu aprendi

- **Observabilidade tem camadas:** **logs**, **métricas**, **eventos** e **configuração/conformidade** respondem a perguntas diferentes
- O **Systems Manager** instala e configura o agente **sem eu precisar acessar a instância**
- **Guardar a configuração no Parameter Store** centraliza e padroniza o monitoramento
- **Filtro de métrica + alarme** transformam **logs em alertas**
- Métricas **"de fora"** (EC2) e **"de dentro"** (agente) se **complementam**
- **Eventos** permitem **reagir a mudanças** (como uma instância interrompida)
- O **AWS Config** ajuda a **provar conformidade** e **encontrar recursos fora do padrão** (sem tag, volumes órfãos)
- **Tags** não são só organização: viram **regra de governança**

> 💰 **Custos:** logs, alarmes, métricas personalizadas e o AWS Config **geram cobrança** em conta própria. Em um ambiente real, vale revisar o que está ativo.

## ✅ Boas práticas que levo daqui

- **Monitorar de dentro e de fora** das instâncias
- **Centralizar logs** no CloudWatch Logs
- **Criar alarmes** para padrões que indicam problema (erros 404/5xx, picos de CPU)
- **Reagir a eventos** importantes com notificações
- **Padronizar tags** e verificar com o AWS Config
- **Limpar recursos não usados** (volumes órfãos)
- **Encerrar o laboratório** ao final para liberar os recursos

---

## 📚 Próximos passos

- [ ] Criar uma **função Lambda** para formatar a notificação de eventos
- [ ] Explorar o **CloudWatch Logs Insights** para consultar logs
- [ ] Montar um **painel (dashboard)** com as métricas do `CWAgent`
- [ ] Instalar o agente **automaticamente** em novas instâncias (State Manager ou *user data*)
- [ ] Criar **regras do AWS Config** personalizadas
- [ ] Documentar os próximos labs do re/Start neste repositório

---

## 👤 Autor

**Werther Crisley**
🔗 [GitHub](https://github.com/WertherCrisley)