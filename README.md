# Análisis Exploratorio y Clasificación k-NN del Dataset Iris

## 📋 Descripción del Proyecto

Este proyecto implementa un análisis exploratorio de datos completo y aplica un modelo de clasificación k-Nearest Neighbors (k-NN) al famoso dataset Iris. El objetivo es demostrar el flujo completo de un proyecto de ciencia de datos: desde la exploración inicial hasta la evaluación del modelo.

## 🎯 Objetivos

- Realizar análisis exploratorio de datos (EDA) del dataset Iris
- Visualizar relaciones entre variables usando gráficos de dispersión y pairplots
- Preparar los datos para aprendizaje automático
- Entrenar un modelo de clasificación k-Nearest Neighbors
- Evaluar el rendimiento del modelo usando métricas y matriz de confusión
- Interpretar los resultados obtenidos

## 🔧 Requerimientos

### Librerías Necesarias
```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

### Versiones Utilizadas
- Python 3.8+
- pandas 1.5+
- numpy 1.21+
- matplotlib 3.5+
- seaborn 0.11+
- scikit-learn 1.1+

## 📊 Dataset

**Nombre**: Iris Dataset (iris.csv)
- **Registros**: 149 flores
- **Características**: 4 variables numéricas
  - `sepal_length`: Longitud del sépalo (cm)
  - `sepal_width`: Ancho del sépalo (cm)
  - `petal_length`: Longitud del pétalo (cm)
  - `petal_width`: Ancho del pétalo (cm)
- **Variable objetivo**: `species` (3 especies de iris)
  - Iris-setosa: 49 muestras
  - Iris-versicolor: 50 muestras
  - Iris-virginica: 50 muestras

## 🔍 Metodología

### 1. Carga y Preparación de Datos
- Lectura del archivo CSV
- Renombramiento de columnas para facilitar el análisis
- Verificación de valores nulos (resultado: 0 valores faltantes)
- Análisis de estadísticas descriptivas

### 2. Análisis Exploratorio de Datos (EDA)

#### Visualizaciones Implementadas:
- **Pairplot**: Matriz de gráficos de dispersión entre todas las variables
- **Heatmap de correlación**: Visualización de correlaciones entre variables numéricas
- **Gráficos de dispersión específicos**:
  - Sepal Length vs Sepal Width
  - Petal Length vs Petal Width
- **Boxplots**: Distribución de cada variable por especie

#### Insights del EDA:
- **Correlaciones fuertes**: Petal length y petal width (r=0.96)
- **Separabilidad**: Las especies muestran patrones distintivos
- **Iris-setosa**: Claramente separable del resto
- **Iris-versicolor e Iris-virginica**: Cierto solapamiento en algunas características

### 3. Preparación para Machine Learning
- **División de variables**:
  - Variables predictoras (X): sepal_length, sepal_width, petal_length, petal_width
  - Variable objetivo (y): species
- **División train/test**: 80% entrenamiento, 20% prueba (random_state=42)

### 4. Modelado
- **Algoritmo**: k-Nearest Neighbors (k-NN)
- **Parámetros**: k=5 vecinos
- **Entrenamiento**: Ajuste en conjunto de entrenamiento (119 muestras)
- **Predicción**: Evaluación en conjunto de prueba (30 muestras)

## 📈 Resultados

### Métricas de Rendimiento
- **Precisión (Accuracy)**: 93.33%
- **Muestras de prueba**: 30 flores
- **Predicciones correctas**: 28 flores
- **Predicciones incorrectas**: 2 flores

### Matriz de Confusión
```
                  Predicho
Real           setosa  versicolor  virginica
setosa           10        0          0
versicolor        0        7          2
virginica         0        0         11
```

### Análisis de Errores
- **Iris-setosa**: 100% de precisión (10/10 correctas)
- **Iris-versicolor**: 77.8% de precisión (7/9 correctas, 2 confundidas con virginica)
- **Iris-virginica**: 100% de precisión (11/11 correctas)

### Estadísticas por Especie

#### Iris-setosa:
- Sepal length: 5.00 ± 0.36 cm
- Sepal width: 3.42 ± 0.38 cm
- Petal length: 1.46 ± 0.17 cm
- Petal width: 0.24 ± 0.11 cm

#### Iris-versicolor:
- Sepal length: 5.94 ± 0.52 cm
- Sepal width: 2.77 ± 0.31 cm
- Petal length: 4.26 ± 0.47 cm
- Petal width: 1.33 ± 0.20 cm

#### Iris-virginica:
- Sepal length: 6.59 ± 0.64 cm
- Sepal width: 2.97 ± 0.32 cm
- Petal length: 5.55 ± 0.55 cm
- Petal width: 2.03 ± 0.27 cm

## 🔍 Conclusiones

### Fortalezas del Modelo
1. **Alta precisión general**: 93.33% de accuracy
2. **Excelente separación de Iris-setosa**: Características muy distintivas
3. **Buena performance en Iris-virginica**: Sin errores de clasificación

### Áreas de Mejora
1. **Confusión entre especies similares**: Iris-versicolor e Iris-virginica comparten algunas características
2. **Posibles optimizaciones**: 
   - Probar diferentes valores de k
   - Implementar validación cruzada
   - Considerar algoritmos alternativos (SVM, Random Forest)

### Insights Biológicos
- **Iris-setosa** se distingue claramente por pétalos más pequeños
- **Iris-virginica** tiende a tener las dimensiones más grandes
- **Iris-versicolor** presenta características intermedias
- Las dimensiones de los pétalos son más discriminativas que las de los sépalos

## 📁 Estructura del Proyecto

```
Practica Iris/
├── iris.csv                    # Dataset original
├── analisis_iris.ipynb        # Jupyter Notebook con análisis completo
├── README.md                   # Este archivo
└── practica iris.txt          # Descripción inicial del proyecto
```

## 🚀 Cómo Ejecutar

1. **Clonar o descargar** el proyecto
2. **Instalar dependencias**:
   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn
   ```
3. **Abrir Jupyter Notebook**:
   ```bash
   jupyter notebook analisis_iris.ipynb
   ```
4. **Ejecutar celdas** en orden secuencial

## 👥 Aplicaciones Prácticas

Este proyecto demuestra técnicas fundamentales en:
- **Ciencia de Datos**: EDA, visualización, feature engineering
- **Machine Learning**: Clasificación supervisada, evaluación de modelos
- **Estadística**: Análisis descriptivo, correlaciones
- **Programación**: Python, pandas, scikit-learn, matplotlib

## 📝 Notas Técnicas

- **Reproducibilidad**: random_state=42 para resultados consistentes
- **Escalabilidad**: El código puede adaptarse fácilmente a otros datasets
- **Documentación**: Código comentado y explicaciones detalladas
- **Visualización**: Gráficos informativos y profesionales

---

**Fecha de creación**: Septiembre 2025  
**Herramientas**: Python, Jupyter Notebook, scikit-learn, seaborn  
**Tipo de proyecto**: Análisis Exploratorio y Clasificación Supervisada
