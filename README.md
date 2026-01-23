# Exercícios de Machine Learning

Este repositório contém exercícios práticos de Machine Learning desenvolvidos com Python e Scikit-learn.

## 📚 Conteúdo

### 1. Estudo para Prova - Regressão Linear
**Arquivo:** [`exercicios/estudo_prova.ipynb`](exercicios/estudo_prova.ipynb)

Exercício introdutório sobre regressão linear simples.

**Conteúdo:**
- Importação das bibliotecas (NumPy e Scikit-learn)
- Criação de arrays de dados
- Treinamento de modelo de regressão linear
- Predição de valores
- Análise de coeficientes e intercepto

**Tecnologias:**
- `numpy`
- `sklearn.linear_model.LinearRegression`

---

### 2. Classificação com Dataset Iris
**Arquivo:** [`exercicios/Iris.ipynb`](exercicios/Iris.ipynb)

Exercício completo de classificação usando o clássico dataset Iris.

**Conteúdo:**
- Carregamento do dataset Iris
- Divisão dos dados em treino e teste
- Criação e treinamento de modelo de Regressão Logística
- Predições com dados de teste
- Avaliação de acurácia
- Relatório de classificação detalhado

**Tecnologias:**
- `sklearn.datasets.load_iris`
- `sklearn.model_selection.train_test_split`
- `sklearn.linear_model.LogisticRegression`
- `sklearn.metrics.accuracy_score`
- `sklearn.metrics.classification_report`

---

### 3. Transformação e Escalonamento de Dados
**Arquivo:** [`exercicios/transformacao_escalonamento.ipynb`](exercicios/transformacao_escalonamento.ipynb)

Exercício sobre normalização de dados usando StandardScaler.

**Conteúdo:**
- Criação de matriz com valores em escalas diferentes
- Aplicação de StandardScaler para normalização
- Transformação de dados para média 0 e desvio padrão 1

**Tecnologias:**
- `numpy`
- `sklearn.preprocessing.StandardScaler`

---

### 4. Pipeline de Classificação de Texto (Spam)
**Arquivo:** [`exercicios/Pipeline.ipynb`](exercicios/Pipeline.ipynb)

Exercício sobre classificação de texto para detecção de spam usando vetorização TF-IDF e Regressão Logística.

**Conteúdo:**
- Criação de dataset de frases
- Vetorização de texto usando TfidfVectorizer
- Treinamento de modelo de Regressão Logística
- Predição de novos textos
- Visualização de matriz de confusão

**Tecnologias:**
- `sklearn.feature_extraction.text.TfidfVectorizer`
- `sklearn.linear_model.LogisticRegression`
- `sklearn.metrics.confusion_matrix`
- `sklearn.metrics.ConfusionMatrixDisplay`
- `matplotlib.pyplot`

---

## 🛠️ Requisitos

- Python 3.x
- NumPy
- Scikit-learn

## 📦 Instalação

```bash
pip install numpy scikit-learn
```

## 🚀 Como Usar

1. Clone este repositório:
```bash
git clone https://github.com/OYanEnrique/exercicios-machine-learning.git
```

2. Navegue até a pasta do projeto:
```bash
cd exercicios-machine-learning
```

3. Abra os notebooks com Jupyter ou VS Code

## 📝 Autor

Yan Enrique

## 📄 Licença

Este projeto é para fins educacionais.
