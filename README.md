# Projeto da Sprint 13 — Séries Temporais (Taxi Corrida Maluca)

Projeto do bootcamp de Cientista de Dados da TripleTen.

## O projeto

Prever a quantidade de pedidos de táxi para a próxima hora, para atrair motoristas no horário de pico.

Dados: `taxi.csv` (26.496 registros, de março a agosto de 2018; número de pedidos na coluna `num_orders`). Métrica: REQM no conjunto de teste não superior a 48.

## O que foi feito

1. Reamostragem dos dados para intervalos de uma hora.
2. Análise dos dados: decomposição sazonal, tendências, sazonalidade e estacionariedade.
3. Criação de características e treinamento de diferentes modelos com diferentes hiperparâmetros, com amostra de teste de 10% e validação cronológica.

## Resultado

Projeto aprovado na revisão. REQM de teste de cerca de 43,8 (abaixo do limite de 48), com regressão linear final. Tecnologias: Python, pandas, scikit-learn, Jupyter Notebook.
