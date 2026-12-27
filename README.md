# 📊 Reto 7: Pipeline ETL End-to-End y Análisis de Stocks vs. PIB

Proyecto de ingeniería y análisis de datos que integra extracción desde fuentes SQL, transformación y orquestación automatizada en **Hevo Data**, almacenamiento en la nube con **Neon (PostgreSQL)** y visualización ejecutiva en **Power BI**.

## 🖼️ Dashboard Final
![Dashboard Reto 7](assets/dashboard%20reto%207.png)

## 🛠️ Arquitectura y Stack Tecnológico
* **Extracción y Carga (ETL):** Hevo Data (3 pipelines activos y transformaciones en flujo).
* **Base de Datos Cloud:** Neon (PostgreSQL).
* **Análisis y Visualización:** Power BI, DAX y Power Query.
* **Control de Calidad:** Validación de esquemas, limpieza de datos crudos y ponderación macroeconómica.

## 📁 Estructura del Repositorio
* `assets/`: Evidencias técnicas paso a paso (configuración de fuentes SQL, pipelines en Hevo, carga en Neon y dashboard).
* `entregables/`:
  * `Dataset_Final_ETL_Reto7_EvaPlanaObispo.csv`: Dataset limpio listo para consumo analítico.
  * `reto 7.pbix`: Archivo editable de Power BI.
  * `Proyecto_ETL_Reto7_EvaPlanaObispo.json`: Configuración exportada del flujo ETL.
  * `Informe_ETL_Reto7_EvaPlanaObispo.pdf` y `Documentacion_Validacion_ETL_Reto7_EvaPlanaObispo.pdf`: Memoria técnica y pruebas de validación.

## 🔄 Flujo de Trabajo (Evidencias)
1. **Extracción y Orquestación:** Configuración de múltiples fuentes SQL y ejecución de pipelines en Hevo Data (`Captura_4` a `Captura_7`).
2. **Transformación y Limpieza:** Modelado de datos y depuración de registros antes de la carga (`Captura_9` y `Captura_10`).
3. **Almacenamiento en Neon:** Validación de tablas finales en PostgreSQL (`Captura_8` y `Captura_12`).

