# 🐍 python_etl_financial_reports

## 🎯 Objetivo del Proyecto

Demostrar la capacidad de **automatizar el ciclo de vida completo del reporte financiero** (ETL) y generar *insights* clave para la toma de decisiones gerenciales.

Este proyecto resuelve el problema común de la dependencia de procesos manuales en Excel para consolidar y limpiar datos operativos antes de analizarlos.

## 🛠️ Herramientas y Tecnologías Utilizadas

* **Lenguaje de Programación:** Python (v3.x)
* **Librerías Clave:**
    * `Pandas`: Para manipulación, limpieza y agregación de grandes volúmenes de datos.
    * `NumPy`: Para cálculos numéricos eficientes y manejo de arrays.
    * `SQLAlchemy`/`sqlite3`: Para la carga de los datos transformados en una base de datos relacional.
* **Base de Datos:** SQLite (ligera y accesible para demo)
* **Visualización (Opcional):** Matplotlib/Seaborn para validación rápida de datos.

## 📂 Estructura del Repositorio
.
├── src/
│   ├── etl_script.py          # Script principal de Extracción, Transformación y Carga.
│   └── data_cleaning_utils.py # Funciones auxiliares para estandarización de datos.
├── data/
│   ├── raw_transactions.csv   # Datos de entrada simulados (ej. facturas, ventas, gastos).
│   └── lookup_tables.csv      # Tablas de referencia para mapeo (ej. ID_Producto a Nombre_Producto).
├── database/
│   └── financial_db.db        # Base de datos SQLite generada con los datos limpios.
└── README.md                  # Documentación del proyecto.

## 🚀 Proceso ETL (Paso a Paso)

### 1. Extracción (E)

* Lee múltiples fuentes de datos simuladas (ej. `raw_transactions.csv` y datos de presupuesto simulados).
* Maneja la carga de datos con diferentes estructuras para simular un entorno real.

### 2. Transformación (T)

* **Limpieza de Datos:** Eliminación de filas nulas, manejo de *outliers* y corrección de formatos de fecha/moneda.
* **Enriquecimiento:** Creación de nuevas columnas de valor a partir de los datos crudos (ej. Cálculo de Margen Bruto, Clasificación de Gastos).
* **Modelado:** Aplicación de reglas de negocio para asegurar la coherencia financiera. **Pivoteo** de datos para generar vistas clave como el P&L (Profit & Loss).

### 3. Carga (L)

* Carga las tablas de dimensiones (ej. Dim_Productos, Dim_Tiempo) y la tabla de hechos (Fact_Transacciones) en la base de datos SQLite.
* Prepara el esquema con el formato de **Tabla de Hechos/Dimensiones**, listo para ser consumido por una herramienta de BI como Power BI o Tableau.

## 📊 Resultados y *Insights* Obtenidos

Este script genera una tabla final limpia que permite a un analista responder preguntas de negocio como:

1.  **Rentabilidad por Unidad de Negocio:** ¿Cuál es el margen promedio de la unidad **[Apex/CBC/Beliv/BIA]** después de la consolidación de gastos operativos?
2.  **Identificación de Tendencias:** ¿Existe una correlación entre el volumen de ventas y el costo de distribución?
3.  **Eficiencia del Proceso:** El tiempo de preparación de los datos (que antes tomaba X horas en Excel) se reduce a **[Tiempo estimado del script]** segundos.

## ⚙️ Cómo Ejecutar el Proyecto

1.  Clonar el repositorio: `git clone https://aws.amazon.com/es/what-is/repo/`
2.  Instalar dependencias: `pip install -r requirements.txt` (Asegúrate de incluir este archivo en tu repo)
3.  Ejecutar el script principal: `python src/etl_script.py`
