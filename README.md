# Análisis de Áreas Protegidas Terrestres y Marinas en Europa (2011–2023)

## Objetivo del Proyecto
Este proyecto analiza la evolución y distribución de las áreas protegidas terrestres (**TPA**) y marinas (**MPA**) en 27 países europeos y el agregado de la Unión Europea (`EU27_2020`) durante el periodo **2011–2023**. El análisis ofrece una visión clara tanto en superficie absoluta (`KM2`) como en proporción territorial (`PC`), apoyando el seguimiento de metas ambientales, la evaluación de políticas de conservación y la detección de brechas de cobertura entre países.

---

## Fuente de Datos
* **Dataset:** `estat_env_bio4.tsv` (Áreas protegidas terrestres y marinas)
* **Proveedor:** Eurostat
* **Enlace a la fuente original:** (https://ec.europa.eu/eurostat/databrowser/view/env_bio4/default/table)

---

## Metodología y Limpieza de Datos (ETL)
El archivo original presentaba una estructura típica de intercambio estadístico en formato ancho (*wide*) con metadatos agrupados y marcas de calidad textuales. Para prepararlo para el análisis se realizó el siguiente flujo reproducible en Python (`pandas`):

1. **Separación de dimensiones:** se dividió la columna compuesta `freq,unit,areaprot,geo\TIME_PERIOD` en cuatro variables independientes (`freq`, `unit`, `areaprot`, `geo`).
2. **Reestructuración (*Tidy Data*):** se transformaron las columnas de años (`2011`–`2023`) a formato largo mediante `melt`, generando una tabla limpia de **1,456 registros** y **7 columnas**.
3. **Gestión de valores nulos y flags:** 
   * Se creó una columna booleana (`has_break`) para conservar la advertencia de ruptura metodológica en la serie (`b`, detectada en 46 observaciones) sin descartar el dato numérico.
   * Los símbolos de datos no disponibles (`:` y `: m`, 452 observaciones) se convirtieron a `NaN` sin imputación artificial para preservar la integridad estadística.
4. **Segmentación de métricas:** se mantuvieron estrictamente separadas las unidades de superficie (`KM2`) y porcentaje (`PC`) durante todas las agregaciones y rankings.

---

## Principales Resultados

![Resumen de áreas protegidas en Europa](figures/resumen_areas_protegidas.png)

* **Tendencia en la Unión Europea (`EU27_2020`):** La cobertura terrestre protegida (`TPA`) mantuvo un crecimiento constante, pasando del **24.6%** (`1,016,136 KM2`) en 2011 al **26.4%** (`1,089,885 KM2`) en 2023. Por su parte, las áreas marinas (`MPA`) muestran un avance notable en los registros disponibles, subiendo del **4.2%** (`216,972 KM2`) en 2012 al **13.7%** (`689,211 KM2`) en 2023.
* **Proporción (`PC`) vs. Extensión (`KM2`) en 2023:** 
  * En **porcentaje de territorio terrestre protegido**, lideran países como **Bulgaria** (`44.2%`), **Eslovenia** (`40.5%`) y **Polonia** (`39.6%`).
  * En **superficie absoluta**, destacan países de mayor extensión geográfica como **Francia** (`155,092 KM2`), **España** (`142,166 KM2`) y **Alemania** (`139,798 KM2`) en áreas terrestres, mientras que **España** (`196,632 KM2`) y **Francia** (`168,961 KM2`) encabezan la protección marina en kilómetros cuadrados.

---

## Estructura del Repositorio

```text
eu-protected-areas-analysis/
├── data/
│   ├── raw/
│   │   └── estat_env_bio4.tsv          # Dataset original sin modificar
│   └── processed/
│       └── estat_env_bio4_clean.csv    # Dataset limpio en formato largo
├── figures/
│   └── resumen_areas_protegidas.png    # Visualización principal exportada
├── notebooks/
│   └── 01_analisis_areas_protegidas.ipynb # Código completo de exploración, limpieza y gráficos
└── README.md                           # Documentación ejecutiva del proyecto