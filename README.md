# Portafolio de Ciencia de Datos, Machine Learning y Actuaría — UNAM

<div align="center">

[![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![R](https://img.shields.io/badge/R-4.4+-276DC3?style=for-the-badge&logo=r&logoColor=white)](https://www.r-project.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-15%2F15%20Ejecutados-F37626?style=for-the-badge&logo=jupyter&logoColor=white)](https://jupyter.org/)
[![Google Colab](https://img.shields.io/badge/Google_Colab-Ready-F9AB00?style=for-the-badge&logo=googlecolab&logoColor=white)](https://colab.research.google.com/)
[![UNAM](https://img.shields.io/badge/UNAM-Facultad_de_Ciencias-002B49?style=for-the-badge)](https://www.fciencias.unam.mx/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg?style=for-the-badge)](LICENSE)

</div>

Colección integral de **15 notebooks ejecutados de principio a fin** (con todas sus gráficas, tablas métricas y salidas renderizadas) desarrollados durante la licenciatura en **Actuaría** en la **Facultad de Ciencias, UNAM** (*Fabián Alexis Bernabé Cruz — Promedio 9.50 / 10.0, Mención Honorífica*).

Abarca proyectos aplicados en **Riesgo Crediticio e IA Explicable (XAI)**, **Machine Learning y Ensambles Sensibles a Costos**, **Modelos Lineales Generalizados (GLM)**, **Aprendizaje No Supervisado y SVD**, **Finanzas Cuantitativas**, **Deep Learning (PyTorch)**, **Simulación Estocástica**, **Análisis Numérico** y **Algoritmos**. Todos los conjuntos de datos y recursos gráficos están respaldados localmente en `data/` y `assets/` para garantizar **100% reproducibilidad sin dependencias externas rotas ni credenciales expuestas**.

---

## Índice de Proyectos

| # | Proyecto / Notebook | Área de Estudio | Temas, Modelos y Resultados Clave | Reporte (PDF) | Abrir en Colab |
|---|---------------------|-----------------|-----------------------------------|:-------------:|:--------------:|
| **01** | [Modelos Lineales Aplicados (R)](01_Machine_Learning_Linear_Models.ipynb) | Estadística / ML | Regresión lineal múltiple, diagnósticos de residuales, Box-Cox, distancia de Cook y selección de variables en **R** (`car`, `MASS`, `lmtest`). | — | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/fabianalexisbernabecruz-code/portafolio-actuaria-unam/blob/main/01_Machine_Learning_Linear_Models.ipynb) |
| **02** | [Algoritmos — Ordenamientos](02_Algorithms_Sorting.ipynb) | Algoritmos | Implementación y benchmark empírico/asintótico de Bubble, Selection, Insertion, Merge y Quick Sort. | — | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/fabianalexisbernabecruz-code/portafolio-actuaria-unam/blob/main/02_Algorithms_Sorting.ipynb) |
| **03** | [Algoritmos — Búsquedas y Complejidad](03_Algorithms_Searching.ipynb) | Algoritmos | Búsqueda lineal, binaria iterativa/recursiva y análisis experimental de tiempos de ejecución. | — | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/fabianalexisbernabecruz-code/portafolio-actuaria-unam/blob/main/03_Algorithms_Searching.ipynb) |
| **04** | [Estructuras de Datos — Árboles y Diccionarios](04_Data_Structures_Trees_Dicts.ipynb) | Estructuras de Datos | Árboles binarios de búsqueda (BST), balanceo, tablas hash/diccionarios y análisis de frecuencias textuales. | — | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/fabianalexisbernabecruz-code/portafolio-actuaria-unam/blob/main/04_Data_Structures_Trees_Dicts.ipynb) |
| **05** | [Finanzas Cuantitativas — Renta Fija](05_Quantitative_Finance_Fixed_Income.ipynb) | Finanzas Cuantitativas | Curva cupón cero, bootstrapping, interpolación y valuación de **CETES, Bonos M y UDIBONOS** (duración modificada y convexidad). | — | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/fabianalexisbernabecruz-code/portafolio-actuaria-unam/blob/main/05_Quantitative_Finance_Fixed_Income.ipynb) |
| **06** | [Redes Neuronales — Predicción de Ventas y Volumen](06_Neural_Network_Sales_Prediction.ipynb) | Deep Learning | Perceptrón Multicapa (MLP) en **PyTorch**, normalización y optimización SGD sobre `VENTAS.csv` y series financieras (`TSLA.csv`). | — | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/fabianalexisbernabecruz-code/portafolio-actuaria-unam/blob/main/06_Neural_Network_Sales_Prediction.ipynb) |
| **07** | [Probabilidad — Cadenas de Markov](07_Markov_Chains_Simulation.ipynb) | Simulación Estocástica | Simulación Monte Carlo, matrices estocásticas, estados absorbentes y distribución estacionaria. | — | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/fabianalexisbernabecruz-code/portafolio-actuaria-unam/blob/main/07_Markov_Chains_Simulation.ipynb) |
| **08** | [Aprendizaje Supervisado — Incidentes Viales C5 CDMX](08_Statistical_Learning_Supervised.ipynb) | Estadística / ML | Pipeline completo Python + R sobre ~200k registros del C5 CDMX: EDA, imputación, Regresión Logística, Árboles, SVM, KNN (desde cero), MLP y calibración isotónica. | — | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/fabianalexisbernabecruz-code/portafolio-actuaria-unam/blob/main/08_Statistical_Learning_Supervised.ipynb) |
| **09** | [Probabilidad — Caminata Aleatoria](09_Random_Walk_Simulation.ipynb) | Probabilidad | Simulación de trayectorias estocásticas para caminatas aleatorias simples en $\mathbb{Z}$. | — | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/fabianalexisbernabecruz-code/portafolio-actuaria-unam/blob/main/09_Random_Walk_Simulation.ipynb) |
| **10** | [Modelos de Regresión — Financiamiento de Vivienda (SNIIV)](10_Statistical_Learning_Dataset3.ipynb) | Ciencia Actuarial / ML | Comparativa Python + R de **GLM Gamma (liga log)**, Árboles, SVR, KNN (desde cero) y MLP para severidad de créditos hipotecarios. | — | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/fabianalexisbernabecruz-code/portafolio-actuaria-unam/blob/main/10_Statistical_Learning_Dataset3.ipynb) |
| **11** | [Aprendizaje No Supervisado — Clustering y SVD (ENIGH 2022)](11_Unsupervised_Learning_Clustering.ipynb) | Aprendizaje No Supervisado | Segmentación de las 32 entidades (90,102 hogares INEGI): clustering jerárquico por $\lambda$-score, K-Means desde cero, mapa en GeoPandas, SVD y biplot PCA + validación en R. | [📄 Reporte PDF](investigacion/Unsupervised_Clustering_SVD_ENIGH_2022.pdf) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/fabianalexisbernabecruz-code/portafolio-actuaria-unam/blob/main/11_Unsupervised_Learning_Clustering.ipynb) |
| **12** | [Métodos de Ensamble y Boosting Sensibles a Costos](12_Ensemble_Methods_and_Boosting.ipynb) | Machine Learning / Riesgo | Random Forest, Gradient Boosting desde cero, XGBoost y Stacking en Python + R sobre Statlog German Credit, con matriz de costos asimétrica e índice de Youden. | — | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/fabianalexisbernabecruz-code/portafolio-actuaria-unam/blob/main/12_Ensemble_Methods_and_Boosting.ipynb) |
| **13** | [Riesgo Crediticio — Balanceo e Interpretabilidad (XAI)](13_Credit_Risk_Balancing_Interpretability.ipynb) | Riesgo Crediticio / XAI | Experimento factorial en **German Credit y HMEQ** ($12$ niveles $\times 3$ escenarios $\times B=10$): estabilidad de **SHAP y LIME** (CV y SRA) con XGBoost y Random Forest, y pruebas Shapiro-Wilk, Friedman y Nemenyi. | [📄 Artículo PDF](investigacion/Balancing_and_Interpretability_in_Credit_Risk.pdf) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/fabianalexisbernabecruz-code/portafolio-actuaria-unam/blob/main/13_Credit_Risk_Balancing_Interpretability.ipynb) |
| **14** | [Algoritmos de Ordenamiento y Búsqueda sobre TDA](14_Algorithms_Sorting_Searching_ADT.ipynb) | Ciencias de la Computación | Clase `Alumno` (TDA), ordenamiento MergeSort ($O(n \log n)$), extracción con expresiones regulares (*RegEx*) y búsqueda binaria recursiva. | — | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/fabianalexisbernabecruz-code/portafolio-actuaria-unam/blob/main/14_Algorithms_Sorting_Searching_ADT.ipynb) |
| **15** | [Análisis Numérico — Splines y Diferenciación](15_Numerical_Analysis_Project.ipynb) | Análisis Numérico | Interpolación mediante splines cúbicos y aproximación por diferencias finitas con aplicaciones financieras. | — | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/fabianalexisbernabecruz-code/portafolio-actuaria-unam/blob/main/15_Numerical_Analysis_Project.ipynb) |

