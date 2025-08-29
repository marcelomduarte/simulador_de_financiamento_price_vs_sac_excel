# 💰 Simulação Financeira de Empréstimo

[![Excel](https://img.shields.io/badge/Microsoft_Excel-217346?style=for-the-badge&logo=microsoft-excel&logoColor=white)](https://www.microsoft.com/excel)

## 🎯 Visão Geral

Este projeto apresenta uma **simulação financeira interativa** desenvolvida para apoiar a tomada de decisão de financiamento da startup BemNutri em sua expansão para novas regiões.

### 🏢 Contexto do Negócio

- **Empresa**: BemNutri (startup de comidas naturais)
- **Objetivo**: Expansão regional com investimento de R$ 1,5 MM
- **Financiamento**: R$ 500.000 via capital de terceiros
- **Critério de decisão**: Menor custo total de juros

## 📊 Cenários Analisados

Foram simulados dois cenários com diferentes taxas de juros e períodos de pagamento:

### Parâmetros dos Cenários

| Cenário | Valor Financiado | Prazo (meses) | Taxa (a.m) |
|---|---:|---:|---:|
| Cenário 1 | R$ 500.000,00 | 12 | 1.00% |
| Cenário 2 | R$ 500.000,00 | 18 | 0.80% |

## 🔍 Análise Comparativa e Recomendação

A decisão sobre a melhor opção de empréstimo foi baseada exclusivamente no **custo total de juros pago**. Após a simulação e análise de todos os cenários e métodos, os resultados foram os seguintes:

### Resumo Comparativo

| Cenário | Método | Total de Juros | Economia |
|---------|--------|----------------|----------|
| **Cenário 1** | SAC | **R$ 32.500** | **Melhor opção** |
| Cenário 1 | PRICE | R$ 33.093 | R$ 593 a mais |
| Cenário 2 | SAC | R$ 38.000 | R$ 5.500 a mais |
| Cenário 2 | PRICE | R$ 38.858 | R$ 6.358 a mais |

## 🏆 Recomendação

Com base nesses dados, a opção que apresenta o **menor custo total de juros** é o **Cenário 1 - SAC**, com um total de juros de **R$ 32.500,00**. Esta é a **opção mais recomendada** para a empresa, alinhando-se ao critério de otimização de custos de juros.

## 📁 Estrutura do Projeto

```text
simulador_de_financiamento_price_vs_sac_excel/
│
├── reports/                          # Relatórios
│   ├── simulador_de_financiamento_v1.xlsx
│   ├── 01_cenario_1.pdf 
│   ├── 02_cenario_2.pdf    
│   └── 03_analise_comparativa.pdf                     
│
├── docs/                            # Documentação, Guias
│   └── 00_conceitos_financeiros.pdf
│
└── README.md
```
