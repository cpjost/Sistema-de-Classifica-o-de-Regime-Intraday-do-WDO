# Sistema de Classificação de Regime Intraday do WDO

## Objetivo

Desenvolver um sistema capaz de identificar, em tempo real, o regime de mercado do mini dólar (WDO), classificando o contexto como:

- 🟢 Operável (alta volatilidade / deslocamento)
- 🟡 Cautela (condição intermediária)
- 🔴 Não operar (baixa volatilidade / lateralização)

O foco do projeto é **evitar operações em contextos com baixa expectativa**, aumentando a consistência operacional.

---

##  Problema

A maioria dos traders perde dinheiro não por falta de estratégia, mas por operar em condições de mercado desfavoráveis, como:

- Baixa volatilidade
- Mercado lateral
- Falta de continuidade
- Alta frequência de falsos rompimentos

Este projeto busca resolver esse problema através de análise quantitativa.

---

##  Abordagem

O sistema será baseado em análise de dados intraday (timeframe de 1 minuto), utilizando métricas como:

###  Volatilidade
- Range por candle
- Volatilidade acumulada (30m / 60m)
- ATR intraday

###  Estrutura de mercado
- Range da primeira hora
- Rompimento de máxima/mínima
- Compressão de preço
  
###  Direcionalidade
- Sequência de movimento
- Alternância de direção
- Eficiência de deslocamento

###  Métrica adaptada
- Volatilidade em R (baseada no tamanho do Renko)

---

##  Classificação de Regime

O sistema atribui um score baseado em condições de mercado:

| Score | Classificação |
|------|-------------|
| 0–1  | 🟢 Operar |
| 2    | 🟡 Cautela |
| ≥3   | 🔴 Não operar |

---

##  Estrutura do Projeto

data/
├── raw/
├── processed/

notebooks/
├── 01_exploracao.ipynb
├── 02_metricas.ipynb
├── 03_classificacao.ipynb

src/
├── ingestao.py
├── features.py
├── classificacao.py

outputs/
├── graficos/
├── relatorios/

app/
└── dashboard.py


---

## 🚀 Roadmap

### Fase 1 — Análise exploratória
- [ ] Importação e limpeza dos dados
- [ ] Análise de volatilidade
- [ ] Visualizações intraday

### Fase 2 — Feature engineering
- [ ] Criação de métricas
- [ ] Normalização dos dados
- [ ] Identificação de padrões

### Fase 3 — Modelo de decisão
- [ ] Definição de regras
- [ ] Sistema de score
- [ ] Classificação de regime

### Fase 4 — Automação
- [ ] Leitura automática de dados
- [ ] Processamento diário
- [ ] Geração de sinal

### Fase 5 — Interface
- [ ] Dashboard
- [ ] Relatórios
- [ ] Alertas

---

## Tecnologias

- Python
- Pandas
- Matplotlib
- Jupyter / Google Colab

---

## Objetivo final

Criar um sistema robusto que permita:

- Evitar operações em mercados ruins
- Melhorar a expectativa matemática
- Aumentar consistência no trading
- Possível comercialização futura como ferramenta de apoio ao trader

---

## Observação

Este projeto não busca prever direção de mercado, mas sim classificar o **contexto operacional**.

---

## Autor

Carlos Peter Jost
