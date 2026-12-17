# Projeto-TripleTen-Teste-A-B
# 🧪 Análise de Teste A/B – Sistema de Recomendação

## 📌 Sobre o projeto

Este projeto foi desenvolvido durante minha formação em Análise de Dados na TripleTen Brasil.

O objetivo foi analisar os resultados de um teste A/B realizado em uma loja online, com o propósito de avaliar o impacto de um novo sistema de recomendação sobre o comportamento dos usuários e as taxas de conversão.

A análise buscou identificar se a nova versão apresentou melhorias em relação à versão atual e se os resultados justificavam sua implementação.

## 🎯 Objetivos

- Analisar o comportamento dos usuários nos grupos A e B.
- Avaliar as taxas de conversão em cada etapa do funil.
- Comparar os resultados entre os grupos.
- Aplicar testes estatísticos para identificar diferenças significativas.
- Verificar se o novo sistema atingiu a melhoria esperada de 10%.
- Apresentar uma conclusão baseada nos resultados.

## 🛠️ Ferramentas utilizadas

- Python
- Pandas
- NumPy
- Matplotlib
- SciPy
- Jupyter Notebook
- Estatística
- Testes de hipóteses

## 🔎 Etapas do projeto

### 1. Análise e preparação dos dados

Foi realizada uma análise inicial das bases de dados para compreender sua estrutura, verificar inconsistências e preparar as informações para as próximas etapas.

### 2. Análise dos participantes

Foram analisados os participantes dos grupos A e B, verificando a distribuição dos usuários e possíveis problemas na divisão dos grupos.

### 3. Análise do funil de conversão

Foi avaliado o comportamento dos usuários ao longo das seguintes etapas:

- Login.
- Visualização da página do produto.
- Adição do produto ao carrinho.
- Compra.

### 4. Comparação entre os grupos

As taxas de conversão dos grupos A e B foram comparadas para identificar possíveis diferenças no comportamento dos usuários.

### 5. Testes estatísticos

Foram aplicados testes de hipóteses para verificar se as diferenças observadas nas taxas de conversão apresentavam significância estatística.

## 📊 Principais resultados

A análise apresentou os seguintes resultados:

| Etapa do funil | Grupo A | Grupo B |
|---|---:|---:|
| Login | 1.817 | 724 |
| Visualização do produto | 1.173 | 408 |
| Adição ao carrinho | 495 | 185 |
| Compra | 489 | 176 |

### Comparação das taxas de conversão

| Etapa | Grupo A | Grupo B |
|---|---:|---:|
| Login → Produto | 64,56% | 56,35% |
| Produto → Carrinho | 47,97% | 51,39% |
| Carrinho → Compra | 98,79% | 95,14% |

### Interpretação dos resultados

- **Login → Produto:** o Grupo A apresentou uma taxa de conversão superior à do Grupo B, com diferença estatisticamente significativa.
- **Produto → Carrinho:** o Grupo B apresentou uma taxa ligeiramente superior, mas sem evidência de uma melhoria de pelo menos 10%.
- **Carrinho → Compra:** o Grupo A apresentou uma taxa superior à do Grupo B, com diferença estatisticamente significativa.

## 💡 Conclusão

Os resultados não demonstraram que o novo sistema de recomendação tenha alcançado a melhoria esperada de 10% em todas as etapas do funil.

Além disso, foram identificadas diferenças estatisticamente significativas em algumas etapas, mas elas não indicaram uma vantagem consistente do Grupo B.

Dessa forma, a recomendação foi não implementar o novo sistema com base nos resultados desse teste, sendo interessante realizar novas avaliações e investigar possíveis melhorias antes de uma decisão definitiva.

## ▶️ Como explorar o projeto

O projeto está documentado em um notebook Jupyter, com as etapas de preparação dos dados, análise exploratória, avaliação do funil de conversão e testes estatísticos.

As consultas e análises estão organizadas no notebook, permitindo acompanhar o desenvolvimento do estudo e compreender os resultados obtidos.

## 👨‍💻 Autor

Projeto desenvolvido por Bruno Mussa durante a formação em Análise de Dados da TripleTen Brasil.

**Ferramentas e conhecimentos:** Python | SQL | Excel | Tableau | Power BI
