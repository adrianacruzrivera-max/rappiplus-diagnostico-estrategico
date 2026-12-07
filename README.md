# 🛵 Diagnóstico Estratégico Integral | RappiPlus

Análisis de punta a punta del servicio de suscripción **RappiPlus**: limpieza de datos, KPIs financieros, funnel de conversión, cohortes de retención, test A/B y un dashboard ejecutivo en **Power BI**.

> 📌 *Proyecto educativo desarrollado como Proyecto Final del bootcamp de Data Analytics de TripleTen. Los datos son simulados.*

---

## 🎯 Objetivo

Evaluar si RappiPlus cumple su propósito de **aumentar la frecuencia de compra y el valor por usuario**, respondiendo:

- ¿Cuánto vendemos, cuánto ganamos y cuánto invertimos en marketing?
- ¿En qué paso del proceso de compra perdemos más usuarios?
- ¿Los usuarios vuelven a comprar después de su primera visita?
- ¿La nueva interfaz del checkout mejora la conversión?
- ¿Qué productos y órdenes explican la rentabilidad?

---

## 📊 Vista del dashboard

### 1️⃣ Overview Ejecutivo
![Overview Ejecutivo](overview.jpeg)

### 2️⃣ Detalle de órdenes
![Detalle de órdenes](detalle.jpeg)

---

## 💡 Hallazgos principales

| Métrica | Valor |
|---|---|
| Revenue Total | $9.610.018,94 |
| Profit Bruto | $5.781.149,93 (60,2 %) |
| Gasto en Marketing | $2.871.843,53 |
| Profit Neto | $2.909.306,40 (margen 30,3 %) |
| Ticket Promedio | $385,85 |
| Productos por Orden | 1,50 |

- **1 de cada 5 órdenes se vende por debajo del costo:** 4.528 órdenes (18,2 %) tienen profit negativo, porque el precio de venta no guarda relación con el costo del producto.
- **Laptop-Gaming-16GB pierde dinero:** vende $1,08 millones, pero su profit bruto es de **−$93.621,66**. Blender y Jacket están entre los más vendidos, pero con márgenes bajos (31 % y 26 %).
- **Ventas estables:** el revenue mensual se mueve entre $1,44 y $1,66 millones, con un margen neto mensual de 28 % a 32 %.
- **Funnel:** el 80 % de los usuarios que visitan el sitio llega a comprar. La mayor fuga ocurre **al ingresar el pago** (13,3 % de abandono, 958 usuarios).
- **Cohortes:** cerca del **42 %** de los usuarios está activo en cada una de las semanas 1 a 3 después de su primera visita.
- **Test A/B del checkout:** la conversión pasó de 15,69 % a 16,29 %, pero la diferencia **no es estadísticamente significativa** (p = 0,416).
- **Marketing:** el ROAS por canal es similar (paid search 3,48; social 3,30; organic 3,27), con atribución aproximada.

## 🚀 Recomendaciones

- **Fijar un precio mínimo sobre el costo**, empezando por Laptop, Blender y Jacket.
- **Simplificar el paso de pago**, donde se concentra la mayor fuga del funnel.
- **No implementar la nueva UI como mejora comprobada.** Si se quiere validar, repetir el test con una muestra que permita detectar diferencias de al menos 2 puntos porcentuales.

---

## 🛠️ Proceso

1. **Limpieza y validación (Python/pandas):** de 25.100 a 24.906 órdenes. Se eliminaron duplicados, nulos y cantidades inválidas, se estandarizaron países y categorías, y se recuperó el canal de marketing a partir del ID de campaña.
2. **KPIs financieros (pandas):** revenue, costo, profit bruto y neto, ticket promedio y ROAS por canal.
3. **Funnel (SQL):** conversión y abandono paso a paso, con `CASE`, `LAG` y `FIRST_VALUE`.
4. **Cohortes (SQL):** retención semanal por cohorte mensual, con `DATE_TRUNC`, `LEFT JOIN` y `COUNT(DISTINCT CASE …)`.
5. **Test A/B (Python):** test z de dos proporciones, intervalo de confianza del 95 %, chequeo de balance (SRM) y análisis del efecto mínimo detectable.
6. **Dashboard (Power BI):** modelo estrella, medidas DAX, títulos dinámicos, formato condicional y drill-through.

### Modelo de datos

`orders_clean` (tabla de hechos) relacionada 1:* con `catalog_clean` (productos) y `dim_fecha` (calendario). `marketing_clean` se relaciona con `dim_fecha`.

### Medidas DAX destacadas

```DAX
Costo = orders_clean[cantidad] * RELATED ( catalog_clean[costo_unitario] )   -- columna calculada

Profit Bruto = SUM ( orders_clean[Profit] )

Profit Neto = [Profit Bruto] - [Gasto Marketing]

Margen Neto % = DIVIDE ( [Profit Neto], [Revenue Total] )

Ticket Promedio = DIVIDE ( [Revenue Total], [Ordenes] )

Revenue YTD = TOTALYTD ( [Revenue Total], dim_fecha[Date] )

Titulo Evolucion =
"Margen neto de " & FORMAT ( [Margen Neto %], "0.0%", "es-CO" )
    & " sobre " & FORMAT ( [Revenue Total], "$#,0", "es-CO" ) & " de revenue"
```

### Decisiones de diseño

- **Profit Neto solo a nivel total o por fecha:** el gasto de marketing no está asignado a productos, así que por producto se usa Profit Bruto.
- **Sin filtro de categoría en el Overview**, y con las interacciones del gráfico de productos desactivadas sobre las tarjetas y el gráfico mensual, para no mostrar un Profit Neto mal calculado.
- **Página de detalle** con la tabla ordenada de menor a mayor profit (pérdidas en rojo) y **drill-through** desde cada producto del Overview hasta sus órdenes.

---

## 📁 Estructura del repositorio

| Archivo | Descripción |
|---|---|
| `S12_Estudiante_Proyecto_Final.ipynb` | Notebook con la limpieza, los KPIs, el funnel, las cohortes y el test A/B |
| `proyecto_final_adriana_cruz.pbix` | Dashboard de Power BI |
| `orders_clean.csv`, `catalog_clean.csv`, `marketing_clean.csv` | Datos limpios usados en el dashboard |
| `overview.jpeg`, `detalle.jpeg` | Capturas del dashboard |
| `README.md` | Este documento |

## 📂 Datasets

| Tabla | Filas | Descripción |
|---|---|---|
| `orders_clean` | 24.906 | Órdenes de compra (enero–junio 2025) |
| `catalog_clean` | 7 | Productos, categoría, costo unitario y proveedor |
| `marketing_clean` | 1.620 | Gasto diario por campaña y canal |
| `dim_fecha` | 181 | Tabla calendario creada en DAX |

---

## 👩‍💻 Autora

**Adriana Cruz**
Data Analyst en formación | TripleTen
