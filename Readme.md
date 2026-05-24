# Clasificador Bayes Ingenuo

Este proyecto implementa un clasificador Bayes Ingenuo capaz de trabajar con variables continuas y discretas. El sistema permite cargar un dataset principal, seleccionar una columna clase, configurar el porcentaje de entrenamiento, elegir el tratamiento de variables continuas y clasificar nuevas instancias mediante un archivo externo.

La interfaz fue desarrollada con `ipywidgets` y puede ejecutarse dentro de Jupyter Notebook o presentarse como aplicación interactiva mediante `Voila`.

para subir cualquier cambio:
git status
git add .
git commit -m "Actualizacion del proyecto"
git push


---

## Funcionalidades principales

- Carga de dataset principal en formato CSV.
- Selección del atributo de clase.
- Validación de dataset y parámetros de entrada.
- Limpieza de valores nulos o inválidos.
- Clasificador de dos o más clases.
- Manejo de variables discretas.
- Suavizado de Laplace para variables discretas.
- Manejo de variables continuas mediante:
  - Función de densidad normal.
  - Discretización por intervalos de anchos iguales.
  - Discretización por intervalos de frecuencias iguales.
- Método de validación simple:
  - X% para entrenamiento.
  - 100%-X% para prueba.
- Métricas de evaluación:
  - Accuracy.
  - Precisión.
  - Recall.
  - F1-score.
  - Matriz de confusión.
- Clasificación de archivo externo con una o más instancias.
- Interfaz visual organizada en pestañas.
- Ejecución mediante Voila para mostrar solo la interfaz.

---

## Tecnologías utilizadas

El proyecto fue desarrollado en Python utilizando las siguientes librerías:

- `pandas`: manejo y análisis de datos.
- `numpy`: operaciones numéricas.
- `matplotlib`: generación de gráficas.
- `seaborn`: visualización de la matriz de confusión.
- `scikit-learn`: división de datos y cálculo de métricas de evaluación.
- `ipywidgets`: creación de la interfaz interactiva en Jupyter.
- `IPython.display`: visualización de tablas, salidas y limpieza de resultados.
- `voila`: ejecución del notebook como aplicación web interactiva.

---

## Instalación de dependencias

Antes de ejecutar el proyecto, instala las librerías necesarias desde la terminal de Visual Studio Code:

ejemplo para abrirlo en terminal

voila Clasificador_Bayes_Voila.ipynb
Para correrlo ocupas instalado todo eso en terminal:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn ipywidgets voila
pip install voila ipywidgets jupyterlab_widgets 



