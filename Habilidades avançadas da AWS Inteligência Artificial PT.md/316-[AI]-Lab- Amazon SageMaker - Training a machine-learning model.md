# 🤖 AWS re/Start — Treinando um Modelo de Machine Learning (Amazon SageMaker e XGBoost)

Laboratório do programa **AWS re/Start** (módulo de **Machine Learning**) em que, usando o **Amazon SageMaker**, **dividi um conjunto de dados** em partes de **treinamento, validação e teste** e **treinei um modelo** com o algoritmo **XGBoost**. O conjunto de dados contém **medidas biomecânicas da coluna vertebral**, já explorado no laboratório anterior.

![SageMaker](https://img.shields.io/badge/AWS-SageMaker-FF9900?logo=amazonaws&logoColor=white)
![Jupyter](https://img.shields.io/badge/JupyterLab-notebook-F37626?logo=jupyter&logoColor=white)
![XGBoost](https://img.shields.io/badge/Algoritmo-XGBoost-189AB4)
![Status](https://img.shields.io/badge/status-conclu%C3%ADdo-success)

---

## 🎯 Objetivos do laboratório

- **Dividir** os dados em conjuntos de **treinamento**, **validação** e **teste**
- **Treinar** um modelo **XGBoost** no **Amazon SageMaker**

## 🧩 O que eu fiz

1. No console da AWS, abri o **Amazon SageMaker** → **Notebook → Instâncias do bloco de anotações**
2. Abri o **JupyterLab** da instância **`MyNotebook`** (**Open JupyterLab**)
3. No navegador de arquivos, abri o notebook **`3_4-machinelearning.ipynb`** (versão em português, pasta `pt_br`)
4. Selecionei o **kernel `conda_python3`** quando solicitado
5. **Executei o notebook célula por célula**, seguindo as instruções: dividi os dados e treinei o modelo

> O passo a passo do experimento fica **dentro do notebook**. O texto do lab só orienta o acesso ao ambiente.

---

## 🧠 Conceitos principais

### Por que dividir os dados em três conjuntos?

| Conjunto | Para que serve | Analogia |
|---|---|---|
| **Treinamento** | O modelo **aprende** com ele | Estudar a matéria |
| **Validação** | **Ajustar e comparar** o modelo durante o desenvolvimento (escolher parâmetros, saber quando parar) | Fazer simulados |
| **Teste** | **Avaliação final**, com dados que o modelo **nunca viu** | A prova de verdade |

> **Lição:** se o modelo for avaliado com os **mesmos dados** em que treinou, o resultado parece ótimo, mas **não prova que ele funciona com dados novos**. O conjunto de **teste** deve ficar **guardado até o fim**.

> ⚠️ **Vazamento de dados (*data leakage*):** usar informações do conjunto de teste no treinamento ou nas escolhas do modelo **infla artificialmente** o resultado.

### O que é o XGBoost?
O **XGBoost** (*eXtreme Gradient Boosting*) é um algoritmo de **aprendizado supervisionado** muito usado, que constrói **muitas árvores de decisão pequenas, em sequência**. Cada nova árvore tenta **corrigir os erros** das anteriores (*gradient boosting*). Costuma ter **bom desempenho em dados tabulares**, como o conjunto deste lab.

### Por que usar o Amazon SageMaker?
O **SageMaker** é o serviço da AWS para **construir, treinar e implantar** modelos de machine learning. Ele oferece, entre outras coisas:

| Recurso | Para que serve |
|---|---|
| **Instâncias de notebook (JupyterLab)** | Ambiente interativo para explorar dados e escrever o código |
| **Algoritmos integrados** (como o XGBoost) | Algoritmos prontos para treinar sem precisar instalar nada |
| **Treinamento gerenciado** | Executa o treino em **servidores sob demanda**, sem eu gerenciar a infraestrutura |

---

## 🔄 O fluxo do projeto de ML (onde este lab se encaixa)

```
Coletar dados → Explorar/limpar → [ Dividir (treino/validação/teste) → Treinar ] → Avaliar → Implantar
                  (lab anterior)              (este lab)
```



---

## 💡 O que eu aprendi

- **Dividir os dados corretamente** é parte essencial de um projeto de ML
- **Treino, validação e teste** têm papéis diferentes, e o teste **não pode influenciar** o treino
- O **XGBoost** é um algoritmo poderoso para **dados tabulares**
- O **SageMaker** permite **treinar modelos sem gerenciar servidores**
- Um **notebook Jupyter** mistura código, resultados e explicações no mesmo documento

> 💰 **Custos:** em uma conta própria, **instâncias de notebook** e **jobs de treinamento** do SageMaker geram cobrança enquanto estão ativos. Vale **parar a instância de notebook** quando não estiver usando.

## ✅ Boas práticas que levo daqui

- **Separar o conjunto de teste** logo no início e só usá-lo **no final**
- **Evitar vazamento de dados** entre os conjuntos
- **Documentar** as escolhas do experimento (proporções, parâmetros, métricas)
- **Parar os recursos do SageMaker** quando não estiverem em uso
- **Encerrar o laboratório** ao final para liberar os recursos

---


## 📚 Próximos passos

- [ ] **Avaliar** o modelo no conjunto de teste (acurácia, matriz de confusão, precisão e *recall*)
- [ ] **Ajustar hiperparâmetros** do XGBoost
- [ ] **Implantar** o modelo em um *endpoint* do SageMaker e fazer predições
- [ ] Comparar com **outros algoritmos**
- [ ] Documentar os próximos labs do re/Start neste repositório

---

## 👤 Autor

**Werther Crisley**
🔗 [GitHub](https://github.com/WertherCrisley)