---

## Reportes de Investigación Académica (`investigacion/`)

| Documento (PDF) | Área | Resumen Metodológico | Notebook |
|:----------------|:-----|:---------------------|:--------:|
| [📄 **Balancing and Interpretability in Credit Risk**](investigacion/Balancing_and_Interpretability_in_Credit_Risk.pdf) | Riesgo Crediticio / XAI | Impacto del remuestreo aleatorio (RUS, ROS) sobre la estabilidad local de SHAP y LIME (CV y SRA) con XGBoost y Random Forest en German Credit y HMEQ. | [Notebook 13](13_Credit_Risk_Balancing_Interpretability.ipynb) |
| [📄 **Clustering Jerárquico y SVD sobre Perfiles Socioeconómicos (ENIGH 2022)**](investigacion/Unsupervised_Clustering_SVD_ENIGH_2022.pdf) | Aprendizaje No Supervisado | Regionalización actuarial de México a partir de 90,102 hogares (ENIGH 2022), selección multiobjetivo por $\lambda$-score, K-Means desde cero y compresión SVD. | [Notebook 11](11_Unsupervised_Learning_Clustering.ipynb) |

> Consulta el detalle metodológico en [`investigacion/README.md`](investigacion/README.md).

---

## Estructura del Repositorio

```text
portafolio-actuaria-unam/
├── assets/                                         # Imágenes embebidas en notebooks
├── data/                                           # Respaldos locales reproducibles de todos los datasets
│   ├── CETES.csv, MBONOS.csv, UDIBONOS.csv         # Curvas de renta fija (NB 05)
│   ├── VENTAS.csv, TSLA.csv                        # Ventas y series bursátiles (NB 06)
│   ├── fotbal.sav, gasoline.sav, greens.csv        # Datasets de modelos lineales en R (NB 01)
│   ├── inViales_2022_2024_sample.csv.gz            # Muestra estratificada 200k incidentes C5 CDMX (NB 08)
│   ├── sniiv_financiamiento.csv.gz                 # Financiamiento de vivienda SNIIV (NB 10)
│   ├── enigh2022_ns_concentradohogar_csv.zip       # Microdatos ENIGH 2022 INEGI (NB 11)
│   ├── states.geojson                              # Geometría de entidades de México (NB 11)
│   ├── german.data, dataset_31_credit-g.csv        # Statlog German Credit (NB 12)
│   ├── german_credit_data.csv, hmeq.csv            # German Credit y Home Equity (NB 13)
│   └── inteligencia.txt, ManejodeDatos9180.txt     # Textos para TDA, RegEx y búsquedas (NB 04, 14)
├── investigacion/                                  # Reportes formales en PDF + índice
├── 01_Machine_Learning_Linear_Models.ipynb
├── ...
├── 15_Numerical_Analysis_Project.ipynb
├── requirements.txt                                # Dependencias Python y guía de paquetes R
└── README.md
```

