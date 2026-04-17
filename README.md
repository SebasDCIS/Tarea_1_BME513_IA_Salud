# Tarea 1 - Electivo IA Salud UV

Este repositorio contiene el desarrollo de la Tarea 1 del curso, enfocada en la implementación y evaluación de modelos de regresión logística para la clasificación de pacientes en un entorno clínico simulado.

---

## Objetivo

El objetivo del trabajo es clasificar pacientes en tres categorías:

- **Sano (0)**
- **Riesgo (1)**
- **Isquemia Crítica (2)**

considerando condiciones reales del entorno médico como:

- desbalance de clases
- costos asimétricos de error
- necesidad de interpretabilidad del modelo

---

## Metodología

### 1. Generación de dataset sintético
Se construyó un dataset con variables clínicas relevantes:

- Troponina_T
- Presion_Arterial
- Fibrilacion_V
- Diabetes
- Tipo_Dolor (One-Hot Encoding)
- Edad

---

### 2. Implementación de modelos

Se implementaron modelos desde cero (from scratch):

- RegLog (sin regularización)
- RegLog-L1 (Lasso)
- RegLog-L2 (Ridge)
- RegLog-L1-L2 (Elastic Net)

Además, se compararon con implementaciones de referencia usando `scikit-learn`.

---

### 3. Evaluación de desempeño

Se utilizaron métricas adecuadas para un contexto clínico:

- Accuracy
- Balanced Accuracy
- Recall por clase
- F1-score ponderado
- Función de costo asimétrica

---

### 4. Análisis de sensibilidad

Se evaluó la robustez del modelo frente a:

- variaciones en el volumen de datos
- distintos niveles de solapamiento entre clases

---

### 5. Mejora del modelo

Se incorporaron técnicas avanzadas:

- **Class Weighting**
- **Cost-Sensitive Learning**

---

### 6. Interpretabilidad

Se analizó la importancia de atributos mediante regularización L1, destacando:

- Troponina_T como variable dominante
- descarte de variables redundantes
- análisis adicional de Fibrilación Ventricular

---

## Resultados principales    

- El modelo **RegLog-L1-L2-CostSensitive** obtuvo el mejor desempeño clínico  
- Se logró **Recall = 1.0 en Isquemia Crítica**  
- Se minimizó el costo total de errores clínicos  
- El modelo demostró robustez frente a distintos escenarios  

## Estructura del repositorio

```
tarea1-modelos-lineales-clinicos/
│
├── README.md
├── IA_Tarea_1_Sebastian_Inostroza.ipynb
├── INFORME Tarea 1 IA Sebastian Inostroza.pdf
│
├── Figuras/
│   ├── 01_distribucion_clases.png
│   ├── 02_scatter_troponina_presion.png
│   ├── ...
│
└── Tablas/
    ├── tabla_modelos.csv
    ├── tabla_algoritmo4.csv
    ├── ...
```

---

## Reproducibilidad

El dataset es completamente sintético y se genera dentro del notebook.  
No se requieren archivos externos.

---

## Uso de Inteligencia Artificial

Se utilizó ChatGPT como herramienta de apoyo para:

- orientación en el desarrollo del código  
- explicación de conceptos  
- organización del análisis  
- redacción del informe  

El desarrollo, ejecución, validación del código y la interpretación final fueron realizados por el autor.

---

## Autor

**Sebastián Inostroza Hurtado**  
Asignatura: Electivo IA en Salud  

