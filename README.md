# Detección Temprana de Alzheimer mediante Clasificación Supervisada e Ingeniería de Características

Este proyecto desarrolla un flujo completo de **Machine Learning para Clasificación Binaria** utilizando el dataset `alzheimers_disease_dataset.csv`. El objetivo clínico es modelar el deterioro cognitivo y funcional para predecir la presencia o ausencia de la enfermedad de Alzheimer a partir de factores demográficos, genéticos, de estilo de vida y métricas clínicas de pacientes mayores.

## Stack Tecnológico & Técnicas
* **Lenguaje:** Python (Jupyter Notebook `.ipynb`).
* **Librerías Clave:** `scikit-learn`, `pandas`, `numpy`, `matplotlib`, `seaborn`.
* **Ingeniería de Características (Feature Engineering):** Creación de variables sintéticas que combinan factores de riesgo clínicos y hábitos de vida para potenciar la capacidad predictiva.
* **Modelos de Clasificación Evaluados:**
  * Regresión Logística
  * Árboles de Decisión (Optimizados mediante ajuste de hiperparámetros)
  * Redes Neuronales Artificiales (ANN)
* **Reducción Dimensional y Exploración Visual:** Proyecciones 3D con **PCA** y **UMAP** para el análisis de viabilidad de técnicas de clustering.

---

##  Aspectos Clave y Conclusiones del Análisis

###  1. Ingeniería de Características e Interpretabilidad
* Se diseñaron e implementaron nuevas *features* sintéticas combinando variables biomédicas tradicionales. Aunque el modelo final basado en Árboles de Decisión se apoyó fuertemente en variables clínicas dominantes individuales (como MMSE o ADL), la introducción de estas nuevas características demostró mejoras consistentes en las métricas de rendimiento del resto de clasificadores.

###  2. Evaluación de Reducción Dimensional (PCA vs. UMAP)
* Se exploró la estructura geométrica de los datos mediante proyecciones tridimensionales utilizando **PCA** y **UMAP 3D**. El análisis visual reveló una alta superposición en el espacio latente entre pacientes sanos y diagnosticados, determinando de manera justificada que los algoritmos de clustering no aportaban valor predictivo adicional debido a la naturaleza intrínseca del dataset.

###  3. Comparativa de Modelos: Simplicidad vs. Complejidad
* **Árbol de Decisión Optimizado:** Resultó ser la estrategia más exitosa, maximizando el rendimiento general gracias a su capacidad natural para segmentar variables clínicas críticas no lineales de manera interpretable.
* **Redes Neuronales (ANN):** Se evaluaron arquitecturas de Deep Learning; sin embargo, debido a las restricciones de tamaño de la muestra y el desbalance de clases, su rendimiento no superó significativamente a los enfoques más simples, justificando la selección del Árbol de Decisión bajo criterios de eficiencia computacional e interpretabilidad clínica.