---

## Ejecución y Reproducibilidad

Todos los notebooks ya contienen sus **salidas completas renderizadas** (tablas, métricas y gráficas) para revisión directa en GitHub, y cargan sus datos automáticamente desde `data/` (con respaldo hacia la rama `main` en GitHub cuando se abren en Google Colab).

### Ejecución Local (Python + R)

1. **Entorno Python:**
```bash
git clone https://github.com/fabianalexisbernabecruz-code/portafolio-actuaria-unam.git
cd portafolio-actuaria-unam

python -m venv .venv
# Linux / macOS: source .venv/bin/activate
# Windows:       .venv\Scripts\activate

pip install -r requirements.txt
```

2. **Soporte para R (`NB 01` con kernel `ir` y `NB 08, 10, 11, 12` vía `rpy2` o bridge `Rscript`):**
```r
install.packages(c(
  "IRkernel", "car", "ggplot2", "haven", "lmtest", "MASS", "readr",
  "class", "e1071", "nnet", "rpart", "rpart.plot", "FNN",
  "randomForest", "pROC", "xgboost", "cluster", "mclust"
), repos = "https://cloud.r-project.org")
IRkernel::installspec(user = TRUE)
```

3. **Abrir Jupyter Lab:**
```bash
jupyter lab
```

> **Nota sobre seguridad:** El notebook `06_Neural_Network_Sales_Prediction.ipynb` lee de forma predeterminada `data/VENTAS.csv` y solo utiliza MySQL si el usuario define explícitamente las variables de entorno `MYSQL_HOST`, `MYSQL_USER`, `MYSQL_PASSWORD` y `MYSQL_DATABASE`.

---

*Desarrollado por **Fabián Alexis Bernabé Cruz** — Actuaría, Facultad de Ciencias, UNAM.*
