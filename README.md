# Time Series Forecasting with LSTM — AAPL Stock Prices

Este repositório contém um notebook em Python para previsão de preços de ações usando **Redes Neurais Recorrentes (RNN, LSTM)**.  
O estudo foi realizado com o dataset [Price and Volume Data for All US Stocks & ETFs (Kaggle)](https://www.kaggle.com/datasets/borismarjanovic/price-volume-data-for-all-us-stocks-etfs).

---

## Dataset
O dataset contém séries históricas diárias para diversas ações e ETFs, incluindo:
- **Date** — data da negociação
- **Open, High, Low, Close** — preços de abertura, máxima, mínima e fechamento
- **Volume** — volume de negociações
- **OpenInt** — interesse em aberto (quando aplicável)

No projeto, utilizamos como exemplo a ação **AAPL (Apple Inc.)**.

---

## Objetivo
- Prever o preço de fechamento do próximo dia usando uma janela de 60 dias passados.  
- Avaliar o modelo por meio da métrica **RMSE**.

---

## Métrica
- **RMSE (Root Mean Squared Error):** escolhida por penalizar mais fortemente grandes desvios, o que é crítico em séries financeiras.  
- Também reportamos **MAE** como métrica complementar.

---

## Modelo
- **Arquitetura:** LSTM univariada
  - Entrada: últimos 60 dias de `Close`
  - Camada LSTM (64 unidades)
  - Dropout (0.2)
  - Dense(1) para saída
- **Otimizador:** Adam  
- **Perda:** MSE  
- **EarlyStopping:** paciência de 5 epochs  

---

## Resultados
- **RMSE (teste):** ~24,63  
- **MAE (teste):** ~19,47  

### Gráficos
- **Treinamento (Loss):**  
  Mostrou baixa perda no treino e instabilidade na validação, indicando dificuldade de generalização.

- **Valores reais vs. previstos (AAPL):**  
  O modelo subestima os preços reais, acompanhando a direção, mas sem capturar totalmente a tendência de alta.

---

## Discussão
A disparidade entre real e previsto ocorre porque:
1. O modelo foi treinado **univariado**, perdendo informações de OHLCV.  
2. Séries financeiras são **altamente voláteis e influenciadas por fatores externos**.  
3. A LSTM tende a suavizar previsões, ficando atrás em períodos de forte crescimento.  

**Próximos passos:**
- Testar modelos multivariados (OHLCV + indicadores).  
- Usar arquiteturas GRU ou Bidirectional LSTM.  
- Modelar retornos em vez de preços.  
- Implementar validação walk-forward.

---

## Como usar
1. Clone este repositório:  
   ```bash
   git clone https://github.com/seu-usuario/RNN-stock-market.git
