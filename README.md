# Previsão de Preços de Ações com LSTM (DIS)

Este projeto desenvolve e avalia modelos de Redes Neurais Long Short-Term Memory (LSTM) para prever o preço de fechamento das ações da Disney (`DIS`). A pipeline inclui a aquisição de dados históricos, pré-processamento, construção e treinamento de modelos LSTM, engenharia de features para aprimoramento e avaliação de desempenho.

## Sumário do Projeto

O objetivo principal é criar um modelo preditivo robusto para séries temporais financeiras, demonstrando a aplicação de LSTMs e a importância da engenharia de features para melhorar a precisão das previsões.

### 1. Aquisição de Dados

*   Os dados históricos de preços das ações da Disney (`DIS`) foram coletados usando a biblioteca `yfinance`.
*   Período de dados: `2018-01-01` a `2024-07-20`.

### 2. Pré-processamento Inicial (Modelo Original)

*   Verificação e tratamento de valores ausentes.
*   Escalonamento dos dados da coluna `Close` para o intervalo `[0, 1]` utilizando `MinMaxScaler`.
*   Criação de sequências de tempo (look-back de 60 dias) para formatar os dados para a entrada do LSTM.
*   Remodelagem dos dados de entrada para o formato `(amostras, timesteps, features)`.

### 3. Modelo LSTM Original

*   **Arquitetura:** Uma rede neural sequencial Keras com três camadas LSTM (50 unidades cada), intercaladas com camadas de Dropout (0.2) para evitar overfitting, e uma camada Dense de saída.
*   **Compilação:** Otimizador 'adam' e função de perda 'mean_squared_error'.
*   **Treinamento:** 100 épocas.

### 4. Avaliação do Modelo Original

*   **Métricas:**
    *   **Mean Absolute Error (MAE):** 2.54
    *   **Root Mean Squared Error (RMSE):** 3.02
    *   **Mean Absolute Percentage Error (MAPE):** 2.82%
*   **Visualização:** Gráfico de previsões vs. valores reais.

### 5. Engenharia de Features

Para aprimorar o modelo, foram adicionadas as seguintes features técnicas:

*   **Média Móvel Simples (SMA):** SMA de 10 e 20 dias (`SMA_10`, `SMA_20`).
*   **Média Móvel Exponencial (EMA):** EMA de 10 e 20 dias (`EMA_10`, `EMA_20`).

### 6. Pré-processamento com Features Aprimoradas

*   As features selecionadas foram: `['Close', 'SMA_10', 'SMA_20', 'EMA_10', 'EMA_20']`.
*   Escalonamento dos dados de features e do alvo (`Close`) separadamente com `MinMaxScaler`.
*   Adaptação da função de criação de sequências para lidar com múltiplas features de entrada.

### 7. Modelo LSTM Aprimorado

*   **Arquitetura:** A mesma arquitetura LSTM, mas com `input_shape` ajustado para acomodar as 5 features de entrada.
*   **Treinamento:** 100 épocas.

### 8. Avaliação do Modelo Aprimorado

*   **Métricas:**
    *   **Mean Absolute Error (MAE):** 1.65
    *   **Root Mean Squared Error (RMSE):** 2.20
    *   **Mean Absolute Percentage Error (MAPE):** 1.79%
*   **Visualização:** Gráfico de previsões vs. valores reais.

### 9. Comparativo de Métricas (Original vs. Aprimorado)

| Métrica | Modelo Original | Modelo Aprimorado |
| :------ | :-------------- | :---------------- | 
| **MAE** | 2.54            | **1.65**          |
| **RMSE** | 3.02            | **2.20**          |
| **MAPE** | 2.82%           | **1.79%**         |

**Conclusão:** A inclusão das médias móveis como features adicionais resultou em uma melhoria significativa no desempenho do modelo, com redução notável em todas as métricas de erro. Isso demonstra a eficácia da engenharia de features para capturar melhor os padrões dos dados de séries temporais financeiras.

## Próximos Passos (A Fazer)

*   **Deploy do Modelo em API:** Integrar o modelo treinado em uma API para previsões em tempo real.
*   **Otimização de Hyperparâmetros:** Utilizar técnicas como `RandomizedSearchCV` ou `GridSearchCV` para otimizar os hyperparâmetros da LSTM.
*   **Exploração de Outras Features:** Investigar outras features técnicas (e.g., RSI, MACD, Bandas de Bollinger, Volatilidade) e features baseadas em tempo (dia da semana, mês, etc.).

## Como Executar (Opcional - se houver código executável)

1.  Clone o repositório:
    ```bash
    git clone <URL_DO_REPOSITORIO>
    cd <nome_do_repositorio>
    ```
2.  Instale as dependências (certifique-se de usar as versões especificadas no notebook):
    ```bash
    pip install -r requirements.txt
    ```
    (Crie um `requirements.txt` com `pip freeze > requirements.txt` se aplicável)
3.  Execute o notebook Jupyter ou os scripts Python na ordem em que aparecem no notebook para replicar a análise.
