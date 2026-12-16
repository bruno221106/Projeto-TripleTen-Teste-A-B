# Projeto-TripleTen-Teste-A-B
# 📊 Análise de Teste A/B – Sistema de Recomendação

## 📌 Sobre o projeto

Este projeto foi desenvolvido durante minha formação em Análise de Dados pela TripleTen Brasil.

O objetivo foi analisar os resultados de um experimento A/B realizado para avaliar o impacto de um novo sistema de recomendação nas taxas de conversão dos usuários.

A análise buscou identificar diferenças de comportamento entre os grupos de controle (A) e experimental (B), verificando se a nova versão apresentava melhorias significativas no funil de conversão.

## 🎯 Objetivos

- Avaliar o desempenho dos grupos A e B.
- Analisar o funil de conversão dos usuários.
- Comparar as taxas de conversão entre as etapas.
- Aplicar testes estatísticos para identificar diferenças significativas.
- Verificar se a nova versão atingiu a meta de melhoria de 10%.
- Apresentar recomendações com base nos resultados.

## 🛠️ Ferramentas utilizadas

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy
- Jupyter Notebook

## 🔎 Etapas do projeto

1. Carregamento e exploração inicial dos dados.
2. Limpeza e preparação das bases.
3. Verificação da integridade dos grupos experimentais.
4. Análise do funil de conversão.
5. Comparação das taxas de conversão entre os grupos.
6. Aplicação de testes de hipóteses estatísticas.
7. Interpretação dos resultados e elaboração de conclusões.

## 📈 Principais resultados

**Login → Visualização da página do produto**

- Grupo A: 64,56%.
- Grupo B: 56,35%.
- Diferença estatisticamente significativa (p ≈ 0,000118).

**Visualização da página → Adição ao carrinho**

- Grupo A: 47,97%.
- Grupo B: 51,39%.
- A diferença não atingiu a melhoria de 10% estabelecida como objetivo.

**Adição ao carrinho → Compra**

- Grupo A: 98,79%.
- Grupo B: 95,14%.
- Diferença estatisticamente significativa (p ≈ 0,0039).

## 💡 Conclusão

Os resultados demonstraram diferenças estatisticamente significativas em algumas etapas do funil de conversão.

Entretanto, o grupo experimental não atingiu o objetivo de melhoria de 10% em todas as etapas, conforme estabelecido inicialmente.

Dessa forma, os resultados não justificaram a implementação da nova versão naquele momento, sendo recomendada uma nova avaliação do experimento após a revisão dos pontos identificados.

## 📂 Arquivo do projeto

O notebook completo está disponível neste repositório:

`Projeto TripleTen Teste.ipynb`

Nele estão documentadas as etapas de preparação dos dados, análise exploratória, avaliação do funil de conversão, testes estatísticos e conclusões.

## 👨‍💻 Autor

**Bruno Mussa**

Formação em Análise de Dados pela TripleTen Brasil.

[GitHub](https://github.com/bruno221106)
