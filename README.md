# Demanda por Corridas — Brasil (Proxy Wikipedia: Uber vs 99)

## Visão Geral
Este projeto analisa a demanda por serviços de transporte por aplicativo (Uber e 99 no Brasil) utilizando dados de visualizações de páginas da Wikipedia em português como um proxy. O objetivo é prever a demanda futura para os próximos 12 meses, empregando modelos de séries temporais como Holt-Winters e Prophet.

## Fonte de Dados
Os dados são obtidos da Wikimedia REST API, que fornece o número de visualizações mensais para artigos específicos da Wikipedia. Neste caso, são utilizados os artigos 'Uber' e '99 (aplicativo)' na Wikipedia em português.

## Metodologia

### 1. Coleta e Preparação de Dados
- As visualizações de páginas para os artigos 'Uber' e '99 (aplicativo)' são coletadas mensalmente desde janeiro de 2018 até a data atual.
- Os dados são combinados em um único DataFrame, com colunas para 'Uber' e '99'.
- O período de análise é fixado de Outubro de 2018 a Outubro de 2025.

### 2. Análise Exploratória de Dados (EDA)
- **Visualização da Série Temporal**: Gráficos de linha são utilizados para observar o comportamento da demanda ao longo do tempo.
- **Decomposição STL**: A série temporal é decomposta em tendência, sazonalidade e resíduo para entender seus componentes.
- **Funções de Autocorrelação (ACF e PACF)**: Utilizadas para identificar a dependência dos pontos da série com seus próprios valores passados, auxiliando na escolha e configuração dos modelos.
- **Teste de Dickey-Fuller Aumentado (ADF)**: Realizado para verificar a estacionaridade da série. O resultado indica que a série tem indícios de não ser estacionária.

### 3. Modelagem Preditiva

#### A. Modelo Holt-Winters (Exponential Smoothing)
- O modelo Holt-Winters (com tendência aditiva e sazonalidade multiplicativa) é aplicado à série '99'.
- A avaliação é feita através das métricas:
    - **MAE (Mean Absolute Error)**: Erro absoluto médio.
    - **RMSE (Root Mean Squared Error)**: Raiz do erro quadrático médio.
    - **MAPE (Mean Absolute Percentage Error)**: Erro percentual absoluto médio.
- É realizada uma validação cruzada simples, dividindo os dados em conjuntos de treino e teste para avaliar a performance do modelo em dados não vistos.

#### B. Modelo Prophet (Facebook Prophet)
- O Prophet, uma ferramenta de previsão de séries temporais do Facebook, é utilizado para modelar a série '99'.
- O modelo é configurado com sazonalidade anual.
- **Previsão**: Gerada para os próximos 12 meses.
- **Visualização**: Gráficos da previsão, dos componentes (tendência e sazonalidade) e do ruído (resíduos) são plotados para uma compreensão completa do ajuste do modelo.
- **Métricas de Erro**: MAE, RMSE e MAPE são calculados para o período histórico para avaliar a acurácia do modelo Prophet.

## Resultados Preliminares
Ambos os modelos (Holt-Winters e Prophet) são aplicados e avaliados. O Prophet demonstra um melhor ajuste aos dados históricos com um MAPE de 12.12% comparado ao Holt-Winters com 15.16%.

### Previsão para os próximos 12 meses (Exemplo com Prophet para '99'):
| Data       | Previsão (yhat) |
|------------|-----------------|
| 2025-11-01 | 3828.25         |
| 2025-12-01 | 3578.96         |
| 2026-01-01 | 4158.52         |
| 2026-02-01 | 3501.60         |
| 2026-03-01 | 4049.24         |
| 2026-04-01 | 3772.92         |
| 2026-05-01 | 4846.40         |
| 2026-06-01 | 3507.42         |
| 2026-07-01 | 3993.97         |
| 2026-08-01 | 4364.27         |
| 2026-09-01 | 4692.44         |
| 2026-10-01 | 5006.13         |

## Conclusão
O uso de visualizações de página da Wikipedia como proxy para a demanda de serviços de transporte por aplicativo oferece insights interessantes, embora seja importante notar as limitações de tal proxy. O modelo Prophet apresentou um desempenho ligeiramente superior na previsão da série '99', e a previsão de 12 meses é gerada e visualizada.

## Como Executar o Notebook
1. Certifique-se de ter as dependências instaladas (`pandas`, `requests`, `pandas_datareader`, `statsmodels`, `prophet`, `matplotlib`, `numpy`, `sklearn`). O notebook inclui células para instalar o Prophet, se necessário.
2. Execute as células sequencialmente para replicar a análise e as previsões.
