# Bitcoin bajo incertidumbre: predicción del precio y de la volatilidad

Proyecto de **Análisis y Predicción de Series de Tiempo** aplicado a la serie diaria **BTC/USD**. El objetivo es estudiar hasta qué punto distintos modelos de series temporales permiten anticipar el precio de Bitcoin y, especialmente, modelar su volatilidad para construir una señal interpretable de riesgo.

> **Trabajo académico:** los resultados se presentan con fines educativos y no constituyen una recomendación de inversión.

## Objetivos

El proyecto aborda dos problemas complementarios:

- **Predicción del precio:** evaluar modelos ARIMA y variantes con componentes estacionales, comparándolos con un benchmark de camino aleatorio.
- **Predicción del riesgo:** modelar la volatilidad condicional de los retornos mediante modelos GARCH y sus extensiones, y convertir el pronóstico obtenido en una alerta temprana de riesgo a siete días.

## Datos

La serie corresponde al precio diario de **Bitcoin en dólares estadounidenses (BTC-USD)**, descargado desde **Yahoo Finance** mediante `yfinance`.

| Característica | Descripción |
|---|---|
| Activo | Bitcoin / USD (`BTC-USD`) |
| Fuente | Yahoo Finance |
| Frecuencia | Diaria, incluidos fines de semana |
| Período | 01/01/2017 - 17/07/2026 |
| Observaciones | 3.485 precios y 3.484 retornos válidos |
| Variables principales | `precio_btc`, `log_precio`, `retorno_log_pct`, `retorno_garch` |

A partir del precio de cierre \(P_t\), se trabaja con el logaritmo del precio y con retornos logarítmicos porcentuales:

```text
Y_t = log(P_t)
r_t = 100 · [Y_t - Y_(t-1)]
```

## Metodología

El análisis sigue una lógica de modelado, diagnóstico y validación fuera de muestra.

### 1. Preparación y estacionariedad

Se analiza el precio, el logaritmo del precio y los retornos. La estacionariedad se evalúa mediante:

- ADF (Augmented Dickey-Fuller)
- KPSS
- ACF y PACF

El precio y el log-precio resultan no estacionarios, mientras que la primera diferencia del log-precio y los retornos presentan un comportamiento adecuado para el modelado.

### 2. Modelado del precio

Se ajustan modelos **ARIMA(p,1,q)** con órdenes `p` y `q` entre 0 y 3. La selección se apoya en:

- AIC
- BIC
- HQIC
- diagnóstico de residuos con Ljung-Box

El modelo seleccionado por AIC fue **ARIMA(2,1,0)**.

Para evitar evaluar únicamente el ajuste dentro de muestra, se realiza un **backtest rolling de 45 días**, reestimando el modelo en cada origen de pronóstico y comparándolo con un **camino aleatorio**.

### 3. Evaluación de estacionalidad semanal

Se estudia la posible existencia de patrones de siete días mediante:

- rezagos semanales en ACF y PACF;
- SAR, SMA y SARMA;
- SARIMA con período `s = 7`;
- regresión armónica con términos de Fourier.

Las alternativas estacionales mejoraron el error en una ventana puntual, pero la evidencia no fue suficientemente estable como para afirmar una estacionalidad semanal generalizable en Bitcoin.

### 4. Modelado de volatilidad

Los retornos presentan agrupación de volatilidad y dependencia en sus cuadrados. El efecto ARCH se analiza mediante **ARCH-LM** y Ljung-Box sobre retornos al cuadrado.

Se comparan las siguientes especificaciones con distribución **t de Student**:

- GARCH(1,1) con media constante
- AR(2)-GARCH(1,1)
- AR(2)-EGARCH(1,1,1)
- AR(2)-TGARCH/GJR(1,1,1)

La selección no se realiza únicamente por AIC/BIC: también se exige que los residuos estandarizados y sus cuadrados no conserven autocorrelación significativa.

El modelo operativo seleccionado fue **GARCH(1,1) con media constante**.

### 5. Validación y alerta temprana

La capacidad predictiva de la volatilidad se evalúa mediante un **backtest rolling de 45 días**. Luego, el modelo GARCH se utiliza para proyectar la volatilidad de los siguientes siete días.

Los niveles de riesgo se definen mediante percentiles históricos de volatilidad móvil:

- **Bajo**
- **Medio**
- **Alto**

Además, se calcula la probabilidad aproximada de observar al menos un movimiento extremo durante el horizonte pronosticado.

