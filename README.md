<div align="center">

# 📈 Análise de Vendas · E-commerce

**Pipeline de Data Science: preparação dos dados, análise exploratória, teste ANOVA e previsão de faturamento.**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![SciPy](https://img.shields.io/badge/SciPy-8CAAE6?style=for-the-badge&logo=scipy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge)

![R²](https://img.shields.io/badge/R²-0.94-22c55e?style=flat-square)
![ANOVA](https://img.shields.io/badge/ANOVA-p_<_0.0001-3b82f6?style=flat-square)
![Seaborn](https://img.shields.io/badge/gráficos-Seaborn-4c72b0?style=flat-square)

</div>

---

**Autor:** Gabriel Vendiciano Barbosa · Projeto final do curso de Data Science

## 🎯 Objetivo

Analisar as vendas de um e-commerce para encontrar padrões e treinar um modelo que preveja o faturamento.

> Os dados são **sintéticos**, gerados pelo próprio script (2 anos de vendas, 4 categorias, com sazonalidade de Black Friday e Natal).

## 🔬 Etapas

1. **Preparação dos dados:** geração, limpeza, remoção de duplicados e ordenação por data.
2. **Análise exploratória:** estatísticas descritivas e gráficos salvos em `graficos/`.
3. **Teste de hipótese (ANOVA):** a categoria influencia o valor da venda?
4. **Modelo:** Regressão Linear para prever o `Valor_Total`.

## 📊 Resultados

- 📅 **Sazonalidade clara:** picos em novembro e dezembro (Black Friday e Natal).
- 💻 **Eletrônicos** domina o faturamento por causa do alto valor por item.
- 🧪 **ANOVA com p-valor < 0.0001:** a categoria tem impacto estatisticamente significativo no valor da venda.

| Métrica | Valor |
|---|---|
| **R²** | 0.9416 |
| **MAE** | 1081.79 |
| **MSE** | 2 505 676.43 |

O modelo explica cerca de **94%** da variação no valor das vendas.

## 🚀 Como rodar

```bash
git clone https://github.com/Barbosinha04/analise-vendas-ecommerce.git
cd analise-vendas-ecommerce
pip install pandas numpy matplotlib seaborn scipy scikit-learn
python projeto.py
```

## 🔭 Próximos passos

- Incluir dados externos (marketing, feriados regionais)
- Testar modelos mais robustos (Gradient Boosting, redes neurais)
- Prever também a quantidade de unidades vendidas
