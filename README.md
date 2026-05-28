# AMM — Aprendizaje Automático y Minería de Datos

Actividades de la asignatura **Aprendizaje Automático y Minería de Datos** (UNIR, Grado en Ingeniería Informática — GII32).

Autor: Víctor García Santos

## Actividades

| # | Carpeta | Tema | Técnicas |
|---|---------|------|----------|
| 1 | [`actividad1-eda/`](actividad1-eda/) | Exploración y preprocesamiento de datos | EDA, imputación, normalización, AutoViz |
| 2 | [`actividad2-clasificacion/`](actividad2-clasificacion/) | Clasificación mediante árboles de decisión | DecisionTree, RandomForest, GradientBoosting, GridSearchCV |
| 3 | [`actividad3-regresion/`](actividad3-regresion/) | Regresión | Regresión lineal, árbol de regresión, RandomForest, GradientBoosting |

### Actividad 1 — Análisis exploratorio
Dataset de precios de carburantes en gasolineras de España (2024). Carga, limpieza de inconsistencias, imputación de nulos, normalización/estandarización y análisis automático con AutoViz.

### Actividad 2 — Clasificación con árboles
Mismo dataset de carburantes. Variable objetivo: precio de gasolina 95 E5 discretizado en terciles (barata/media/cara). Comparación de tres algoritmos basados en árboles con ajuste de hiperparámetros (GridSearchCV), evaluación con matriz de confusión, ROC y Precision-Recall, y ampliación por provincias.

### Actividad 3 — Regresión
Dataset Boston Housing (cargado vía `fetch_openml`, con fallback a CMU StatLib). Predicción del precio mediano de la vivienda (MEDV) con regresión lineal simple/múltiple y modelos de árbol, comparados por MAE/MSE/RMSE/R².

## Datos

- **Act1 y Act2:** `gii32_ act1_precios_carburantes_24.csv` (incluido en cada carpeta).
- **Act3:** Boston Housing se descarga en tiempo de ejecución (no hay fichero local).

## Entorno

Notebooks ejecutados con **Python 3.12.10** en un entorno virtual local (`venv/`, no versionado en git).

Versiones exactas usadas:

| Paquete | Versión |
|---------|---------|
| scikit-learn | 1.8.0 |
| pandas | 2.3.3 |
| numpy | 2.4.4 |
| scipy | 1.17.1 |
| matplotlib | 3.10.8 |
| seaborn | 0.13.2 |
| python-docx | 1.2.0 |
| autoviz | 0.1.905 |
| jupyter | 1.1.1 |
| notebook | 7.5.5 |
| nbconvert | 7.17.0 |
| ipykernel | 7.2.0 |

> **Nota.** Boston Housing (Act3) se retiró de scikit-learn en la 1.2; el notebook lo carga vía `fetch_openml` con fallback a CMU StatLib, así que funciona en 1.8.

### Recrear el entorno

```bash
python -m venv venv
# Windows
venv\Scripts\activate
# Linux/macOS
source venv/bin/activate

pip install -r requirements.txt
```

Cada notebook (`.ipynb`) está guardado **con sus outputs** para revisarlo sin re-ejecutar.

## Material

[`material/`](material/) contiene notebooks de ejemplo de la asignatura usados como referencia.
