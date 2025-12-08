## 🛒 Forecasting Retail — Machine Learning Project

Este proyecto desarrolla un modelo de predicción de demanda en retail, con el objetivo de estimar ventas futuras de productos en un hipermercado mediante técnicas de Machine Learning.

Se implementa un flujo completo de datos, desde la exploración y limpieza hasta modelado, preselección de variables y preparación del código para producción. El resultado es un sistema capaz de anticipar la demanda futura con el fin de mejorar inventarios, reducir quiebres de stock y optimizar toma de decisiones comerciales.

---

## 🎯Objetivo del Proyecto

Responder a la pregunta principal de negocio:

¿Cómo predecir la demanda futura de productos para optimizar inventarios y reducir pérdidas por sobrestock o rotura de stock?

El modelo busca apoyar decisiones estratégicas como compras, logística y pricing, proporcionando un sistema escalable para forecasting periódico.

---

## 📑 Datos Utilizados

- |---------- Dataset / Archivo ----------| ---------- Tipo de Información ----------    | ---------- Descripción ----------|

- hipermercado.db ------> Base SQL -------> Ventas históricas, productos, fechas, tiendas
- DatosParaProduccion.csv -------> CSV procesado -------> Dataset final para inferencia/producción

--- 

## 🧩 Metodología

Pipeline aplicado de forma end-to-end:
	
1. Data Understanding
   - Se inició analizando la estructura de la base de datos hipermercado.db, identificando tablas relevantes, llaves clave, granularidad temporal y variables relacionadas a ventas, productos y tiendas.
   - Se definieron preguntas analíticas y se validó que el dataset era adecuado para forecasting.
     
2. Calidad de Datos
   - Se realizó auditoría de calidad para garantizar consistencia: detección de valores nulos, duplicados, registros inconsistentes, outliers y errores potenciales.
   - Se aplicaron estrategias de limpieza, imputación y estandarización de formatos.
     
3. Análisis Exploratorio(EDA)
   - Se exploraron patrones estacionales, tendencias históricas y comportamiento de demanda por categoría y tienda.
   - Se evaluaron correlaciones, variaciones por fecha, picos de consumo, efecto de días festivos y estacionalidad.

4. Feature Engineering(Transformación de Datos)

    Se generaron variables derivadas para mejorar la capacidad predictiva del modelo:
    - Variables temporales (mes, día, semana, festivo, fin de semana)
    - Lags y ventanas móviles para capturar histórico reciente
    - Normalización/estandarización de variables numéricas
    - Codificación de categorías mediante One-Hot Encoding
      
5. Preselección de variables
    - Se evaluó la importancia de variables mediante técnicas estadísticas y de Machine Learning para eliminar ruido y reducir dimensionalidad.
    - Se retuvieron solo las características con mayor correlación y aportación al modelo.
  
6. Preseleccion de variables

Se entrenaron modelos supervisados de regresión para predecir ventas futuras.

  Entre los algoritmos evaluados típicamente destacan:
  - Regresión Lineal
  - Random Forest Regressor
  - XGBoost / Gradient Boosting
  - Modelos basados en series temporales
      
  Se seleccionó el mejor modelo considerando métricas como RMSE, MAPE, MAE y performance sobre datos no vistos.

7. Preparación para producción y reentrenamiento
   - Se encapsuló el flujo en scripts listos para desplegar en ambiente productivo.
   - Incluye lectura de datos, transformación, carga del modelo entrenado y generación de predicciones automáticas.

--- 

## 🛠️ Herramientas usadas

- Python
- Pandas
- NumPy
- Scikit-Learn
- Matplotlib
- Seaborn
- SQL
- Jupyter Notebook
