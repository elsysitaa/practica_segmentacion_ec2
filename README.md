# Detección de Fraude con Random Forest en AWS EC2

Proyecto de aprendizaje automático para detectar transacciones fraudulentas, ajustar los datos de entrada y guardar el modelo entrenado listo para usarse en producción.

## Archivos incluidos
* `scaler_fraude.pkl`: Archivo que ajusta los 8 datos de cada transacción al formato que aprendió el modelo.
* `modelo_fraude_opt.pkl`: Modelo Random Forest entrenado para calcular la probabilidad de fraude.

## Resultados principales
* **Fraudes detectados (Recall):** `71%` (`0.71` — 15 de 21 fraudes reales)
* **Capacidad de distinción (ROC-AUC):** `0.8319`

## Conclusión

1. **¿Qué tan bien detectó los fraudes el modelo?**
   De 21 transacciones fraudulentas reales, el modelo logró atrapar **15** (un **71%** de acierto en fraudes) y dejó pasar **6**. Además, se equivocó solo con **6** compras normales marcándolas por error como sospechosas. En resumen, atrapó a la gran mayoría de los fraudes, aunque todavía se le escaparon casi 3 de cada 10.

2. **¿Qué significa el puntaje de 0.8319 (ROC-AUC)?**
   Significa que el modelo es bastante bueno para diferenciar una compra normal de una fraudulenta: casi siempre le da una calificación de riesgo más alta a los fraudes reales que a las compras legítimas. Mientras ese puntaje mide qué tan bien distingue entre ambos casos en general, el 71% anterior muestra cuántos fraudes logró frenar con el límite de alerta que elegimos.

3. **¿Para qué sirven los archivos guardados en un sistema real?**
   Al guardar `scaler_fraude.pkl` y `modelo_fraude_opt.pkl` en la nube (por ejemplo, en Amazon S3), una aplicación o página web puede usarlos al instante sin tener que volver a entrenar nada. Cuando llega una compra nueva, el sistema sigue dos pasos:
   * Primero pasa los 8 datos de la compra por **`scaler_fraude.pkl`** para acomodarlos en el mismo formato con el que aprendió el modelo.
   * Después pasa por **`modelo_fraude_opt.pkl`**, que calcula qué tan probable es que esa compra sea un fraude.