## Principales resultados

### Predicción del precio

| Modelo | RMSE (USD) | MAE (USD) | MAPE |
|---|---:|---:|---:|
| Camino aleatorio | 1.215,84 | 965,50 | 1,5399 % |
| ARIMA rolling | 1.232,55 | 977,45 | 1,5597 % |

Aunque **ARIMA(2,1,0)** mostró un ajuste adecuado y residuos sin autocorrelación lineal relevante, no logró superar al camino aleatorio en el backtest de corto plazo.

### Predicción de volatilidad

Para el modelo GARCH seleccionado, el backtest de volatilidad obtuvo:

- **RMSE:** 0,7267
- **MAE:** 0,6706
- **Correlación:** 0,8085

Esto indica que el modelo logra ordenar razonablemente períodos de mayor y menor volatilidad, aunque suaviza parte de los movimientos extremos observados.

### Alerta de riesgo a siete días

Con información disponible hasta el **17/07/2026**, la alerta generada para el período **18/07/2026 - 24/07/2026** indicó:

- **Modelo:** GARCH(1,1) con media constante
- **Volatilidad media esperada:** 2,40 % diaria
- **Nivel general:** Medio
- **Probabilidad aproximada de al menos un movimiento extremo:** 8,59 %
- **Día de mayor volatilidad pronosticada:** 24/07/2026

La alerta se interpreta como un resumen del riesgo esperado y **no como una señal automática de compra o venta**.

## Estructura del repositorio

```text
├── TRABAJO_FINAL_BITCOINS_ANÁLISIS.ipynb   # Notebook principal con el análisis completo
├── INFORME_ANÁLISIS.pdf                    # Informe académico final
├── PRESENTACIÓN.html                       # Presentación utilizada para la defensa
└── README.md                               # Descripción general del proyecto
```

## Tecnologías utilizadas

- Python
- Jupyter Notebook / Google Colab
- NumPy
- pandas
- yfinance
- Matplotlib
- Seaborn
- SciPy
- scikit-learn
- statsmodels
- arch

## Cómo ejecutar el proyecto

Clonar el repositorio:

```bash
git clone <URL-DEL-REPOSITORIO>
cd <NOMBRE-DEL-REPOSITORIO>
```

Instalar las dependencias principales:

```bash
pip install numpy pandas yfinance matplotlib seaborn scipy scikit-learn statsmodels arch notebook
```

Luego abrir el notebook:

```bash
jupyter notebook TRABAJO_FINAL_BITCOINS_ANÁLISIS.ipynb
```

También puede ejecutarse en Google Colab. El notebook descarga la serie BTC-USD directamente desde Yahoo Finance, por lo que requiere conexión a Internet.

## Conclusiones

El análisis muestra que **pronosticar el nivel exacto del precio de Bitcoin es más difícil que anticipar su grado de inestabilidad**. ARIMA permite representar la dinámica de corto plazo, pero en la validación realizada no mejoró al benchmark de camino aleatorio. En cambio, GARCH capturó de forma útil la persistencia y agrupación de la volatilidad, permitiendo transformar el pronóstico estadístico en una alerta de riesgo interpretable.

El proyecto también muestra la importancia de no elegir modelos únicamente por su ajuste dentro de muestra: la comparación con benchmarks, los diagnósticos residuales y el backtesting son fundamentales para evaluar su verdadera utilidad predictiva.

## Limitaciones y trabajo futuro

El análisis es univariado y no incorpora variables como volumen, liquidez, información macroeconómica, noticias, futuros u opciones. Además, los backtests utilizados son relativamente breves y la alerta de riesgo todavía no presenta sensibilidad suficiente para ser utilizada como regla automática.

Como extensión futura se propone incorporar variables exógenas, ventanas de validación más amplias, volatilidad realizada hacia adelante, modelos de cambio de régimen y comparaciones con técnicas de machine learning.

## Referencias principales

- Box, G. E. P., Jenkins, G. M., Reinsel, G. C., & Ljung, G. M. (2015). *Time Series Analysis: Forecasting and Control*.
- Huang, C., & Petukhina, A. (2022). *Applied Time Series Analysis and Forecasting with Python*.
- Bollerslev, T. (1986). Generalized autoregressive conditional heteroskedasticity.
- Katsiampa, P. (2017). Volatility estimation for Bitcoin: A comparison of GARCH models.
- Urquhart, A. (2016). The inefficiency of Bitcoin.
- Yahoo Finance. BTC-USD historical data.
