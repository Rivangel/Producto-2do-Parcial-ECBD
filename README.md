# Predicción de Deserción Estudiantil con Regresión Logística

Proyecto de Machine Learning (clasificación binaria supervisada) que predice el riesgo de deserción (`Dropout`) de estudiantes universitarios, usando Regresión Logística sobre el dataset [Predict Students' Dropout and Academic Success](https://archive.ics.uci.edu/dataset/697) del UCI Machine Learning Repository.

## Estructura del proyecto

```
.
├── data/
│   ├── raw/            # Dataset original descargado desde UCI (students_dropout_raw.csv)
│   └── processed/      # Conjuntos train.csv / test.csv generados por el notebook
├── models/
│   ├── logistic_regression_model.pkl   # Clasificador de Regresión Logística entrenado
│   ├── preprocessor.pkl                # ColumnTransformer (OneHotEncoder + StandardScaler) ajustado
│   └── pipeline_completo.pkl           # Pipeline (preprocesador + modelo) listo para usar
├── notebooks/
│   └── 01_regresion_logistica_desercion.ipynb   # Notebook principal (todas las fases del proyecto)
├── reports/
│   ├── 01_balance_clases.png ... 07_curva_roc.png   # Gráficas exportadas por el notebook
│   └── resumen_ejecutivo.md            # Resumen no técnico dirigido a directivos
├── requirements.txt
└── README.md
```

## Cómo ejecutar el proyecto

### 1. Crear entorno virtual e instalar dependencias

```bash
python3 -m venv .venv
source .venv/bin/activate        # En Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

### 2. Ejecutar el notebook

```bash
jupyter notebook notebooks/01_regresion_logistica_desercion.ipynb
```

Dentro de Jupyter, usar **Kernel → Restart & Run All** (o el botón "Run All"). El notebook:

- Descarga el dataset automáticamente desde UCI (requiere conexión a internet) — no depende de ningún archivo local previo.
- Es completamente reproducible: usa `random_state=42` en todas las particiones y modelos.
- Genera y guarda automáticamente todos los artefactos (`/models`) y gráficas (`/reports`) al ejecutarse.

También puede ejecutarse de forma no interactiva desde la terminal:

```bash
jupyter nbconvert --to notebook --execute --inplace notebooks/01_regresion_logistica_desercion.ipynb
```

### 3. Usar el modelo guardado para predecir nuevos casos

```python
import joblib
import pandas as pd

pipeline = joblib.load('models/pipeline_completo.pkl')

# nuevos_datos debe ser un DataFrame con las mismas 36 columnas del dataset original
prediccion = pipeline.predict(nuevos_datos)
probabilidad = pipeline.predict_proba(nuevos_datos)[:, 1]
```

## Resumen del proyecto

- **Problema:** clasificación binaria supervisada — predecir si un estudiante desertará (`Dropout`) o no (`No-Dropout`), a partir de información socioeconómica, académica previa y rendimiento del 1er/2do semestre.
- **Modelo final:** Regresión Logística con `C=0.1`, `solver='liblinear'`, `class_weight='balanced'` (seleccionada por priorizar el recall de la clase Dropout tras comparar 2 configuraciones con validación cruzada).
- **Desempeño en test:** Accuracy 0.88, Precision 0.80, Recall 0.85, F1 0.82, AUC 0.93.
- **Variables más influyentes:** unidades curriculares aprobadas en 1er/2do semestre, y factores financieros (beca, deuda, estado de pagos de matrícula).

Para una explicación no técnica dirigida a directivos, ver [`reports/resumen_ejecutivo.md`](reports/resumen_ejecutivo.md).
