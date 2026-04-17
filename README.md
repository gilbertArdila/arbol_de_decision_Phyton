# 📂 Predicción de Clientes de Alto Valor (High-Value Customers)

Este proyecto utiliza **Árboles de Decisión** para clasificar clientes de alto valor basándose en métricas de comportamiento y navegación. El enfoque principal fue la **ingeniería de variables** y el **balanceo de clases** para tratar de extraer señal en un dataset con alto solapamiento.

## 🚀 Resumen del Desafío
El objetivo es identificar a la "Clase 1" (clientes de alto valor). El proyecto enfrenta dos retos clásicos de Ciencia de Datos:
1. **Desbalance de clases:** Proporción 80/20.
2. **Distribuciones Espejo:** Los clientes de alto valor tienen comportamientos casi idénticos a los clientes promedio en las métricas base.

## 🛠️ Tecnologías y Librerías
* **Python 3.x**
* **Pandas / NumPy:** Procesamiento de datos.
* **Scikit-Learn:** Modelado y métricas.
* **Matplotlib / Seaborn:** Visualización de datos.

## 📈 Pipeline del Proyecto

### 1. Limpieza de Datos (Data Cleaning)
* **Corrección de Negativos:** Se normalizaron valores imposibles en `avg_session_time`.
* **Capping de Outliers:** Tratamiento de valores atípicos al percentil 99 para evitar ruido en las particiones del árbol.

### 2. Ingeniería de Variables (Feature Engineering)
Se crearon nuevas dimensiones para potenciar la capacidad predictiva del modelo:
* `customer_tenure_days`: Antigüedad real del cliente.
* `engagement_score`: Producto del tiempo de sesión por páginas visitadas.
* `purchase_intensity`: Relación de compras mensuales sobre la antigüedad total.

### 3. Modelado y Balanceo
* **Estrategia:** Se aplicó **Under-sampling** sobre el conjunto de entrenamiento para equilibrar la balanza a 50/50.
* **Algoritmo:** `DecisionTreeClassifier` con poda (`max_depth=7`) para asegurar reglas generalizables.
* **Evaluación:** Se validó con el conjunto de datos original (desbalanceado) para obtener métricas reales de negocio.

## 📊 Resultados y Análisis de Importancia
A pesar de la complejidad del dataset, las variables creadas fueron las más relevantes para el modelo:


| Variable | Importancia |
| :--- | :--- |
| `customer_tenure_days` | **25.1%** |
| `avg_session_time` | **23.9%** |
| `engagement_score` | **14.6%** |
| `purchase_intensity` | **13.0%** |

**Conclusión técnica:** La precisión del 20% en la Clase 1 confirma que el valor del cliente no está determinado únicamente por la actividad capturada. El modelo fue capaz de identificar los predictores más fuertes, pero el solapamiento en los datos sugiere la necesidad de nuevas fuentes de información (ej. datos transaccionales o demográficos).

## 📁 Estructura del Repositorio
* `analisis_proyecto.ipynb`: Notebook con el flujo completo de EDA y Modelado.
* `data/`: (Opcional) Carpeta para el dataset.
* `README.md`: Descripción del proyecto.

---
**Desarrollado como proyecto de Análisis Predictivo.**
