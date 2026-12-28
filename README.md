
# Predicción de clicks y selección de features en publicidad digital

## Descripción del proyecto

El objetivo de este proyecto es identificar qué variables permiten mejorar la predicción de la probabilidad de click (pCTR) de una impresión publicitaria mediante modelos de regresión logística.

Se analizaron más de 1,27 millones de impresiones publicitarias de Taobao y se evaluaron siete variables candidatas, considerando tanto su capacidad predictiva como su disponibilidad y viabilidad en un entorno de producción.

## Metodología

- Análisis exploratorio de datos, distribuciones, valores faltantes y correlaciones.
- Análisis de la relación entre las variables candidatas y el CTR.
- Preprocesamiento de variables numéricas y categóricas.
- Evaluación de 17 configuraciones de regresión logística.
- Análisis del aporte individual e incremental de cada variable.
- Detección y prevención de data leakage.
- Selección de features mediante validación temporal y evaluación sobre datos independientes de test.

## Resultados

El modelo seleccionado incorpora cuatro variables adicionales al baseline:

- Afinidad entre el usuario y la categoría del anuncio.
- Calidad del anuncio.
- Nivel de engagement del usuario.
- Tipo de dispositivo.

| Métrica | Baseline | Modelo final |
|---|---:|---:|
| Log Loss | 0.197335 | 0.186084 |
| ROC-AUC | 0.575582 | 0.700676 |
| Average Precision | 0.065548 | 0.122341 |

El modelo final logró una reducción del **5,70% en Log Loss** y una mejora del **86,64% en Average Precision** respecto del baseline en test.

## Principales conclusiones

- La afinidad usuario–categoría fue la variable de mayor aporte predictivo, incluso considerando su cobertura parcial.
- La incorporación de variables altamente correlacionadas no necesariamente mejora el rendimiento del modelo.
- Se identificó una variable con data leakage, cuyo uso generaba mejoras artificiales en las métricas.
- Fue posible alcanzar un rendimiento prácticamente equivalente al de modelos más complejos utilizando un conjunto reducido de variables.

La selección final busca equilibrar el rendimiento predictivo, la complejidad del modelo y su viabilidad en producción.

## Tecnologías utilizadas

Python · pandas · NumPy · scikit-learn · Jupyter Notebook

## Fuente de datos

Versión adaptada del dataset [Ad Display/Click Data on Taobao.com](https://tianchi.aliyun.com/dataset/56), de Alibaba/Tianchi.

## Disponibilidad de los datos

El análisis utiliza una versión adaptada del dataset Ad Display/Click Data on Taobao.com. El archivo de datos no se incluye en el repositorio.

El notebook conserva el código, las visualizaciones y los resultados de la ejecución completa, por lo que es posible consultar y evaluar el análisis sin descargar el dataset.

## Notebook

[Consultar el análisis completo](pctr_feature_selection.ipynb)
