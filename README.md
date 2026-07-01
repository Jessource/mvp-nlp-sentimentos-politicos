# MVP - Classificação de Sentimentos em Tweets Políticos


[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Jessource/mvp-nlp-sentimentos-politicos/blob/main/MVP_ML_Analytics_20261.ipynb)

## Sobre o Projeto

Este projeto foi desenvolvido como MVP da disciplina de Machine Learning & Analytics da PUC-Rio.

O objetivo é classificar automaticamente o sentimento de tweets com temática política em três categorias:

- Positivo
- Negativo
- Neutro

Para isso, foram utilizadas técnicas de Processamento de Linguagem Natural (NLP) e modelos clássicos de Machine Learning.

---

## Dataset

Dataset utilizado:

https://www.kaggle.com/datasets/augustop/portuguese-tweets-for-sentiment-analysis

Total de registros utilizados: **114.874 tweets**

Arquivos utilizados:

- TweetsWithTheme.csv
- TweetsNeutralHash.csv
- TweetsNeutralNews.csv

---

## Tecnologias Utilizadas

- Python
- Pandas
- NumPy
- Scikit-Learn
- Matplotlib
- NLP
- TF-IDF

---

## Metodologia

### Pré-processamento

- Conversão para minúsculas
- Remoção de links
- Remoção de menções (@)
- Remoção de hashtags (#)
- Remoção de caracteres especiais
- Remoção de espaços extras

### Vetorização

Foi utilizada a técnica TF-IDF para transformar os textos em representações numéricas.

### Modelos Avaliados

- Baseline (classe mais frequente)
- Naive Bayes
- Regressão Logística
- SVM Linear

### Otimização

Foi realizada busca de hiperparâmetros utilizando validação cruzada estratificada (Stratified K-Fold).

---

## Resultados

| Modelo | Accuracy | F1-Score |
|----------|----------:|----------:|
| Baseline | 0.46 | 0.29 |
| Naive Bayes | 0.80 | 0.80 |
| Regressão Logística | 0.84 | 0.84 |
| SVM Linear | 0.84 | 0.84 |

### Melhor Modelo

SVM Linear otimizado.

Resultados finais:

- Accuracy: 84%
- F1-Score ponderado: 0.84

---

## Como Executar


Basta abrir o notebook:

`MVP_ML_Analytics_20261.ipynb`

e executar todas as células.

Os datasets são carregados automaticamente a partir deste repositório GitHub através de URLs públicas.

---

## Estrutura do Repositório

```text
.
├── MVP_ML_Analytics_20261.ipynb
├── TweetsWithTheme.csv
├── TweetsNeutralHash.csv
└── TweetsNeutralNews.csv
```

---

## Autora

Jessica Souza de Lima

PUC-Rio - Pós-Graduação em Ciência de Dados e Analytics
