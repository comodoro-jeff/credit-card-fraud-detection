# Credit Card Fraud Detection

Este repositório apresenta uma prova de conceito de Ciência de Dados e Machine Learning voltada à detecção de fraudes em transações com cartão de crédito. O projeto explora técnicas de classificação para dados desbalanceados, comparação de modelos preditivos, otimização de limiares de decisão e interpretabilidade utilizando SHAP.

## Sobre o Projeto

O projeto consiste no desenvolvimento de um fluxo de análise e modelagem preditiva para identificar transações potencialmente fraudulentas em operações com cartão de crédito.

O principal desafio está no forte desbalanceamento da base de dados, na qual as transações legítimas representam aproximadamente 99,83% das observações, enquanto as fraudes correspondem a apenas 0,17%.

Nesse cenário, a utilização isolada da acurácia pode produzir avaliações enganosas, uma vez que um classificador pode apresentar elevada taxa de acerto simplesmente classificando todas as transações como legítimas.

Por esse motivo, o projeto prioriza a identificação da classe minoritária e utiliza métricas como Recall, Precision e F1-score para avaliar o desempenho dos modelos.

## Objetivo

Explorar, de forma prática, o desenvolvimento de uma solução de detecção de fraudes, contemplando:

- exploração e análise dos dados;
- identificação e tratamento do desbalanceamento entre classes;
- preparação e transformação das variáveis;
- treinamento e comparação de diferentes algoritmos de classificação;
- otimização de hiperparâmetros;
- ajuste do limiar de decisão;
- avaliação dos modelos utilizando métricas adequadas a problemas desbalanceados;
- interpretação das previsões por meio de técnicas de explicabilidade.

## Dataset

Foi utilizado o conjunto de dados **Credit Card Fraud Detection**, disponibilizado publicamente pelo Kaggle e hospedado no Google Cloud Storage.

