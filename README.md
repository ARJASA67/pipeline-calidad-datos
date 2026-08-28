# Pipelines de calidad y preprocesamiento de datos

Cuatro pipelines de limpieza y preparación sobre datasets con problemas distintos: valores
faltantes, variables categóricas de alta cardinalidad, distribuciones sesgadas y un millón de
registros. Cada uno documenta las decisiones tomadas y por qué.

---

## Los cuatro casos

### 1. Exploración inicial — Anime y seguros

Perfilado de dos datasets con perfiles opuestos: uno con muchas categóricas y texto libre
(`anime-dataset-2023`), otro numérico y limpio (`insurance`). Sirve como línea base para comparar
cuánto trabajo requiere cada tipo de dato.

### 2. Rotación de clientes en telecomunicaciones — Telco Churn

**7,043 registros, 21 columnas.**

El caso clásico de churn con una trampa conocida: `TotalCharges` viene como texto y contiene
cadenas vacías para clientes con antigüedad cero. Detección de nulos disfrazados, codificación de
variables categóricas y tratamiento del desbalance de clases.

### 3. Regresión de precios de vehículos usados — Craigslist

**Resultado: R² de 0.5913 sobre log-precio, MAE de 5,907.82 USD.**

Pipeline completo sobre el dataset de vehículos de Craigslist: transformación logarítmica del
objetivo (los precios tienen una cola derecha muy larga), codificación de marca y modelo,
descomposición de variables compuestas y escalamiento.

El R² de 0.59 no es alto, y eso es informativo: el precio de un auto usado depende de factores que
el dataset no captura — estado real de la carrocería, historial de mantenimiento, urgencia del
vendedor. Un modelo que explicara el 95% de la varianza aquí sería sospechoso de fuga de datos.

La salida del pipeline (`X_preprocesado.csv`, `y_objetivo.csv`) queda lista para alimentar
cualquier regresor.

### 4. Patrones de uso de redes sociales — 1 millón de registros

**1,000,000 filas x 12 columnas.**

Análisis a escala con ANOVA para contrastar variables numéricas entre grupos categóricos. Con un
millón de observaciones aparece un fenómeno que vale la pena discutir: **casi todo sale
estadísticamente significativo**.

Ejemplos de los hallazgos con p < 0.05:

| Comparación | p-valor | Diferencia real |
|---|---|---|
| `daily_usage_hours` según `num_platforms_used` | 0.035 | mediana 3.51 vs 3.50 h |
| `mental_health_score` según `num_platforms_used` | 0.022 | mediana 7.20 vs 7.19 |
| `screen_time_before_sleep` según `num_platforms_used` | 0.030 | mediana 40.13 vs 39.89 min |

Las tres diferencias son significativas y **prácticamente irrelevantes**: una décima de hora, una
centésima de punto, un cuarto de minuto. El notebook usa esto para separar significancia
estadística de tamaño de efecto — con n grande, el p-valor deja de ser un criterio útil por sí solo.

En contraste, `addiction_level` sí muestra un estadístico F de 1,919,826 sobre
`daily_usage_hours`: un efecto de magnitud completamente distinta.

---

## Stack

Pandas · NumPy · scikit-learn · SciPy · Matplotlib · Seaborn · Plotly

---

## Reproducirlo

```bash
pip install -r requirements.txt
jupyter lab
```

Los datasets grandes no están incluidos porque superan el límite de 100 MB de GitHub.
Descárgalos y colócalos en `data/`:

| Dataset | Fuente |
|---|---|
| Telco Customer Churn | kaggle.com/datasets/blastchar/telco-customer-churn |
| Used Cars (Craigslist) | kaggle.com/datasets/austinreese/craigslist-carstrucks-data |
| Anime Dataset 2023 | kaggle.com/datasets/dbdmobile/myanimelist-dataset |
| Gen Z Social Media Usage | Kaggle |

---

Prácticas desarrolladas para la asignatura de Calidad y Preprocesamiento de Datos, Licenciatura en
Ciencia de Datos, UNAM FES Acatlán. Autor: Arturo Jaramillo Salmerón.
