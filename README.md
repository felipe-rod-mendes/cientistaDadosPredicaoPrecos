# 🏠 Previsão de Preços de Aluguel Residencial

[![Python](https://img.shields.io/badge/Python-3.8+-3776AB?style=flat&logo=python&logoColor=white)](https://www.python.org/) 
[![Pandas](https://img.shields.io/badge/Pandas-2.0+-150458?style=flat&logo=pandas&logoColor=white)](https://pandas.pydata.org/) 
[![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-1.2+-F7931E?style=flat&logo=scikit-learn&logoColor=white)](https://scikit-learn.org/)
[![Seaborn](https://img.shields.io/badge/Visualização-Seaborn%20%2F%20Matplotlib-blue?style=flat)](#)

Este projeto prático desenvolve e avalia modelos estatísticos de regressão para prever o preço de aluguel de imóveis residenciais a partir de características físicas e financeiras. A abordagem segue as melhores práticas de ciência de dados estruturadas com base na metodologia **CRISP-DM**.

---

## 📌 Objetivos do Projeto

* **Exploração & Qualidade de Dados (EDA):** Identificar e tratar dados nulos e anomalias (*outliers*) sob uma ótica de negócios real imobiliária.
* **Análise de Correlações:** Compreender os fatores de maior impacto no preço de locação.
* **Regressão Linear Simples:** Desenvolver um modelo *baseline* utilizando a variável explicativa mais forte.
* **Regressão Linear Múltipla:** Integrar múltiplas características físicas e operacionais para expandir o poder preditivo.
* **Avaliação de Performance:** Identificar comportamentos de *underfitting* ou *overfitting* através do Coeficiente de Determinação ($R^2$) de treino e teste.

---

## 📊 Estrutura dos Dados

O dataset é composto pelas seguintes variáveis:
* 💵 **`Valor_Aluguel`** (Variável Alvo): Custo total mensal da locação.
* 🏢 **`Valor_Condominio`**: Taxa ordinária mensal de condomínio.
* 📐 **`Metragem`**: Área útil do imóvel em metros quadrados ($m^2$).
* 🛏️ **`N_Quartos`**: Quantidade total de quartos no imóvel.
* 🚿 **`N_banheiros`**: Quantidade total de banheiros.
* 🔑 **`N_Suites`**: Quantidade de quartos que são suítes.
* 🚗 **`N_Vagas`**: Quantidade de vagas de garagem disponíveis.

---

## 🛠️ Pipeline de Ciência de Dados

### 1. Pré-processamento e Limpeza
* **Dados Faltantes:** Verificação de integridade estrutural (nenhum dado nulo detectado).
* **Tratamento de Outliers:** Aplicação técnica do método do Limite Interquartílico (IQR) aplicada de forma segmentada apenas às variáveis estritamente financeiras (`Valor_Aluguel` e `Valor_Condominio`), preservando dados de metragens e quantidades para evitar perda de informações comerciais raras.

### 2. Análise Exploratória (EDA)
* Geração de distribuições univariadas por meio de Boxplots.
* Construção de gráficos bivariados com linhas de tendência (`sns.regplot`).
* Mapa de calor de correlação de Pearson para seleção inicial de atributos.

### 3. Modelagem Preditiva
* Divisão dos dados em treino (80%) e teste (20%) com controle de semente de aleatoriedade para garantia de reprodutibilidade.
* Treinamento e avaliação de **Regressão Simples** vs **Regressão Múltipla**.

---

## 🏆 Resultados Obtidos

| Modelo | Variáveis Utilizadas | $R^2$ Treino | $R^2$ Teste | Status de Generalização |
| :--- | :---: | :---: | :---: | :---: |
| **Regressão Linear Simples** | `Metragem` | 27.21% | 35.11% | Estável (Baixo poder preditivo) |
| **Regressão Linear Múltipla** | Todas as variáveis | **41.62%** | **45.90%** | **Excelente consistência e generalização** |

> **Principais Conclusões:** O modelo de regressão linear múltipla obteve um incremento expressivo de performance ($\\approx 11$ pontos percentuais adicionais de explicabilidade nos dados de teste), provando que o mercado de locação imobiliária é multidimensional e não pode ser bem representado por um modelo unidimensional baseado unicamente no tamanho físico ($m^2$) do apartamento.
