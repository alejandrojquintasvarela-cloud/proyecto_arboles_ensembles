# Árboles de Decisión y Métodos de Ensemble

Estudio del comportamiento de árboles de decisión y de los principales métodos de ensemble (Bagging, Random Forest y Gradient Boosting) en tareas de clasificación y regresión.

Se abordan el control del overfitting, el tratamiento de valores nulos, el desbalanceo de clases, la interpretación de los hiperparámetros clave de cada modelo y el trade-off sesgo-varianza. Se implementa además un árbol de regresión desde cero, comparándolo con la implementación de referencia de scikit-learn, y se ilustra con un ejemplo sintético por qué los modelos lineales fallan ante fronteras de decisión no lineales.

## Contenido

- `arboles_ensembles.ipynb` — notebook con todo el desarrollo, organizado en:
  1. Clasificación con árboles de decisión
  2. Árboles de regresión (incluye implementación propia)
  3. Métodos de ensemble
  4. Límites de los modelos lineales

## Datos

Se usan datasets públicos que se descargan automáticamente al ejecutar el notebook, vía `sklearn.datasets`:
- **Forest Covertype** (`fetch_covtype`) — clasificación multiclase
- **California Housing** (`fetch_california_housing`) — regresión

No es necesario descargar ni subir ningún fichero adicional.

## Cómo ejecutarlo

```bash
pip install scikit-learn numpy pandas matplotlib
jupyter notebook arboles_ensembles.ipynb
```

O directamente en [Google Colab](https://colab.research.google.com/) subiendo el notebook.

## Tecnologías

Python · scikit-learn · NumPy · Pandas · Matplotlib
