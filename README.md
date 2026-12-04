# 🧠 Minicurso de Machine Learning — Notebooks

Notebooks práticos do minicurso de Machine Learning, organizados por dia. Cada notebook mistura teoria curta (🎓) com exercícios guiados (💻) usando dados de cenários fictícios.

## 📅 Dia 1 — Fundamentos, Python, Pandas e Análise Exploratória (EDA)

[![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1bOL_R5AIAgDgtXdSJM2qBW1QxVT90RS-?usp=sharing)

**Notebook:** [`Dia1_Fundamentos_Pandas_EDA.ipynb`](Dia1_Fundamentos_Pandas_EDA.ipynb)

Conteúdo:

- **Python e NumPy essenciais:** arrays, indexação, máscaras booleanas, broadcasting e álgebra linear
- **Exercício de vetorização:** distâncias entre pontos e vizinho mais próximo
- **Pandas em 20 minutos**
- **Projeto — imobiliária "Lar Doce Dado":** limpeza de dados, valores ausentes, outliers, engenharia de features, gráficos com Matplotlib e correlação de Spearman

### ▶️ Como usar no Colab

1. Clique no botão **Abrir no Colab** acima.
2. O notebook usa o arquivo `imoveis_raw.csv`. Para baixá-lo direto no Colab, rode esta célula antes dos exercícios:

   ```python
   !wget -q https://raw.githubusercontent.com/NicolasYanB/notebooks-minicurso-ic-ml/main/imoveis_raw.csv
   ```

3. Para guardar suas respostas, use **Arquivo → Salvar uma cópia no Drive**.

## 📅 Dia 2 — Classificação e Regressão

[![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/16KBopuMkDOJI-ytESKG9khvVqV_KyszE?usp=sharing)

**Notebook:** [`Dia2_Classificacao_Regressao.ipynb`](Dia2_Classificacao_Regressao.ipynb)

Conteúdo:

- **Aprendizado supervisionado:** treino, validação e teste, validação cruzada, viés e variância, overfitting e métricas
- **Regressão — quanto vale este imóvel?:** regressão linear "na unha", baseline, pipelines e comparação de modelos (Ridge, kNN, SVR, árvore, Random Forest, Gradient Boosting)
- **Ajuste de hiperparâmetros** com `RandomizedSearchCV`
- **Classificação — quem vai cancelar? (operadora "ConectaMais"):** regressão logística, vazamento de dados, matriz de confusão, curva ROC e comparação de classificadores
- **Desafio final:** da probabilidade de churn à decisão de negócio

### ▶️ Como usar no Colab

1. Clique no botão **Abrir no Colab** acima.
2. O notebook usa os arquivos `imoveis.csv` e `clientes.csv`. Para baixá-los direto no Colab, rode esta célula antes dos exercícios:

   ```python
   !wget -q https://raw.githubusercontent.com/NicolasYanB/notebooks-minicurso-ic-ml/main/imoveis.csv
   !wget -q https://raw.githubusercontent.com/NicolasYanB/notebooks-minicurso-ic-ml/main/clientes.csv
   ```

3. Para guardar suas respostas, use **Arquivo → Salvar uma cópia no Drive**.

## 🗓️ Próximo dia

## 📅 Dia 3 — Clustering e Séries Temporais

[![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1bxCpd7DgPPQ062eHiieB2Ge9KmhQMdot?usp=sharing)

**Notebook:** [`Dia3_Clustering_Series_Temporais.ipynb`](Dia3_Clustering_Series_Temporais.ipynb)

Conteúdo:

- **Aprendizado não supervisionado:** agrupamento de clientes quando não há rótulos
- **Séries temporais:** análise e previsão de vendas ao longo do tempo, considerando o efeito de promoções

### ▶️ Como usar no Colab

1. Clique no botão **Abrir no Colab** acima.
2. O notebook usa arquivos `.csv` do repositório. Para baixá-los direto no Colab, rode esta célula antes dos exercícios:

```python
   !wget -q https://raw.githubusercontent.com/NicolasYanB/notebooks-minicurso-ic-ml/main/transacoes.csv
   !wget -q https://raw.githubusercontent.com/NicolasYanB/notebooks-minicurso-ic-ml/main/vendas_raw.csv
   !wget -q https://raw.githubusercontent.com/NicolasYanB/notebooks-minicurso-ic-ml/main/cofre_jan26.csv
```

3. Para guardar suas respostas, use **Arquivo → Salvar uma cópia no Drive**.

## 📂 Dados

Os arquivos `.csv` usados nos exercícios estão na raiz do repositório.
