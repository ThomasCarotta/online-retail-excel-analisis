# Análisis de ventas minoristas con Excel: Online Retail II

Proyecto de análisis de datos de punta a punta en Excel (Power Query, Modelo de datos, tablas dinámicas y dashboard) sobre más de un millón de transacciones de una tienda online del Reino Unido.

![Dashboard](dashboard.png)

## Resumen

Se limpiaron y combinaron dos años de transacciones (dic-2009 a dic-2011) para responder preguntas de negocio: cómo evolucionan las ventas, qué tan estacionales son y qué tan concentrado está el ingreso por país, cliente y producto.

**Hallazgos principales**

1. **Crecimiento moderado:** entre enero y septiembre, el ingreso de 2011 superó al de 2010 en ~2,7 %, con un recorrido desparejo por trimestre (-6,7 %, +1,0 % y +12,6 %).
2. **Fuerte estacionalidad:** el cuarto trimestre de 2010 concentró ~35 % del ingreso anual.
3. **Dependencia de un solo mercado:** el Reino Unido aporta el 85,5 % del ingreso.
4. **Sin dependencia de clientes ni productos individuales:** el top 10 de clientes pesa 16,2 % del ingreso de clientes identificados y el top 10 de productos, 7,3 % del total.

## Dataset

- **Fuente:** Online Retail II, UCI Machine Learning Repository.
- **Autor:** Daqing Chen (2019).
- **Enlace:** https://archive.ics.uci.edu/dataset/502/online-retail
- **Contenido:** 1.067.371 filas en dos hojas (2009-2010 y 2010-2011) con 8 columnas: Invoice, StockCode, Description, Quantity, InvoiceDate, Price, Customer ID y Country.
- **Moneda:** libras esterlinas (£), según la documentación del dataset.

El dataset original se incluye en este repositorio (`online_retail_II.xlsx`) sin modificaciones. Fuente, autor y licencia en el enlace de arriba (según UCI, CC BY 4.0, con atribución al autor).

## Herramientas

- Microsoft Excel
  - Power Query (limpieza, clasificación y combinación de datos)
  - Modelo de datos
  - Tablas dinámicas y gráficos dinámicos

## Proceso

### 1. Exploración de calidad de datos

Se analizó cada hoja por separado (filas vacías, duplicados, valores negativos y en cero, cancelaciones, códigos de producto atípicos). El detalle completo está en [`online_retail_II.txt`](online_retail_II.txt).

### 2. Limpieza y preparación (Power Query)

- Se dejó el archivo original intacto y se conectó con Power Query.
- Se **marcaron** las filas problemáticas en vez de borrarlas:
  - `Estado_Factura`: Venta o Cancelación (facturas que empiezan con "C").
  - `Tipo_Linea`: Producto, Envío, Descuento, Cargo bancario, Ajuste, Muestra, Prueba, Vale de regalo y Cargo Amazon, a partir del código de producto.
  - `Precio_Cero`: filas con precio 0.
  - `Cliente_Identificado`: Sí o No según si hay Customer ID.
  - `Ingreso`: cantidad × precio.
- **Solapamiento entre hojas:** del 1 al 9/12/2010 había 22.523 filas repetidas en ambas hojas. Se verificó con combinaciones anti izquierda y anti derecha que eran idénticas y se conservó una sola copia.
- Resultado: una consulta única, `Ventas_Limpio`, con **1.044.848 filas** cargada al Modelo de datos.

### 3. Reglas de análisis

- **Ingreso neto:** las cancelaciones se mantienen y restan.
- **Ventas:** solo `Tipo_Linea` = Producto (excluye envíos, cargos, ajustes, descuentos, muestras, pruebas y vales).
- **Clientes:** solo `Cliente_Identificado` = Sí.
- **Comparaciones:** solo períodos completos. Dic-2009 y dic-2011 son parciales (el dataset termina el 9/12/2011).

### 4. Análisis

Tablas dinámicas de ingreso por período, país, cliente y producto, y un dashboard con los gráficos principales.

## Resultados

| Dimensión | Resultado |
|---|---|
| Ingreso neto de productos | £18.974.074,19 |
| Ene-sep 2011 vs 2010 | +2,7 % |
| Peso del T4 en 2010 | ~35 % del ingreso anual |
| Reino Unido | 85,5 % del ingreso |
| Top 5 países | 95 % del ingreso |
| Top 10 clientes | 16,2 % del ingreso de clientes identificados |
| Cliente principal | 3,5 % del ingreso de clientes identificados |
| Top 10 productos | 7,3 % del ingreso |

## Recomendaciones

1. **Preparar el cuarto trimestre:** anticipar stock, personal y campañas para octubre y noviembre.
2. **Crecer fuera del Reino Unido:** Irlanda y Países Bajos ya venden bien; conviene revisar si se explican por pocos mayoristas y buscar clientes similares en otros países de Europa.
3. **Mejorar el registro de clientes:** el 13,5 % del ingreso de productos no tiene Customer ID, lo que limita el análisis de retención y de clientes de mayor valor.

Son hipótesis basadas en los datos analizados, no certezas.

## Limitaciones

- Dic-2009 y dic-2011 son meses parciales; las comparaciones se hicieron solo con períodos completos.
- Los montos son ventas netas de productos, sin envíos, cargos ni ajustes.
- Agrupar por descripción puede dividir un mismo producto en varias filas.
- Los duplicados dentro de cada hoja (6.865 y 5.268 filas) se mantuvieron: no hay un identificador de línea que permita confirmar que sean errores. Impacto estimado: ~1 % de las filas.

## Estructura del repositorio

```
├── README.md
├── proyecto_Online_retail.xlsx   # Libro con Analisis, Dashboard, Conclusiones y Notas
├── online_retail_II.xlsx         # Dataset original, sin modificar
├── online_retail_II.txt          # Registro de calidad de datos y decisiones
└── dashboard.png                 # Captura del dashboard
```

## Cómo reproducirlo

1. Descargá el dataset desde UCI y guardalo como Excel.
2. Abrí el libro y actualizá la ruta de origen en Power Query (Datos → Obtener datos → Configuración del origen de datos).
3. Actualizá las consultas y las tablas dinámicas (Datos → Actualizar todo).

## Autor

Thomas Carotta · https://www.linkedin.com/in/thomas-gabriel-carotta-822b6332b/ · thomasgabrielcarotta@outlook.com