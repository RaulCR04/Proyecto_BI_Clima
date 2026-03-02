# 🌧️ Predicción de Precipitación mediante Análisis de Partículas Contaminantes

![Python](https://img.shields.io/badge/Python-3.12-blue?logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data_Wrangling-150458?logo=pandas)
![Scikit-Learn](https://img.shields.io/badge/Scikit_Learn-Machine_Learning-F7931E?logo=scikit-learn)
![TensorFlow](https://img.shields.io/badge/TensorFlow-Deep_Learning-FF6F00?logo=tensorflow)
![XGBoost](https://img.shields.io/badge/XGBoost-Gradient_Boosting-17A2B8?logo=xgboost)

## 📌 Descripción del Proyecto
Este proyecto de Inteligencia de Negocios analiza la correlación histórica (2015-2021) entre los niveles de contaminación atmosférica (PM2.5 / PM10) y la probabilidad de precipitación en 5 de las ciudades más importantes de México. 

El objetivo principal es comprobar estadísticamente y mediante **Inteligencia Artificial** la hipótesis de que las partículas suspendidas actúan como núcleos de condensación, afectando los ciclos de lluvia.

### 🏙️ Ciudades Analizadas:
* Ciudad de México
* Monterrey
* Guadalajara
* Mérida
* Veracruz

## ⚙️ Arquitectura de Datos y Fuentes
* **Clima:** Datos meteorológicos extraídos de la API POWER de la **NASA** (Radiación solar, Humedad, Temperatura, Precipitación).
* **Contaminantes:** Registros de estaciones de monitoreo del **SINAICA** (Sistema Nacional de Información de la Calidad del Aire).

## 🚀 Modelos de Machine Learning Evaluados
Se entrenaron y evaluaron 4 modelos predictivos realizando un split temporal riguroso (Train: 2015-2019 | Test: 2020+):

1. **Regresión Logística:** (Baseline) - Exactitud: **80.36%** 🏆
2. **Random Forest:** - Exactitud: **79.30%**
3. **XGBoost:** - Exactitud: **79.99%**
4. **Red Neuronal LSTM:** (Deep Learning) - Exactitud: **80.18%**

## 📊 Insights Clave de Negocio (Conclusiones)
1. **Validación de Hipótesis:** El algoritmo de *Random Forest* reveló que la media de partículas contaminantes (`pm_media_estado`) es la segunda variable predictora más importante, superando a la temperatura. Esto confirma la fuerte relación entre contaminación y condensación.
2. **Efecto de Lavado Atmosférico:** El Análisis Exploratorio de Datos (EDA) demostró mediante matrices de correlación y diagramas de caja (boxplots) que los días con precipitación presentan una disminución significativa en las partículas suspendidas.
3. **Simplicidad vs. Complejidad:** A pesar de la robustez matemática de XGBoost y las redes LSTM, la Regresión Logística generalizó mejor en los datos de prueba no vistos (década de 2020), demostrando que una excelente Ingeniería de Características (creación de rezagos/lags) es fundamental en sistemas meteorológicos.

## 📂 Estructura del Repositorio
```text
📦 PROYECTO_BI_CLIMA
 ┣ 📂 data
 ┃ ┣ 📂 processed (Datasets listos para ML)
 ┃ ┗ 📂 raw (CSVs originales de NASA y SINAICA)
 ┣ 📂 notebooks
 ┃ ┣ 📜 01_Procesamiento_Datos.ipynb (Data Wrangling y Merge)
 ┃ ┣ 📜 02_EDA_y_Mapas.ipynb (Análisis Exploratorio y Folium)
 ┃ ┗ 📜 03_Modelos_Machine_Learning.ipynb (Entrenamiento de IAs)
 ┗ 📜 README.md