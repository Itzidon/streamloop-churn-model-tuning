# StreamLoop - Informe de optimización

## Objetivo
Detectar clientes con riesgo de cancelación.

## Metodología
- División estratificada 80/20.
- Preprocesamiento dentro de Pipeline.
- Regresión logística con parámetros por defecto como línea base.
- RandomizedSearchCV seguido de GridSearchCV.
- Validación cruzada estratificada de cinco folds.
- Búsquedas ajustadas únicamente sobre entrenamiento.
- Selección mediante Recall y revisión de estabilidad.

## Justificación de la métrica
Recall permite priorizar la detección de cancelaciones, cuyo coste es superior al de una retención innecesaria.

## Resultados en test

| Métrica | Línea base | Modelo ajustado |
|---|---:|---:|
| Recall | 0.5588 | 0.7834 |
| Precision | 0.6572 | 0.5078 |
| F1 | 0.6040 | 0.6162 |
| Accuracy | 0.8055 | 0.7410 |

## Hiperparámetros finales

- model__C: 3.2903445623126677
- model__class_weight: balanced
- model__max_iter: 300
- model__solver: lbfgs

## Estabilidad y selección
- Recall medio CV elegido: 0.8020
- Desviación estándar: 0.0376
- Recall de alternativa más estable: 0.8013
- Desviación de alternativa: 0.0366
Se elige el mayor recall medio por la prioridad de negocio, considerando explícitamente la dispersión de los candidatos.

## Impacto y trade-offs
- Falsos negativos iniciales: 165
- Falsos negativos finales: 81
- Falsos positivos iniciales: 109
- Falsos positivos finales: 284
- Variación Recall: +0.2246
- Variación Precision: -0.1494
Los cambios deben interpretarse considerando el coste de las campañas de retención y las cancelaciones no detectadas.

## Prevención de data leakage
El preprocesamiento se ajustó dentro del Pipeline. El test solo se utilizó para evaluar la línea base y el modelo final. El mejor estimador se obtuvo mediante refit automático, sin reentrenamiento manual.
