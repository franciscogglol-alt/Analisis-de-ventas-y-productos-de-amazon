# Análisis de ventas de Amazon

Este proyecto presenta un análisis básico de datos de ventas de Amazon utilizando Python, pandas, Plotly y Jupyter Notebook. El objetivo es explorar el dataset, limpiar los datos y generar visualizaciones simples para identificar patrones en precios, calificaciones y categorías de productos.

## Objetivo

Responder preguntas como:
- ¿Qué categorías tienen mayor presencia en el dataset?
- ¿Cuál es la relación entre precio y calificación?
- ¿Qué productos destacan por su rating?
- ¿Cómo se distribuyen las ventas por categoría y por rango de valoración?

## Dataset

El análisis utiliza el archivo:
- Dataset/amazon.csv

El dataset contiene información sobre productos de Amazon, incluyendo:
- nombre del producto
- precio actual
- precio con descuento
- porcentaje de descuento
- rating
- cantidad de reseñas
- categoría

## Estructura del proyecto

- notebook/Amazon_sales.ipynb: notebook principal con el análisis y las visualizaciones.
- Dataset/amazon.csv: archivo de datos utilizado.
- notebook/README.txt: documentación del proyecto.

## Análisis realizado

En el notebook se realizan las siguientes etapas:
1. Carga y exploración inicial del dataset.
2. Limpieza de columnas numéricas y transformación de tipos.
3. Separación de categorías principales y subcategorías.
4. Visualización de ventas por categoría.
5. Análisis de relación entre precio y rating.
6. Identificación de productos destacados por categoría.

## Herramientas utilizadas

- Python
- pandas
- numpy
- Plotly
- Jupyter Notebook

## Requisitos

Instala las dependencias con:

```bash
pip install pandas numpy plotly jupyter
```

## Cómo ejecutar

1. Abre el notebook en Jupyter:
   ```bash
   jupyter notebook
   ```
2. Navega a la carpeta notebook.
3. Abre Amazon_sales.ipynb y ejecuta las celdas.

## Posibles próximos pasos

- Añadir más visualizaciones comparativas.
- Crear un reporte en Markdown o HTML.
- Guardar gráficos como imágenes para incluirlos en GitHub.

## Conclusión

Este proyecto sirve como una introducción práctica al análisis de datos con Python, mostrando cómo transformar datos crudos en información útil mediante visualizaciones sencillas y explicativas.
