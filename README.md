# Trabajo Práctico Integrador 2 – Aprendizaje No Supervisado

## Segmentación de perfiles espacio-temporales de siniestralidad vial en motocicletas mediante K-Means y GMM

### Descripción del proyecto

Este trabajo tiene como objetivo analizar los patrones espacio-temporales de los hechos de siniestralidad vial en motocicletas registrados en la provincia del Chaco.

Se utiliza un enfoque de aprendizaje no supervisado para agrupar perfiles construidos a partir de la combinación de departamento y año, considerando la distribución de los hechos según el día de la semana y la franja horaria.

### Dataset

- Archivo: `SAT-MV-BU.csv`
- Provincia analizada: Chaco.
- Unidad de análisis: Departamento-Año.
- Registros considerados: víctimas asociadas a motocicletas.

### Metodología

1. Carga y filtrado de los datos correspondientes a la provincia del Chaco.
2. Identificación de víctimas asociadas a motocicletas.
3. Eliminación de registros duplicados mediante el identificador del hecho (`id_hecho`).
4. Procesamiento de fechas y horarios.
5. Clasificación en cuatro franjas horarias: madrugada, mañana, tarde y noche.
6. Construcción de perfiles departamento-año mediante 28 variables temporales.
7. Estandarización de las variables.
8. Evaluación y comparación de los algoritmos K-Means y Gaussian Mixture Model (GMM).
9. Análisis e interpretación de los clusters obtenidos.

### Tecnologías y herramientas

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab
- Git y GitHub

### Algoritmos utilizados

- K-Means
- Gaussian Mixture Model (GMM)

### Evaluación

Se utilizan las siguientes métricas para evaluar los agrupamientos:

- Silhouette Score.
- Davies-Bouldin Index.
- Calinski-Harabasz Index.
- AIC y BIC para GMM.

También se realizan visualizaciones mediante gráficos temporales, mapas de calor y reducción de dimensionalidad con PCA.

### Alcance y limitaciones

El análisis identifica agrupamientos de perfiles departamento-año a partir de hechos registrados. Los resultados describen patrones dentro de los datos disponibles y no representan por sí solos una medida de riesgo individual o una tasa de siniestralidad, ya que no se incorporan variables de exposición al tránsito.

### Contexto académico

Trabajo Práctico Integrador 2 – Asignatura: Aprendizaje No Supervisado.

Tecnicatura Superior en Ciencia de Datos e Inteligencia Artificial.