# Análisis de E-commerce y Producto - RappiPlus

Análisis Integral de Datos: Embudo de Conversión, Retención por Cohortes, Test A/B y Dashboard Ejecutivo en Power BI

## 📌 Objetivo del Proyecto
El propósito de este proyecto es realizar un análisis *end-to-end* del desempeño comercial, retención de usuarios y rentabilidad de producto de la plataforma **RappiPlus**. A través de consultas en **SQL**, análisis estadístico en **Python** y modelado de datos en **Power BI**, se busca identificar cuellos de botella en el proceso de compra, evaluar el impacto real de cambios en la interfaz (UI) y construir un tablero ejecutivo interactivo para respaldar decisiones estratégicas de negocio.

## 📊 Conjuntos de datos utilizados
El análisis integró fuentes de datos transaccionales, de catálogo, marketing y experimentación en formato CSV y base de datos SQL:

* `orders_clean.csv`: detalle de transacciones y pedidos realizados (id de pedido, usuario, fecha, país, dispositivo, canal, producto, cantidad, precio, descuento y monto total).
* `catalog_clean.csv`: información de productos y proveedores (nombre, categoría, costo unitario y proveedor).
* `marketing_clean.csv`: registro diario de inversión publicitaria (fecha, país, id de campaña, canal y gasto).
* `experiment_checkout_ui.csv`: datos del experimento A/B sobre la modificación en la interfaz del checkout (variante de control vs. tratamiento y conversión binaria).
* Tablas en base de datos SQL (`events`, `users`, `user_activity`): eventos de navegación y actividad para el cálculo del funnel y cohortes.

## 🛠️ Etapas del Análisis

1. **Análisis del Embudo de Conversión (Funnel en SQL):**
   * Cálculo de tasas de conversión paso a paso y totales desde `first_visit` hasta `purchase` utilizando CTEs y funciones de ventana (`LAG`, `FIRST_VALUE`).
   * Identificación del cuello de botella principal en la transición de `begin_checkout` a `add_payment_info` (-958 usuarios) y explicación del comportamiento entre `select_item` y `add_to_cart`.

2. **Análisis de Retención por Cohortes (SQL + Visualización):**
   * Agrupación mensual de usuarios mediante `DATE_TRUNC` y cálculo de semanas transcurridas con `FLOOR(dias_despues_registro / 7)`.
   * Implementación de lógica de retención acumulada (*rolling retention*) para garantizar la consistencia (`semana_1 >= semana_2 >= semana_3`).
   * Generación de un mapa de calor (*heatmap*) en Python con `Seaborn` para facilitar la lectura ejecutiva de la retención.

3. **Validación de Impacto mediante Test A/B (Python):**
   * Verificación de balance y compatibilidad muestral entre los grupos de control y tratamiento por dispositivo y país.
   * Planteamiento formal de hipótesis ($H_0$ vs. $H_1$) con nivel de significancia $\alpha = 0.05$.
   * Aplicación de la **Prueba Z para dos proporciones independientes** (`proportions_ztest`), obteniendo un $p\text{-valor} = 0.4161$ (sin evidencia estadística para rechazar $H_0$).

4. **Modelado y Dashboard Ejecutivo en Power BI:**
   * Construcción de un **Esquema en Estrella (*Star Schema*)** con dimensiones compartidas (`dim_fecha` y `catalog_clean`).
   * Creación de medidas DAX para KPIs financieros e inteligencia de tiempo: *Revenue Total*, *Costo Total*, *Profit Total*, *Margen (%)*, *Ticket Promedio (AOV)*, *Artículos por Orden* y *Revenue YTD*.
   * Diseño de dos vistas interactivas: **Overview Ejecutivo** y **Detalle Producto** con navegación *Drill-through* y formato condicional (ganancias en verde y pérdidas en rojo).

5. **Insights Ejecutivos:**
   * Detección de pérdidas netas en el producto **`Laptop-Gaming-16GB`** (-$91,602.00) debido a que su costo unitario supera el precio final tras descuentos.
   * Formulación de recomendaciones accionables sobre optimización del checkout, descarte de la nueva UI y ajuste de precios.

## 🚀 Cómo Ejecutar el Notebook
1. Abre el archivo `.ipynb` ubicado en la carpeta `notebooks/` dentro de GitHub.
2. Haz clic en **Open in Colab** en la parte superior del archivo para visualizar e interactuar con el código en la nube.

## 📘 Cómo reproducir el análisis
Clona este repositorio o descarga los archivos
