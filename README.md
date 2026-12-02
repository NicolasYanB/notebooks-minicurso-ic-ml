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

## 🗓️ Próximos dias

| Dia | Tema | Notebook |
|-----|------|----------|
| 2 | Classificação e Regressão | [`Dia2_Classificacao_Regressao.ipynb`](Dia2_Classificacao_Regressao.ipynb) |
| 3 | Clustering e Séries Temporais | [`Dia3_Clustering_Series_Temporais.ipynb`](Dia3_Clustering_Series_Temporais.ipynb) |

## 📂 Dados

Os arquivos `.csv` usados nos exercícios estão na raiz do repositório.
