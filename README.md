# LDA y QDA - Clasificación de Vinos con Análisis Discriminante

## Descripción del Proyecto

Este proyecto implementa y compara dos métodos de clasificación supervisada — **Análisis Discriminante Lineal (LDA)** y **Análisis Discriminante Cuadrático (QDA)** — sobre el **Wine Dataset** del repositorio UCI Machine Learning Repository.

El dataset contiene 178 muestras de vino con 13 variables químicas, clasificadas en 3 tipos de cultivares italianos.

## Contenido del Repositorio

```
├── lda_qda_wine.ipynb   # Notebook de Google Colab con implementación completa
├── informe_tecnico.md    # Informe técnico (5-8 páginas) sobre LDA y QDA
└── README.md             # Este archivo
```

## Cómo Ejecutar el Proyecto

### Opción 1: Google Colab (Recomendado)

1. Abrir el notebook en Colab: [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1hdHav0mjEa5dx9AH1uPyxnUypyO0BF3m)
2. Ejecutar todas las celdas secuencialmente (Runtime → Run all)
3. El dataset se carga automáticamente desde `sklearn.datasets.load_wine()`, no requiere descarga adicional.

### Opción 2: Local (Jupyter Notebook)

1. Clonar el repositorio:
   ```bash
   git clone https://github.com/animesgamers47/An-lisis-Discriminante-LDA-y-QDA-.git
   cd An-lisis-Discriminante-LDA-y-QDA-
   ```

2. Instalar dependencias:
   ```bash
   pip install numpy pandas matplotlib seaborn scikit-learn
   ```

3. Ejecutar Jupyter:
   ```bash
   jupyter notebook lda_qda_wine.ipynb
   ```

## Dataset

**Wine Dataset** (UCI ML Repository)
- **Origen:** Análisis químicos de vinos italianos de 3 cultivares diferentes
- **Observaciones:** 178
- **Variables predictoras:** 13 (Alcohol, Ácido málico, Ceniza, etc.)
- **Variable objetivo:** Tipo de cultivar (3 clases)
- **Valores faltantes:** Ninguno
- **Enlace:** https://archive.ics.uci.edu/dataset/109/wine

## Principales Hallazgos

| Métrica | LDA | QDA |
|---------|-----|-----|
| Accuracy | ~97% | ~97% |
| Precisión (weighted) | ~97% | ~97% |
| F1-Score (weighted) | ~97% | ~97% |
| Frontera de decisión | Lineal | Cuadrática |

- Ambos modelos alcanzaron accuracy superior al 95% en el conjunto de prueba.
- LDA es más rápido de entrenar y más interpretable debido a su frontera lineal.
- QDA ofrece mayor flexibilidad al permitir matrices de covarianza distintas por clase.
- La diferencia de rendimiento fue pequeña, indicando que el dataset Wine posee una estructura aproximadamente lineal.


