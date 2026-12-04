# Análisis de Ventas y Eficiencia Operativa en E-commerce (2026)

Proyecto integral de análisis de datos enfocado en auditar el desempeño comercial y operativo de una tienda online a partir de un registro histórico de **1.000 pedidos**, transformando datos crudos en un tablero interactivo de toma de decisiones.

🔗 **Tablero Interactivo (Looker Studio):** [Ver Dashboard][(https://datastudio.google.com/u/0/reporting/b049a969-1ced-4362-8cda-bce0f3705bdd/page/mB0EG/edit)  
📊 **Base de Datos y Limpieza (Google Sheets):** [Ver Planilla][(https://docs.google.com/spreadsheets/d/16xebFRfPRyNx5ONZ95BAplLeXATUqIncmiSMSps9wak/edit?gid=1874349649#gid=1874349649)]  
📄 **Documentación Completa del Proyecto:** [Leer Informe en PDF] Análisis de Ventas E-commerce — 2026

---

## 🎯 Objetivo del Proyecto
Más allá de medir la facturación bruta, este análisis busca responder dos preguntas clave del negocio:
1. **¿Cuánto dinero ingresa efectivamente** por pedidos concretados?
2. **¿Dónde y por qué se pierde facturación** a lo largo del proceso logístico y de entrega?

---

## 🛠️ Herramientas y Metodología
* **Google Sheets:** Auditoría de calidad de datos, eliminación de duplicados (35 registros eliminados, quedando **965 pedidos únicos**), imputación de valores nulos (`"Sin especificar"` en texto y `1` en 31 cantidades vacías), corrección de cantidades negativas, estandarización de texto (`NOMPROPIO` + `ESPACIOS`), limpieza de moneda (`$` y `ARS`), normalización de fechas (`AAAA-MM-DD`) y creación de métricas de negocio (`Ingresos`, `Ingresos_Reales` y `Venta_Efectiva`).
* **Tablas Dinámicas:** Exploración inicial por canal, categoría y evolución mensual.
* **Looker Studio:** Modelado de campos calculados (`Tasa de Entrega`, `Ingresos Perdidos` y `Ticket Promedio Real`), filtros interactivos por canal y categoría, y control temporal para excluir el mes parcial de diciembre de 2026.

---

## 📊 Vista Previa del Tablero

![Dashboard Análisis E-commerce](./NOMBRE_DE_TU_CAPTURA.png)

---

## 🔍 Principales Hallazgos
* **Brecha entre demanda y cobro real:** Se concretaron **476 ventas efectivas** por un total de **$28.002.800** en ingresos reales, alcanzando una **Tasa de Entrega del 49,33%**. Los **Ingresos Perdidos ascienden a $40.147.600**.
* **Cuellos de botella operativos:** Solo el **41,1%** de los ingresos corresponde a pedidos *Entregados*, mientras que el **58,9%** queda retenido o perdido entre estados *Pendiente* (**25,8%**), *Devuelto* (**25,1%**) y *Cancelado* (**8%**).
* **Liderazgo por canal y categoría:** **WhatsApp** encabeza la facturación real con la categoría *Audio* (**$8.931.000**), seguido por **Mercado Libre** en *Hogar Tech* (**$7.254.000**), **Tienda Web** en *Accesorios* (**$5.901.500**) e **Instagram** en *Cables y Carga* (**$4.606.000**).
* **Estabilidad mensual:** Entre enero y noviembre de 2026, la facturación efectiva se mantuvo estable entre **$2,2 M y $2,85 M** mensuales, con pico en marzo.

---

## 💡 Recomendaciones de Negocio
1. **Priorizar la gestión de pendientes y devoluciones:** Reducir las fricciones en los estados *Pendiente* y *Devuelto* (que concentran más de la mitad del volumen no cobrado) tiene un impacto directo inmediato superior a aumentar la inversión en captación.
2. **Estandarizar el registro de canales:** Hacer obligatorio el campo `Canal` en la carga de pedidos para eliminar registros `"Sin especificar"` y mejorar la trazabilidad comercial.
3. **Replicar buenas prácticas entre canales:** Trasladar los flujos de cierre y seguimiento logístico de **WhatsApp** y **Mercado Libre** hacia **Tienda Web** e **Instagram**.
