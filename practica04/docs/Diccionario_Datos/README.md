# Diccionario de datos · db_test_7b

Versión actualizada el **6 de diciembre de 2026** desde el respaldo real `respaldo061226.sql`.

**SHA-256 del SQL:** `3ca11b7e4ba91f040dc95a665664ff9de3208ef110cfa07b921c6938505298cf`

## Abrir

Abre `index.html` con doble clic en un navegador. No necesita ejecutar MySQL ni disponer de un servidor web.

## Datos del respaldo

- **25 tablas**, **189 columnas**, **36 claves foráneas reales**.
- **103,915 filas exportadas**, 41 vistas, 72 disparadores y 3 procedimientos.
- `tb_products`: 11,000; `tb_product_categories`: 11,423.
- `tbd_products_users_providers`: **7,509 asociaciones** (7,500 usuarios proveedores distintos verificados previamente en MySQL). Los proveedores masivos son **simulados para la práctica**.
- `tbd_users_wishlist_products`: **5,000** registros simulados.
- `tbd_address_components`: **33** componentes.
- `tb_logs`: **53,692** registros de auditoría.
- `tb_orders`: 7; `tbd_order_items`: 22; `tb_refunds`: 1; `tb_returns`: 1.

Las cantidades corresponden a las sentencias `INSERT` del respaldo, no a consultas en vivo. Los cinco casos de prueba mantienen sus órdenes y su trazabilidad.

## Archivos

- `index.html`: interfaz original y sus estilos conservados.
- `data/schema.json`: metadatos de esquema, relaciones, conteos y vínculos de auditoría.
- `Diccionario_de_Datos.md`: versión Markdown con columnas, índices, restricciones y descripciones.
- El HTML conserva las tablas detalladas y el botón para imprimir/guardar como PDF.

## Precisiones

- Las **36 relaciones FK** son restricciones auténticas del esquema.
- Los **24 vínculos lógicos** desde `tb_logs` se representan aparte; **no** son nuevas claves foráneas.
- El respaldo recibido declara `DEFINER=root@localhost` en algunos objetos; **no se modificó ni ejecutó** ese SQL. Una restauración independiente debe comprobar cuentas y permisos de los definidores.
- Este proyecto solo lee los metadatos ya exportados; no modifica datos de MySQL.
