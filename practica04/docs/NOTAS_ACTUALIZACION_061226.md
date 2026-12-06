# Actualización definitiva de Práctica 04 — 06/12/2026

## Fuente y control de integridad

- Respaldo MySQL utilizado: `respaldo061226_2.sql` (corresponde al archivo de respaldo final generado por el usuario).
- SHA-256: `ff55dd39bd2611d1bf7631d9aa63bc30727a4417b17bb3c1953071f7577f5699`.
- Marca de finalización dentro del archivo: `-- Dump completed on 2026-12-06  9:49:23`.
- Se analizaron las sentencias `INSERT` sin importar ni modificar la base de datos.
- Conteo realizado respetando strings SQL y caracteres escapados: **103,925 filas** en **25 tablas**.

## Diferencias respecto a la documentación publicada previamente

| Tabla o concepto | Respaldo anterior | Respaldo definitivo | Cambio |
|---|---:|---:|---:|
| `tb_payment_methods` | 0 | **5** | +5 |
| `tb_logs` | 53,692 | **53,697** | +5 |
| **Filas exportadas en total** | **103,915** | **103,925** | **+10** |

Los cinco nuevos registros de `tb_payment_methods` representan **débito, crédito, tarjeta digital Spin, SPEI y cupón de regalo**, con estado activo. El procedimiento de inserción generó **cinco eventos de auditoría** en `tb_logs` (IDs 92607–92611). El catálogo de tipos `tbc_payment_methods_types` conserva sus seis valores, incluido efectivo; `tbd_user_payment_methods` conserva cinco registros.

En la estructura permanecen **25 tablas**, **189 columnas**, **36 claves foráneas reales**, **41 vistas**, **72 triggers**, **3 procedimientos** y **24 enlaces lógicos de auditoría**. No se alteraron los cinco casos de prueba.

También se conservan las cifras de **11,000 productos**, **11,423 relaciones producto-categoría**, **7,509 relaciones con proveedores (7,500 usuarios distintos)**, **5,000 relaciones de listas de deseos**, **33 componentes de dirección**, **7 órdenes**, **22 detalles de órdenes**, **22 pagos**, **7 envíos**, **1 reclamación** y **1 reembolso monetario**.

## Publicación

El paquete contiene solamente README, archivos HTML, JSON y Markdown de `practica04`, sin incluir el SQL con datos de usuarios. Los `index.html` mantienen su diseño e interactividad. Una vez copiados los archivos al repositorio, realizar un commit y un push a la rama `master` para actualizar GitHub Pages.

**No publicar el respaldo SQL completo en GitHub:** contiene datos de usuarios y definidores internos del servidor.
