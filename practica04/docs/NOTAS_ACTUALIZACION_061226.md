# Actualización de la Práctica 04 · 06/12/2026

## Fuente verificada

- Archivo analizado: `respaldo061226.sql`.
- SHA-256: `3ca11b7e4ba91f040dc95a665664ff9de3208ef110cfa07b921c6938505298cf`.
- Marca de finalización en el propio SQL: `-- Dump completed on 2026-12-06  8:44:38`.
- Se leyó el archivo SQL sin importarlo ni modificar ninguna tabla.

## Comparación de la documentación anterior y la nueva

| Tabla | Antes | Ahora | Variación |
|---|---:|---:|---:|
| `tb_logs` | 41,161 | 53,692 | +12,531 |
| `tbd_products_users_providers` | 12 | 7,509 | +7,497 |
| `tbd_users_wishlist_products` | 0 | 5,000 | +5,000 |
| `tbd_address_components` | 0 | 33 | +33 |
| **Total de filas exportadas** | 78,854 | 103,915 | +25,061 |

**Sin cambios estructurales:** 25 tablas; 189 columnas; 36 FK reales; 41 vistas; 72 triggers; 3 procedimientos. Se compararon nombres de columnas, tipos básicos, nulabilidad, claves primarias y foráneas, nombres de vistas y disparadores.

**Otros datos que se conservan:** 11,000 productos, 11,423 relaciones de categorías, 7 órdenes, 22 detalles de órdenes, 22 pagos, 7 envíos, 1 reembolso monetario y 1 devolución/reclamación. No se inventaron registros para alcanzar las anotaciones de 48 componentes o de 2 reembolsos.

## Diferencia entre auditoría y claves foráneas

El enlace desde `tb_logs.table_name` y `record_id` a las tablas auditadas es lógico, no una relación `FOREIGN KEY`. El diagrama conserva las 24 líneas opcionales de auditoría y actualiza el conteo de eventos de acuerdo con el respaldo.

## Uso en GitHub Pages

Copia **los dos directorios** `docs/Diagrama_ER_Interactivo/` y `docs/Diccionario_Datos/` dentro de `practica04/` de tu repositorio. El archivo `index.html` de cada uno ya contiene sus datos visibles y es autónomo; `data/schema.json` permite su inspección y reutilización.

No hace falta publicar el respaldo SQL en GitHub Pages. Si se desea distribuir el SQL por separado, revisar antes la información personal que contiene y los definidores de los objetos MySQL.
