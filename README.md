# StreamLoop - Ajuste del modelo de cancelación

## Objetivo

Optimizar un modelo de clasificación para detectar
clientes con riesgo de cancelar su suscripción.

## Metodología

- Dataset oficial IBM Telco Customer Churn.
- División estratificada de entrenamiento y test.
- Preprocesamiento integrado en Pipeline.
- Regresión logística como línea base.
- RandomizedSearchCV para búsqueda amplia.
- GridSearchCV para ajuste focalizado.
- Validación cruzada estratificada de cinco folds.
- Recall como métrica principal.
- Análisis de estabilidad y prevención de data leakage.

## Resultados

- Mejora del Recall en test: 22,46 puntos porcentuales.
- Reducción de Precision: 14,94 puntos porcentuales.
- Recall medio en validación cruzada: 80,20 %.
- Desviación estándar: 3,76 puntos porcentuales.
- Notebook ejecutado: 11 de 11 celdas.
- Errores de ejecución: 0.

## Justificación de negocio

Se prioriza detectar clientes con riesgo de cancelación,
aceptando un aumento de falsos positivos debido al mayor
coste de las cancelaciones no detectadas.

## Archivos

- notebooks/streamloop_tuning.ipynb
- tuning_report.md
- requirements.txt

## Reproducción

Utilizar Python 3.12 y ejecutar:

    python -m pip install -r requirements.txt
    python -m ipykernel install --user --name streamloop
    python -m nbconvert --to notebook --execute --inplace --ExecutePreprocessor.kernel_name=streamloop --ExecutePreprocessor.timeout=600 notebooks/streamloop_tuning.ipynb

## Autora

Itziar Dondiz
