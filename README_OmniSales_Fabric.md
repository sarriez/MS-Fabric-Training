# OmniSales v1 · Microsoft Fabric (15 minutos al día)
**Última actualización:** 2025-09-06

Este README describe el caso de uso **Analítica de ventas omnicanal** construido en Microsoft Fabric
con micro-sesiones de 15 minutos. El objetivo es disponer de un flujo **end-to-end** (ingesta → lakehouse →
transformaciones → warehouse → modelo semántico → report → RTI → gobierno/observabilidad → CI/CD)
mínimo pero funcional y extensible.

---

## 1. Arquitectura (alto nivel)
```
[Data Sources]
  - CSV seed (orders_seed.csv)
  - Eventstream sample (RTI)

        | Copy (Data Factory)
        v
[Lakehouse lh_omni]
  Files: /bronze, /silver, /gold
  Tables:
    - orders_bronze (Bronze)
    - orders_silver (Silver)
    - dim_channel   (Silver)
    - fact_sales    (Gold)

        | COPY INTO (DW)
        v
[Warehouse dw_omni]
  Schema: sales
  Table:  sales.fact_sales
  Views:  sales.v_fact_sales (opcional)

        | Semantic model (Direct Lake/Import)
        v
[sm_omni]  →  [rpt_omnisales]

[Real-Time Intelligence]
  - Eventstream es_orders → KQL DB kql_omni
  - Destino adicional: lh_omni.TRT rt_orders
```

## 2. Nomenclatura de artefactos
- Workspace: **ws_omnisales**
- Lakehouse: **lh_omni**
- Warehouse: **dw_omni**
- Pipelines: **pl_copy_csv_orders**, **pl_silver2gold**, **pl_maintenance_weekly**
- Notebook: **nb_bronze2silver**, **nb_maintenance**
- Semantic model: **sm_omni**
- Report: **rpt_omnisales**
- Eventstream/KQL: **es_orders**, **kql_omni**
- Tablas principales (Lakehouse):
  - **orders_bronze**, **orders_silver**, **dim_channel**, **fact_sales**, **rt_orders**
- Tablas principales (DW): **sales.fact_sales** (+ vista opcional **sales.v_fact_sales**)

## 3. Guía rápida por módulos
Cada módulo se ejecuta en ~15 minutos y produce un entregable.
1. **Visión & OneLake** → workspace y lakehouse creados; estructura medallion y `orders_seed.csv` cargado.
2. **Data Factory (Copy)** → pipeline `pl_copy_csv_orders` ejecutado; tabla `orders_bronze` creada.
3. **Lakehouse/Delta** → tablas `orders_silver` y `dim_channel` creadas con SQL endpoint.
4. **Notebooks/Spark** → `nb_bronze2silver` transforma a `orders_silver` y genera `fact_sales` (Gold).
5. **Data Engineering Pipelines** → `pl_silver2gold` orquesta notebook + verificación SQL.
6. **Warehouse** → `dw_omni` con `sales.fact_sales` (COPY INTO) y vista `sales.v_fact_sales` (opcional).
7. **Semantic model + Report** → `sm_omni`, medidas DAX y `rpt_omnisales` con 3 visuales.
8. **RTI** → `es_orders`, `kql_omni` y destino `lh_omni.rt_orders` con alerta básica.
9. **CI/CD** → Git integration y `dp_omni` (Dev→Test).
10. **Seguridad/Gobierno** → roles, sensitivity labels y linaje en Purview hub.
11. **Observabilidad/Costes** → Monitoring hub, `nb_maintenance` y `pl_maintenance_weekly`.
12. **Entrega final** → checklist E2E, capturas, README y extensiones.

## 4. SQL y DAX de referencia
**SQL Lakehouse (crear Silver y dim):**
```sql
CREATE OR REPLACE TABLE orders_silver AS
SELECT CAST(order_id AS INT) AS order_id,
       TO_DATE(date) AS order_date,
       TRIM(LOWER(channel)) AS channel,
       CAST(product_id AS INT) AS product_id,
       CAST(qty AS INT) AS qty,
       CAST(price AS DECIMAL(10,2)) AS price,
       CAST(qty*price AS DECIMAL(12,2)) AS amount
FROM orders_bronze;

CREATE OR REPLACE TABLE dim_channel AS
SELECT * FROM (VALUES ('online'),('tienda'),('marketplace')) AS t(channel);
```

**SQL Warehouse (esquema, tabla y carga):**
```sql
CREATE SCHEMA sales;

CREATE TABLE sales.fact_sales (
  order_id INT, order_date DATE, channel VARCHAR(50),
  product_id INT, qty INT, amount DECIMAL(12,2), gross_margin DECIMAL(12,2)
);

COPY INTO sales.fact_sales
FROM (SELECT * FROM delta.`/OneLake/ws_omnisales/lh_omni/Tables/fact_sales`)
FILE_FORMAT = 'DELTA';
```

**Medidas DAX (sm_omni):**
```DAX
Total Ventas = SUM(sales[fact_sales][amount])
Margen % = DIVIDE(SUM(sales[fact_sales][gross_margin]), [Total Ventas])
Ticket medio = DIVIDE([Total Ventas], DISTINCTCOUNT(sales[fact_sales][order_id]))
```

## 5. Tareas operativas (E2E run)
1) Ejecutar `pl_copy_csv_orders` (CSV→orders_bronze).  
2) Ejecutar `pl_silver2gold` (notebook + verificación).  
3) En `dw_omni`, relanzar **COPY INTO** si cambió Gold.  
4) Actualizar `sm_omni` y comprobar `rpt_omnisales`.  
5) (Opcional) Arrancar 2’ `es_orders` y detener.  
6) Verificar **Purview hub → Lineage** y **Monitoring hub**.  

## 6. Seguridad y gobierno mínimos
- Roles del workspace: **Viewer** para usuario/s de consumo.  
- **Sensitivity labels** en `sm_omni` y `rpt_omnisales`.  
- Descripciones en items para mejorar el grafo de linaje.  

## 7. Observabilidad y mantenimiento
- Notebook `nb_maintenance`: `OPTIMIZE`/`VACUUM` sobre `fact_sales` y log en `ops_run_log`.  
- Pipeline `pl_maintenance_weekly` (trigger manual por ahora).  

## 8. Extensiones recomendadas
- **Incremental refresh** (Semantic model o Dataflow Gen2).  
- **RLS por canal** (Power BI o DW).  
- **Promoción** con `dp_omni` a Test/Prod.  
- **Métricas de calidad** (p. ej., % filas válidas por columna crítica).  

## 9. Estructura de carpetas (sugerida)
```
/docs/README_OmniSales_Fabric.md
/notebooks/nb_bronze2silver
/notebooks/nb_maintenance
/pipelines/pl_copy_csv_orders
/pipelines/pl_silver2gold
/pipelines/pl_maintenance_weekly
/lakehouse/lh_omni/Files/bronze
/lakehouse/lh_omni/Files/silver
/lakehouse/lh_omni/Files/gold
/warehouse/dw_omni
/semantics/sm_omni
/reports/rpt_omnisales
/rti/es_orders + kql_omni
```

---

**Contacto y soporte interno**  
Añade al README cualquier URL corporativa o canal de soporte.  
