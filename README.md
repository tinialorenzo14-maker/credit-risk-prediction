
# Predicción de Riesgo Crediticio - German Credit

Modelo de clasificación binaria para detectar clientes morosos en una cartera de crédito.

## Problema
Aprobar a un cliente moroso cuesta 5 veces más que rechazar a un buen cliente. Por eso el modelo no se optimizó por accuracy, sino por costo de negocio: Costo = 5*FN + FP.

## Datos
- German Credit: 1.000 clientes, 20 variables
- Variable objetivo: good (70%) / bad (30%)
- Split estratificado 70/30 y validación cruzada de 5 folds para elegir el umbral

## Modelos comparados

| Modelo | ROC AUC | Recall bad | F1 bad | Costo |
| --- | --- | --- | --- | --- |
| Naive Bayes | 0.788 | 0.844 | 0.612 | 152 |
| Regresión Logística | 0.801 | 0.867 | 0.595 | 154 |
| Random Forest | 0.786 | 0.833 | 0.575 | 171 |
| XGBoost | 0.767 | 0.811 | 0.577 | 175 |

## Resultado
Naive Bayes, con umbral optimizado en 0.20, redujo el costo estimado de error en 39% frente al umbral por defecto de 0.5, detectando 
