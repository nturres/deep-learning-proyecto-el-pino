# 🏥 Predicción de Severidad Hospitalaria mediante Deep Learning

Este proyecto desarrolla un modelo de **Redes Neuronales Artificiales** para clasificar la severidad de los pacientes (**Leve, Moderada, Severa**) basándose en sus diagnósticos (**CIE-10**), procedimientos y datos demográficos.  
El objetivo es apoyar la **gestión clínica** y la **asignación eficiente de recursos hospitalarios (GRD)**.

---

## 📋 Descripción del Proyecto

El sistema procesa datos clínicos estructurados para predecir el nivel de complejidad del paciente.  
Se utilizan técnicas avanzadas de *Machine Learning* y *Deep Learning* orientadas al dominio sanitario:

- **Embeddings**: Representación vectorial de diagnósticos y procedimientos (códigos categóricos de alta dimensionalidad).
- **Oversampling**: Balanceo de clases minoritarias (casos Moderados y Severos).
- **Deep Learning**: Arquitectura multicapa con entradas mixtas (variables numéricas y categóricas).

---

## 🛠️ Tecnologías Utilizadas

- **Lenguaje:** Python 3.x
- **Modelado:** TensorFlow / Keras
- **Procesamiento de Datos:** Pandas, NumPy
- **Preprocesamiento:** Scikit-learn, Imbalanced-learn (Random Oversampling)
- **Visualización:** Matplotlib, Seaborn

---

## 📂 Estructura del Proyecto

```text
├── proyectos/
│   └── el_pino/
│       └── el_pino.ipynb   # Notebook principal de análisis y modelado
├── requirements.txt
└── README.md
