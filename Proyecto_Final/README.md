# Reportes de vivienda NYC 311: Fugas de agua vs. Moho (2025)

- **Materia:** Tópicos de Big Data
- **Semestre:** Ago–Dic 2026
- **Profesora:** María Lizette López Muñoz
- **Integrantes:** María José Hernández Gutiérrez y María José Moreno López

## Descripción
Análisis de los reportes de fugas de agua y moho en viviendas de Nueva York durante 2025, a partir del sistema 311. El objetivo es identificar las áreas con mayor recurrencia de estos problemas.

**Pregunta:** ¿Qué áreas presentaron mayor recurrencia de problemas de moho y fugas durante 2025?

## Fuente de datos
[NYC Open Data, 311 Service Requests from 2020 to Present](https://data.cityofnewyork.us/Social-Services/311-Service-Requests-from-2020-to-Present/erm2-nwe9)

Periodo analizado: enero a diciembre de 2025.

## Arquitectura
```
CSV originales → stage (crudos) → clean (limpios) → datamart (resúmenes) → Tableau
```

## Contenido de esta carpeta
* `Proyecto_Final_Vivienda.ipynb`: notebook de Databricks con la ingesta, exploración, limpieza, integración y análisis con PySpark y SQL.
* `exports/`: tablas analíticas en CSV generadas en Databricks. Las gráficas de Tableau se construyeron a partir de ellas y las demás son análisis complementario.

## Dashboard en Tableau
[Ver dashboard en Tableau Public](https://public.tableau.com/app/profile/mar.a.moreno4215/viz/AnalisisdeReportesFugavsMoho/Dashboard1)

## Herramientas
Databricks (PySpark, SQL, Delta Lake y Unity Catalog) y Tableau Public.

## Resultados principales
* Se analizaron 88,770 reportes válidos: 54,734 de fugas (61.66%) y 34,036 de moho (38.34%).
* Brooklyn (27,319) y el Bronx (26,333) concentran más del 60% de los reportes.
* El código postal con más reportes es el 11226 (Brooklyn), con 3,044.
* 7 de los 10 códigos postales con más reportes están en el Bronx.
* Enero fue el mes con más reportes (9,238) y abril el de menos (6,372).
