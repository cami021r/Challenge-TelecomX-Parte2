# Telecom X: Análisis y Predicción de Deserción de Clientes (Churn)

![Python](https://img.shields.io/badge/Python-3.10-blue) ![Pandas](https://img.shields.io/badge/Pandas-Data_Analysis-purple) ![Machine Learning](https://img.shields.io/badge/Machine_Learning-Scikit--Learn-orange) ![Challenge](https://img.shields.io/badge/Challenge-Telecom_X-blue) ![Status](https://img.shields.io/badge/Status-In_Production_Evaluation-yellow)

## Descripción del Proyecto
Este repositorio documenta el ciclo completo de ciencia de datos aplicado al problema de la deserción de clientes (*Churn*) en la empresa **Telecom X**. El proyecto se enfoca en transformar datos históricos en una herramienta predictiva capaz de identificar usuarios con alta probabilidad de abandono antes de que suceda.

El objetivo es proporcionar al departamento de retención una lista priorizada de clientes para ejecutar campañas de fidelización quirúrgicas, optimizando el presupuesto de marketing y aumentando el *Customer Lifetime Value* (CLV).

---

## Estructura del Proyecto
* `data/`: Datasets originales y procesados (saneamiento de nulos y codificación).
* `notebooks/`: Flujo completo desde el Análisis Exploratorio (EDA) hasta el Modelado.
* `src/`: Scripts de soporte para la limpieza de datos y funciones de evaluación.
* `reports/`: Matrices de confusión, curvas ROC y análisis de importancia de variables.

---

## Fase 1: Análisis Exploratorio de Datos (EDA)
Se identificaron patrones críticos que segmentan a los clientes en riesgo:
* **Factor Contractual:** Los contratos mes a mes tienen un índice de fuga del **42.71%**, actuando como el principal predictor de deserción.
* **Tecnología de Red:** Los usuarios de **Fibra Óptica** presentan una deserción del **41.89%**, lo que sugiere problemas de estabilidad de red o insatisfacción con el precio premium.
* **Fricción Financiera:** El pago por **Cheque Electrónico** está correlacionado con una tasa de abandono del **45.29%**, evidenciando la necesidad de migrar a pagos automáticos.



---

## Fase 2: Ingeniería de Características y Modelado
Se implementó un pipeline de procesamiento robusto para garantizar la estabilidad del modelo:

### Pipeline de Preparación
1. **Tratamiento de Desbalance (SMOTE):** Se aplicó sobremuestreo sintético en la clase minoritaria (Churn) para equilibrar el conjunto de entrenamiento (50/50).
2. **Estandarización:** Uso de `StandardScaler` para asegurar que las magnitudes de los cargos mensuales no sesguen los coeficientes.
3. **Encoding:** One-Hot Encoding para variables multicategóricas (Tipo de contrato, Método de pago).



### Evaluación y Métricas de Rendimiento
Se priorizó el **Recall** sobre la Exactitud (*Accuracy*), ya que el costo de ignorar a un cliente que se va es superior al costo de ofrecer un incentivo a un cliente fiel.

| Modelo | Exactitud | Precisión | Recall (Churn) | F1-Score |
| :--- | :--- | :--- | :--- | :--- |
| Regresión Logística | 77.1% | 0.51 | **0.79** | 0.62 |
| Random Forest | 76.7% | 0.55 | 0.59 | 0.57 |

**Decisión Técnica:** Se seleccionó la **Regresión Logística con balanceo** debido a su interpretabilidad (coeficientes) y su alto Recall de 0.79, capturando al 79% de los desertores reales.



---

## Análisis de Importancia y Factores de Riesgo
A través de los coeficientes del modelo, determinamos qué variables empujan al cliente hacia la salida:

1. **Antigüedad (Tenure):** El riesgo es crítico en los primeros 12 meses.
2. **Servicio de Fibra Óptica:** Actúa como un factor de riesgo inesperado que requiere auditoría técnica.
3. **Tipo de Contrato:** Los contratos a largo plazo (1-2 años) son los protectores más fuertes contra el churn.



---

## Recomendaciones Estratégicas
* **Intervención Temprana:** Campañas de "Bienvenida" intensivas durante el primer semestre de vida del cliente.
* **Migración de Pago:** Ofrecer bonos de datos o descuentos por cambiar de cheque electrónico a débito automático.
* **Fidelización de Alto Valor:** Auditoría de calidad de servicio para usuarios Premium/Fibra Óptica para asegurar que la percepción de valor justifique el costo.

---

## Tecnologías Utilizadas
* **Manipulación:** Pandas, NumPy
* **Modelado:** Scikit-learn, Imbalanced-learn (SMOTE)
* **Visualización:** Matplotlib, Seaborn, Plotly Express
* **Ingesta:** Requests API

---

## Instrucciones para Ejecución
1. Clonar el repositorio.
2. Instalar dependencias: `pip install -r requirements.txt`
3. Ejecutar el cuaderno principal en la carpeta `notebooks/`.

---
