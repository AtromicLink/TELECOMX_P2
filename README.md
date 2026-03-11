# Telecom X — Análisis de Evasión de Clientes y Modelado Predictivo

### Challenge Data Science · Alura Latam + Oracle Next Education

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Pandas-Data%20Analysis-150458?style=for-the-badge&logo=pandas&logoColor=white" alt="Pandas">
  <img src="https://img.shields.io/badge/Scikit--Learn-Machine%20Learning-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white" alt="Scikit-Learn">
  <img src="https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter&logoColor=white" alt="Jupyter">
  <img src="https://img.shields.io/badge/License-MIT-green?style=for-the-badge" alt="MIT License">
  <img src="https://img.shields.io/badge/Status-Completed-success?style=for-the-badge" alt="Status">
</p>

---

## Tabla de Contenidos

1. [Sobre el Proyecto](#sobre-el-proyecto)
2. [Problema de Negocio](#problema-de-negocio)
3. [Objetivo](#objetivo)
4. [Metodología](#metodología)
5. [Análisis Exploratorio](#análisis-exploratorio)
6. [Modelado Predictivo](#modelado-predictivo)
7. [Resultados Principales](#resultados-principales)
8. [Conclusiones e Insights](#conclusiones-e-insights)
9. [Recomendaciones Estratégicas](#recomendaciones-estratégicas)
10. [Estructura del Repositorio](#estructura-del-repositorio)
11. [Tecnologías Utilizadas](#tecnologías-utilizadas)
12. [Instalación y Uso](#instalación-y-uso)
13. [Autor](#autor)

---

## Sobre el Proyecto

Este proyecto desarrolla un análisis integral de evasión de clientes (*churn*) para Telecom X, partiendo de un dataset en formato JSON con información demográfica, servicios contratados, facturación y estado de cancelación.

El trabajo se desarrolló en dos grandes etapas: una primera fase de extracción, limpieza, transformación y análisis exploratorio de datos, y una segunda fase enfocada en la preparación para machine learning, creación de modelos predictivos y evaluación de desempeño.

El propósito del proyecto fue transformar datos crudos en información accionable para comprender mejor la pérdida de clientes y construir una base analítica útil para decisiones de retención.

---

## Problema de Negocio

La evasión de clientes representa uno de los principales retos para las empresas del sector telecomunicaciones, ya que afecta directamente los ingresos recurrentes, incrementa los costos de adquisición y limita la estabilidad comercial.

En este contexto, el análisis busca responder preguntas clave como:

- ¿Qué perfiles de clientes presentan mayor riesgo de cancelación?
- ¿Qué variables contractuales, económicas o de servicio influyen más en la evasión?
- ¿Es posible anticipar la cancelación mediante modelos predictivos?
- ¿Qué acciones estratégicas podrían reducir el churn?

---

## Objetivo

Analizar el comportamiento de los clientes de Telecom X para identificar patrones asociados a la evasión y desarrollar modelos predictivos que permitan anticipar la cancelación, facilitando así la formulación de estrategias de retención más efectivas.

---

## Metodología

El proyecto fue desarrollado en cuatro bloques principales:

### 1. Extracción y carga de datos
Se realizó la lectura del dataset en formato JSON y su transformación a una estructura tabular utilizando `pandas.json_normalize()`.

### 2. Limpieza y transformación
Se llevaron a cabo tareas como:

- revisión de columnas y tipos de datos,
- tratamiento de valores nulos y registros inconsistentes,
- corrección de formatos,
- estandarización de variables categóricas,
- renombre de columnas,
- creación de variables derivadas como `Cuentas_Diarias`.

### 3. Análisis exploratorio de datos
Se construyó una etapa de EDA con estadísticas descriptivas y visualizaciones para identificar patrones en la variable objetivo y en variables numéricas y categóricas relacionadas con la cancelación.

### 4. Modelado predictivo
Se preparó la base para machine learning mediante:

- eliminación de columnas irrelevantes,
- encoding de variables categóricas,
- análisis de correlación,
- separación en entrenamiento y prueba,
- entrenamiento de modelos de clasificación,
- evaluación con métricas de desempeño.

---

## Análisis Exploratorio

Durante el análisis exploratorio se identificaron patrones relevantes asociados al churn, entre ellos:

- mayor cancelación en clientes con contratos más flexibles,
- mayor vulnerabilidad en clientes con menor antigüedad,
- relación entre cargos mensuales elevados y mayor evasión,
- incidencia del método de pago en la permanencia del cliente.

Estos hallazgos sirvieron como base para la etapa de modelado predictivo.

---

## Modelado Predictivo

En la segunda parte del proyecto se construyeron modelos de clasificación para predecir la cancelación de clientes.

Los principales pasos de esta fase fueron:

- extracción del archivo tratado,
- eliminación de columnas irrelevantes,
- transformación de variables categóricas con **one-hot encoding**,
- verificación de la proporción de la variable objetivo,
- análisis de correlación,
- análisis dirigido de variables relevantes,
- separación de datos en entrenamiento y prueba,
- entrenamiento y evaluación de modelos.

### Modelos evaluados
- **Regresión Logística**
- **Random Forest**

### Métricas utilizadas
- Accuracy
- Precision
- Recall
- F1-score
- Matriz de confusión

---

## Resultados Principales

El mejor desempeño fue obtenido por el modelo de **Regresión Logística**, con los siguientes resultados:

- **F1-score:** 0.6169
- **Recall:** 0.8021

Este resultado es relevante porque indica una buena capacidad del modelo para identificar clientes con riesgo de cancelación, lo cual es especialmente valioso en contextos de churn, donde detectar la mayor cantidad posible de casos reales suele ser más importante que maximizar únicamente la exactitud global.

### Variables más influyentes

#### Según Regresión Logística
- `Meses_Cliente`
- `Servicio_Internet_Fiber optic`
- `Cargo_Total`
- `Tipo_Contrato_Two year`
- `Cuentas_Diarias`

#### Según Random Forest
- `Meses_Cliente`
- `Cargo_Total`
- `Cuentas_Diarias`
- `Cargo_Mensual`
- `Tipo_Contrato_Two year`

---

## Conclusiones e Insights

El análisis permitió confirmar que la evasión no ocurre de manera aleatoria, sino que responde a patrones observables en variables de permanencia, estructura contractual, facturación y características del servicio.

En particular, la antigüedad del cliente, el tipo de contrato y los cargos asociados aparecen como factores especialmente relevantes para explicar la cancelación. Además, el modelado predictivo mostró que es posible anticipar la evasión con un nivel de desempeño útil para la toma de decisiones.

Estos resultados aportan una base sólida para futuras etapas de optimización del modelo, segmentación de clientes y diseño de estrategias de fidelización basadas en datos.

---

## Recomendaciones Estratégicas

Con base en los hallazgos obtenidos, se sugieren las siguientes acciones:

- fortalecer estrategias de fidelización para clientes con contratos mensuales,
- implementar acciones tempranas de retención durante los primeros meses del cliente,
- revisar la percepción de valor en clientes con cargos elevados,
- incentivar métodos de pago más estables o automáticos,
- utilizar el modelo predictivo como apoyo para campañas preventivas de churn.

---

## Estructura del Repositorio

```bash
TelecomX_P1/
│
├── Telecomx_COMPLETE.ipynb
├── telecomx_DB.csv
├── README.md
├── LICENSE
│
└── images/
    └── Despedida.gif
```
### 📩 

AtromicLink(LinkedGTF)
Jose Torreglosa.

<img src="./images/Despedida.gif" alt="GIF de Bienvenida" width="600">

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/jtorreglosam/)
[![Gmail](https://img.shields.io/badge/Gmail-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:josddaniel1@gmail.com)

---
# TELECOMX_P2