**Fonte:** [Credit Card Fraud Detection Dataset](https://storage.googleapis.com/download.tensorflow.org/data/creditcard.csv)

A base contém transações realizadas por cartões de crédito, sendo composta pelas seguintes variáveis:

| Variável | Descrição |
|---|---|
| `Time` | Tempo decorrido desde a primeira transação registrada |
| `Amount` | Valor da transação |
| `V1` a `V28` | Variáveis transformadas por PCA para proteção de informações sensíveis |
| `Class` | Variável-alvo: 0 para transações legítimas e 1 para fraudes |

O conjunto possui aproximadamente 284 mil transações, com uma pequena proporção de registros fraudulentos.

Os dados não estão incluídos neste repositório. O notebook realiza o download diretamente da fonte original durante sua execução.

## Funcionamento

O projeto foi organizado em etapas independentes de análise, preparação, treinamento, avaliação e interpretação dos modelos.

### 1. Análise Exploratória

Inicialmente, são realizadas a inspeção da base, a análise das variáveis, a identificação de valores ausentes e a verificação da distribuição das classes.

Também são exploradas as características das variáveis temporais e monetárias.

### 2. Preparação dos Dados

A preparação contempla:

- transformação logarítmica da variável `Amount` utilizando `np.log1p`;
- padronização das variáveis com `StandardScaler`;
- separação dos dados em conjuntos de treinamento, validação e teste;
- utilização de divisão estratificada para preservar a proporção das classes.

O conjunto de teste permanece isolado durante o treinamento, a otimização dos hiperparâmetros e a escolha do limiar de decisão.

### 3. Modelagem

Foram implementados e comparados três algoritmos de classificação:

- Regressão Logística;
- Random Forest;
- XGBoost.

Para lidar com o desbalanceamento, foram utilizadas estratégias de ponderação das classes, incluindo `class_weight='balanced'` e `scale_pos_weight`.

A Regressão Logística também foi submetida à otimização de hiperparâmetros utilizando GridSearchCV, com o Recall como critério de seleção.

### 4. Avaliação dos Modelos

A avaliação considera principalmente o desempenho na identificação de transações fraudulentas.

As métricas utilizadas incluem:

- **Recall:** proporção de fraudes reais identificadas pelo modelo;
- **Precision:** proporção das transações classificadas como fraude que realmente eram fraudulentas;
- **F1-score:** média harmônica entre Precision e Recall;
- **ROC-AUC:** capacidade de discriminação entre as classes;
- **Average Precision:** resumo do desempenho da curva Precision-Recall.

Também são utilizadas matrizes de confusão e relatórios de classificação para facilitar a interpretação dos resultados.

### 5. Otimização do Limiar de Decisão

Além do limiar padrão de 0,50, são investigados outros valores, incluindo o limiar de 0,30 sugerido na proposta do desafio.

O ajuste é realizado utilizando o conjunto de validação, permitindo analisar o equilíbrio entre a identificação de fraudes e a ocorrência de falsos positivos.

A escolha do limiar final considera a maximização do F1-score na validação.

### 6. Interpretabilidade

Para compreender o comportamento dos modelos, são utilizadas técnicas de análise de importância das variáveis e SHAP (SHapley Additive exPlanations).

A análise contempla:

- importância global das variáveis;
- influência das características sobre as previsões;
- explicação individual de uma transação;
- identificação dos fatores que contribuíram para aumentar ou reduzir a previsão de fraude.

O SHAP é aplicado ao melhor modelo baseado em árvores, selecionado pela Average Precision no conjunto de validação.

## Tecnologias

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- XGBoost
- SHAP
- Jupyter Notebook
- Google Colab

## Estrutura do Projeto

```text
credit-card-fraud-detection/
│
├── notebooks/
│   └── credit_card_fraud_detection.ipynb
│
├── .gitignore
├── README.md
└── requirements.txt
```

## Execução

O projeto foi desenvolvido e executado no Google Colab, mas também pode ser reproduzido em um ambiente Python local compatível com as dependências utilizadas.

### Google Colab

A maneira mais simples de executar o projeto é por meio do Google Colab.

[![Abrir no Google Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/comodoro-jeff/credit-card-fraud-detection/blob/main/notebooks/credit_card_fraud_detection.ipynb)

Após abrir o notebook:

1. Execute as células em ordem, do início ao fim.
2. Aguarde o download automático do dataset.
3. Aguarde as etapas de treinamento e avaliação dos modelos.
4. Consulte as tabelas, métricas e visualizações geradas.

Não é necessário realizar o download manual da base de dados.

### Execução Local

Para executar o projeto localmente, é necessário possuir Python e Jupyter Notebook instalados.

Clone o repositório:

```bash
git clone https://github.com/comodoro-jeff/credit-card-fraud-detection.git
```

Acesse o diretório:

```bash
cd credit-card-fraud-detection
```

Crie e ative um ambiente virtual:

```bash
python -m venv .venv
```

No Linux:

```bash
source .venv/bin/activate
```

No Windows:

```bash
.venv\Scripts\activate
```

Instale as dependências:

```bash
pip install -r requirements.txt
```

Inicie o Jupyter Notebook:

```bash
jupyter notebook
```

Abra o arquivo:

```text
notebooks/credit_card_fraud_detection.ipynb
```

Execute as células em ordem.

A base de dados será obtida automaticamente pela URL configurada no notebook.

## Resultados

Os resultados experimentais são apresentados diretamente no notebook, incluindo:

- comparação entre os modelos;
- métricas de classificação da classe fraudulenta;
- matrizes de confusão;
- curvas ROC;
- curvas Precision-Recall;
- análise dos diferentes limiares de decisão;
- importância das variáveis;
- explicações globais e individuais utilizando SHAP.

As métricas e visualizações são produzidas durante a execução do experimento, permitindo acompanhar o desempenho dos modelos e comparar suas características.

## Limitações

Este projeto deve ser entendido como uma prova de conceito acadêmica de detecção de fraudes, não como um sistema financeiro pronto para utilização em produção.

As variáveis `V1` a `V28` foram previamente transformadas por PCA, limitando a interpretação direta de seus significados originais.

Além disso, a utilização de uma divisão aleatória dos dados não representa necessariamente todas as condições encontradas em um ambiente financeiro real, especialmente diante de mudanças temporais no comportamento das transações.

O ajuste de limiar e as estratégias de ponderação também envolvem compromissos entre a identificação de fraudes e a quantidade de falsos positivos.

## Possíveis Melhorias

Entre as possibilidades de evolução do projeto estão:

- experimentação com técnicas de undersampling e oversampling;
- utilização de SMOTE para geração de observações sintéticas da classe minoritária;
- comparação com outros algoritmos de classificação;
- ampliação da busca de hiperparâmetros;
- engenharia de atributos baseada no comportamento temporal das transações;
- avaliação utilizando validação temporal;
- investigação de técnicas adicionais de explicabilidade;
- análise de custos associados a falsos positivos e falsos negativos;
- desenvolvimento de mecanismos de monitoramento de mudanças no comportamento dos dados.

## Contexto do Projeto

Projeto desenvolvido como exercício prático de Ciência de Dados e Machine Learning, com foco na aplicação de técnicas de classificação em conjuntos de dados altamente desbalanceados.

O trabalho explora o fluxo completo de um experimento de aprendizado de máquina, desde a obtenção e preparação dos dados até a avaliação e interpretação dos modelos.
