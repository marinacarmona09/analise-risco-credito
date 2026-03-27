# Análise de Risco de Crédito com Machine Learning

Projeto de um modelo de **Machine Learning** desenvolvido em Python para classificar clientes em categorias de risco de crédito (**bom, médio ou ruim**).

O modelo utiliza dados de clientes para treinar modelos de classificação e realizar previsões que auxiliam na tomada de decisão.

---

## Objetivo do projeto

Praticar conceitos de análise de dados e machine learning, aplicando técnicas de classificação para prever o score de crédito de clientes com base em seus dados.

Este projeto foi desenvolvido para fins educacionais, como exercício de aprendizado em modelagem preditiva e análise de dados.

---

## Tecnologias utilizadas

* Python
* Pandas
* Scikit-learn

---

## Funcionalidades

O projeto realiza as seguintes etapas:

* Importa uma base de dados em CSV
* Analisa a estrutura dos dados
* Trata variáveis categóricas com LabelEncoder
* Separa dados em treino e teste
* Treina modelos de Machine Learning:

  * Random Forest
  * K-Nearest Neighbors (KNN)
* Avalia o desempenho dos modelos com acurácia
* Compara os resultados entre os modelos
* Analisa as variáveis mais importantes para o score de crédito ⭐
* Realiza previsões para novos clientes

---

## Estrutura do projeto

```
credit-risk-analysis

projeto_credito.ipynb
clientes.csv
novos_clientes.csv
requirements.txt
README.md
```

---

## Como executar o projeto

Clone este repositório:

```
git clone https://github.com/seu-usuario/credit-risk-analysis.git
```

Instale as dependências:

```
pip install -r requirements.txt
```

Execute o projeto:

* Abra o arquivo `.ipynb` no Jupyter Notebook ou VS Code
* Execute as células em ordem

---

## Observações

* O modelo utiliza dados fictícios para treinamento
* Os resultados podem variar conforme a divisão entre treino e teste
* O projeto tem fins educacionais

---

## Autor

Projeto desenvolvido por Marina Carmona
