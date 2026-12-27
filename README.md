# Pipeline ETL End-to-End y Análisis Macroeconómico de Inventarios

**Integración de datos en la nube con Hevo Data, almacenamiento en Neon (PostgreSQL) y visualización ejecutiva en Power BI**

Proyecto técnico desarrollado en el marco del programa **Odisea Data (BI y Big Data)**. El sistema automatiza la extracción desde fuentes relacionales SQL, ejecuta transformaciones en flujo y consolida los datos en un entorno cloud para analizar la evolución de los inventarios comerciales y su relación con el crecimiento del PIB en España.

![Dashboard Reto 7](https://github.com/efri1610-rgb/reto-7-etl-hevo-neon-powerbi/raw/main/assets/dashboard%20reto%207.png)

### Resumen Ejecutivo y Alcance

* **Cobertura temporal:** Serie histórica mensual de 14 años comprendida entre enero de 2013 y septiembre de 2026.
* **Segmentación sectorial:** Análisis estructurado por códigos CNAE (Total Comercio `G`, Venta y reparación de vehículos `G45`, Comercio al por mayor `G46` y Comercio al por menor `G47`).
* **Arquitectura automatizada:** Orquestación de 3 pipelines activos en paralelo con validación de esquemas e integridad referencial previa al consumo analítico.

### Metodología de Ingeniería y Negocio

1. **Extracción y Orquestación (Hevo Data):** Configuración de conectores sobre bases de datos SQL y ejecución sincronizada de tres flujos de ingesta para centralizar los indicadores sectoriales y macroeconómicos.
2. **Transformación y Limpieza en Flujo:** Depuración de registros crudos, estandarización de formatos numéricos y aplicación de lógica de negocio para ponderar el peso de cada sector sobre el Producto Interior Bruto (`indice_ponderado_pib`) y categorizar el nivel de existencias (`clasificacion_inventario`).
3. **Almacenamiento Cloud (Neon):** Carga estructurada y verificación de tablas finales en PostgreSQL serverless, asegurando disponibilidad y consistencia para herramientas de Business Intelligence.
4. **Modelado Analítico y Visualización (Power BI):** Diseño de un cuadro de mando interactivo mediante Power Query y medidas DAX para evaluar estacionalidad, rotación esperada y comportamiento del stock ante ciclos económicos.

### Hallazgos y Evaluación de Datos

* **Tendencia de Inventarios:** Crecimiento sostenido del índice general de stocks a partir de 2022, alcanzando máximos históricos en el tercer trimestre de 2026 impulsado principalmente por el sector automotriz (`G45`) y mayorista (`G46`).
* **Resiliencia ante Ciclos Económicos:** El análisis combinado evidencia el ajuste de inventarios durante la contracción del PIB de 2020 (-10,94%) frente a la posterior fase de expansión y acumulación de existencias.
* **Estabilidad por Rotación:** El comercio al por menor (`G47`), caracterizado por una rotación muy alta, mantiene niveles mayoritarios de *Stock Normal*, mientras que los sectores de rotación media y alta presentan mayor frecuencia de *Stock Alto* en los últimos ejercicios.

### Arquitectura y Entregables del Repositorio

* `entregables/Dataset_Final_ETL_Reto7_EvaPlanaObispo.csv` — Conjunto de datos depurado y listo para consumo analítico.
* `entregables/reto 7.pbix` — Archivo editable de Power BI con modelo de datos y visualizaciones interactivas.
* `entregables/Proyecto_ETL_Reto7_EvaPlanaObispo.json` — Configuración exportada de los pipelines y transformaciones de Hevo Data.
* `entregables/Informe_ETL_Reto7_EvaPlanaObispo.pdf` — Memoria técnica del desarrollo de la arquitectura ETL.
* `entregables/Documentacion_Validacion_ETL_Reto7_EvaPlanaObispo.pdf` — Protocolo de pruebas, auditoría de calidad y validación de carga en Neon.
* `assets/` — Evidencias técnicas paso a paso desde la extracción SQL hasta la visualización final.

### Entorno Técnico

Hevo Data · Neon (PostgreSQL) · SQL · Power BI · DAX · Power Query

*Autora: **Eva Plana Obispo** · Supply Chain & Retail Data Analytics*


