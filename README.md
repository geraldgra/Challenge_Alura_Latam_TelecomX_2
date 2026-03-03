# Análisis Predictivo de Churn de Clientes en TelecomX parte 2 para Alura Latam

## 📄 Descripción del Proyecto

Este proyecto tiene como objetivo desarrollar un modelo predictivo para identificar clientes propensos a la cancelación (churn) en la empresa de telecomunicaciones Telecomx. A través del análisis de diversas características de los clientes y sus servicios, buscamos comprender los factores clave que impulsan el churn y proponer estrategias de retención basadas en estos hallazgos. La finalidad es reducir la tasa de abandono de clientes y mejorar la lealtad.

## 📊 Datos

El análisis se realizó sobre el dataset `datos_tratados_Telecomx-2.csv`, que contiene información detallada sobre los clientes de Telecomx. Las variables incluidas abarcan datos demográficos, servicios contratados, tipo de contrato, método de pago y el estado de churn del cliente. Se realizó una limpieza inicial para remover registros con `ChargesTotal` en 0, ya que representaban clientes sin actividad y podían sesgar el modelo.

## 🛠️ Metodología

El proceso de desarrollo del modelo siguió los siguientes pasos:

1.  **Carga y Exploración de Datos:** Importación de librerías esenciales y una revisión inicial de la estructura y tipos de datos.
2.  **Preparación de Datos:**
    *   Eliminación de la columna `CustomerID` por ser irrelevante para la predicción.
    *   Codificación de variables categóricas (binarias a 0/1 y otras con One-Hot Encoding).
    *   Normalización de las características numéricas utilizando `MinMaxScaler` para escalar los valores entre 0 y 1.
    *   Identificación y eliminación de la variable `ChargesDaily` debido a su alta correlación con `ChargesMonthly`.
3.  **Análisis de Correlación y Visualización:** Estudio de la relación entre las variables explicativas y la variable objetivo `Churn` mediante boxplots y matrices de correlación.
4.  **División de Datos:** El conjunto de datos se dividió en un 80% para entrenamiento y un 20% para prueba, utilizando `stratify=y` para mantener la proporción de churn debido al desbalance de clases.
5.  **Modelado Predictivo:**
    *   **Baseline Model:** Un `DummyClassifier` para establecer un punto de referencia.
    *   **K-Nearest Neighbors (KNN):** Implementación y entrenamiento de un clasificador KNN.
    *   **Random Forest Classifier:** Implementación y entrenamiento de un clasificador Random Forest.
6.  **Evaluación de Modelos:** Comparación de los modelos utilizando métricas de clasificación clave (`Accuracy`, `Precision`, `Recall`, `F1-Score`) y matrices de confusión.
7.  **Optimización y Balanceo:**
    *   Análisis de la importancia de las características del modelo Random Forest.
    *   Aplicación de técnicas de undersampling (`NearMiss`) en el conjunto de entrenamiento para abordar el desbalance de clases.
    *   Reentrenamiento de modelos Random Forest con las 10 y 20 características más importantes junto con el balanceo de clases.

## 🤖 Modelo Seleccionado (Champion Model)

El modelo con mejor rendimiento, especialmente en la identificación de clientes que realizan churn (`Recall`), fue el **Random Forest Classifier** entrenado con las **20 características más importantes** del dataset, y aplicando la técnica de balanceo **NearMiss** en el conjunto de entrenamiento. Este modelo ofrece un equilibrio óptimo entre la capacidad de detección de churners reales y la precisión general, lo cual es fundamental para implementar estrategias de retención efectivas.

El modelo campeón ha sido guardado como `champion_model.pkl` utilizando `pickle`.

## 💡 Hallazgos Clave y Estrategias de Retención Propuestas

Basado en la importancia de las características, los factores que más influyen en el churn son:

*   **`Tenure` (Antigüedad del Cliente):** Clientes con menor antigüedad son más propensos al churn.
*   **`ChargesTotal` y `ChargesMonthly`:** Bajos cargos totales y mensuales se asocian con mayor churn.
*   **`Contract_Month-to-month`:** Los contratos mes a mes tienen una alta correlación con el abandono.
*   **`InternetService_Fiber optic`:** Clientes con fibra óptica muestran una mayor propensión al churn.
*   **`PaymentMethod_Electronic check`:** Este método de pago se asocia con mayor tasa de churn.
*   **`OnlineSecurity` y `TechSupport`:** La falta de estos servicios adicionales contribuye al churn.

### Estrategias de Retención:

1.  **Programas de Fidelización para Clientes Nuevos:** Implementar un acompañamiento intensivo durante los primeros meses, ofreciendo incentivos para superar el umbral de 6-12 meses.
2.  **Incentivar Contratos a Largo Plazo y Pagos Automatizados:** Promocionar contratos anuales o bianuales con beneficios exclusivos y facilitar la domiciliación de pagos.
3.  **Mejorar el Valor Percibido de los Servicios:** Ofrecer paquetes de servicios que agreguen valor sin incrementos drásticos en el costo, especialmente para clientes con bajo gasto mensual.
4.  **Reforzar Seguridad en Línea y Soporte Técnico:** Destacar el valor de los servicios de `OnlineSecurity` y `TechSupport`, ofreciendo pruebas gratuitas o incluyéndolos en paquetes premium.
5.  **Análisis Específico para Fibra Óptica:** Investigar las razones detrás del alto churn en este segmento para ajustar ofertas y servicios.

## 🚀 Uso

Para ejecutar este proyecto, clona el repositorio y abre el notebook de Colab. Asegúrate de tener instaladas las librerías necesarias (`pandas`, `numpy`, `seaborn`, `matplotlib`, `scikit-learn`, `imblearn`, `plotly`).

```python
# Cargar el modelo campeón
import pickle
loaded_model = pickle.load(open('champion_model.pkl', 'rb'))
# Ahora puedes usar loaded_model para hacer predicciones
```
