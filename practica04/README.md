# Práctica 04 — Simulación de compras en una base de datos E-Commerce

**Estudiante:** Jeysi Damari Lara Cruz  
**Matrícula:** `240234`  
**Rama de trabajo original:** `practica04` (integrada posteriormente en `master`)  
**Base de datos:** `db_test_7b` — MySQL 8.0  
**Herramientas:** MySQL CMD, MySQL Workbench, Visual Studio Code, Git y GitHub  
**Repositorio:** [Practicas_BDN_240234](https://github.com/Jeysi06/Practicas_BDN_240234)  
**Última actualización documental:** 6 de diciembre de 2026  
**Último commit de documentación:** `f6eff1c` (rama `master`)  
**Respaldo utilizado:** `respaldo_db_test_7b_final_061226.sql` (exportado el 6 de diciembre de 2026 a las 09:49:23)

## 1. Descripción

Esta práctica documenta **cinco simulaciones de compra** en una base de datos relacional de comercio electrónico. Se trabajó con usuarios y roles, carritos, órdenes por proveedor, métodos de pago, transacciones bancarias simuladas, envíos, reclamaciones, reemplazos, reembolsos y cancelaciones por inventario insuficiente.

Además, se verificó la integridad de la información, se incorporaron datos de prueba para proveedores y listas de deseos y se actualizaron y publicaron el **Diagrama Entidad-Relación Interactivo** y el **Diccionario de Datos** a partir del respaldo definitivo del **6 de diciembre de 2026**.

## 2. Casos de prueba

| Caso | Comprador | Carrito | Órdenes | Resultado |
|---|---:|---:|---|---|
| **1. Compra exitosa** | 7524 | 9 | 3 | Pago con tarjeta de débito aprobado y entrega completada. |
| **2. Reclamación y reenvío** | 3369 | 10 | 4, 5 y 6 | Tres vendedores, 18 pagos registrados y reemplazo entregado. |
| **3. Cancelación parcial** | 5953 | 11 | 7 | Pago con Spin, reembolso parcial de $1,699.00 y entrega. |
| **4. Recolección** | 1640 | 12 | 8 | Pago SPEI; envío DHL fallido y recolección posterior. |
| **5. Inventario insuficiente** | 3749 | 13 | 9 | Pago con cupón rechazado y orden cancelada. |

**Caso 2 — Tres órdenes para un carrito:** el comprador `3369` realizó un solo carrito (`10`), pero los productos correspondían a tres proveedores: `7525`, `7526` y `7527`. Por ello se generaron las órdenes `4` ($41,088.00), `5` ($12,253.45) y `6` ($1,407.00). La reclamación de la orden `4` por un monitor LG dañado quedó en estado `Completed`; sus envíos original y de reemplazo se registraron como `Delivered`.

**Caso 3 — Cancelación parcial:** el pago simulado mediante Spin fue de **$5,294.00**. Se canceló una webcam Logitech C920 y se registró **un reembolso monetario de $1,699.00**, por lo que el subtotal final de la orden `7` fue **$3,595.00**.

**Caso 4 — Recolección:** se aprobó un pago SPEI de **$25,194.00**. Tras un intento de entrega fallido mediante DHL, se completó la recolección simulada; la orden `8` quedó en estado `Delivered`.

**Caso 5 — Inventario insuficiente:** el producto `73` no tenía existencias. El pago `22` fue rechazado y la orden `9` quedó en estado `Canceled`. El cupón `5` permaneció activo, lo cual **no demuestra** la restitución de un saldo.

## 3. Estructura y contenido del respaldo actualizado

El respaldo definitivo del 6 de diciembre de 2026 contiene la estructura y los datos exportados de `db_test_7b` con las siguientes cifras:

| Elemento | Cantidad |
|---|---:|
| Tablas | **25** |
| Columnas | **189** |
| Claves foráneas reales | **36** |
| Vistas | **41** |
| Triggers | **72** |
| Procedimientos almacenados | **3** |
| Filas exportadas en total | **103,925** |
| Registros de auditoría en `tb_logs` | **53,697** |

### Datos principales verificados

| Tabla o concepto | Cantidad | Observación |
|---|---:|---|
| `tb_users` | 7,523 | Usuarios registrados. |
| `tb_people` | 7,506 | Registros de personas. |
| `tb_products` | 11,000 | Catálogo conservado en el respaldo. |
| `tb_product_categories` | 11,423 | Relaciones activas; los 11,000 productos tienen categoría y se utilizan 90 categorías. |
| `tbd_products_users_providers` | 7,509 | Relaciones correspondientes a **7,500 proveedores distintos**, incluidos proveedores simulados para la práctica. |
| `tbd_users_wishlist_products` | 5,000 | Relaciones de listas de deseos generadas para pruebas. |
| `tb_user_addresses` | 5 | Direcciones de los compradores de los cinco casos. |
| `tbd_address_components` | 33 | 25 componentes principales, 5 números exteriores y 3 colonias. |
| `tb_orders` | 7 | 6 entregadas y 1 cancelada. |
| `tbd_order_items` | 22 | 21 registros en órdenes entregadas y 1 en la orden cancelada. |
| `tb_payments` | 22 | 18 aprobados y 4 rechazados. |
| `tb_payment_methods` | **5** | Catálogo obligatorio: débito, crédito, Spin digital, SPEI y cupón. Todos activos. |
| `tb_payment_transaction` | 22 | Una transacción por pago. |
| `tb_shipments` | 7 | Incluye envíos originales, reemplazo y entrega fallida. |
| `tb_returns` | 1 | Reclamación del Caso 2, resuelta mediante reemplazo. |
| `tb_refunds` | 1 | Reembolso monetario del Caso 3, por $1,699.00. |

### Corrección definitiva de los métodos de pago

| Tabla | Registros | Descripción |
|---|---:|---|
| `tbc_payment_methods_types` | **6** | Catálogo de tipos disponibles: débito, crédito, Spin digital, efectivo, SPEI y cupón. |
| `tbd_user_payment_methods` | **5** | Métodos registrados por los compradores de los casos de prueba. |
| `tb_payment_methods` | **5** | Catálogo obligatorio: débito, crédito, Spin digital, SPEI y cupón. |

Los **5 registros de `tb_payment_methods` están activos**. La tabla no tiene claves foráneas entrantes declaradas; por ello, sus registros son descriptivos y no se vinculan automáticamente con los pagos ya realizados. Su inserción generó **5 eventos de creación adicionales** en `tb_logs`.

Así, el total pasó de **103,915 a 103,925 filas**: cinco registros nuevos de métodos de pago y cinco de auditoría. El resto de los casos de compra permanece sin cambios.

**Nota sobre las cifras anteriores:** una versión previa de documentación utilizaba **78,854 filas exportadas**. El respaldo definitivo del 6 de diciembre contiene **103,925**. El catálogo de 11,000 productos procede del trabajo previo de reducción para documentación; la presente actualización incorpora principalmente asociaciones de proveedores, listas de deseos, componentes de direcciones y sus eventos de auditoría. No se agregaron registros artificiales para alcanzar 48 componentes de dirección ni dos reembolsos monetarios.

## 4. Trazabilidad y auditoría

- **Caso 1:** vista `vw_trazabilidad_caso1`.
- **Caso 2:** vista `vw_trazabilidad_caso2`.
- **Caso 3:** vista `vw_practica04_caso_3` — 26 movimientos (`80016`–`80041`).
- **Caso 4:** vista `vw_practica04_caso_4` — 21 movimientos (`80042`–`80062`).
- **Caso 5:** vista `vw_practica04_caso_5` — 13 movimientos (`80063`–`80075`).

La tabla `tb_logs` conserva eventos de creación, actualización y eliminación, así como registros de lectura cuando fueron auditados. Sus columnas `table_name` y `record_id` identifican lógicamente el objeto auditado, **pero no constituyen claves foráneas**. El diagrama permite mostrar u ocultar **24 enlaces lógicos de auditoría**, independientes de las **36 claves foráneas reales**.

Los valores de `db_user` registrados por los triggers pueden reflejar el definidor o contexto de ejecución (por ejemplo, `root@localhost`); por sí solos no demuestran qué cuenta inició originalmente cada operación.

## 5. Documentación interactiva

Los dos proyectos fueron **actualizados y publicados en GitHub Pages** a partir del respaldo definitivo del 6 de diciembre de 2026, conservando sus funcionalidades de navegación e interacción. La publicación corresponde al commit `f6eff1c` en la rama `master`.

- [**Diagrama Entidad-Relación Extendido (MERE)**](https://jeysi06.github.io/Practicas_BDN_240234/practica04/docs/Diagrama_ER_Interactivo/)
- [**Diccionario de Datos**](https://jeysi06.github.io/Practicas_BDN_240234/practica04/docs/Diccionario_Datos/)

Los archivos principales se encuentran en `practica04/docs/Diagrama_ER_Interactivo/index.html` y `practica04/docs/Diccionario_Datos/index.html`. Ambos proyectos incluyen un archivo `data/schema.json` con su información estructurada.

> **Estado de publicación:** la documentación definitiva ya se subió a `master` y el Diccionario de Datos actualizado fue comprobado en GitHub Pages. Si el navegador muestra valores anteriores, recarga con **Ctrl + F5**. Al abrir `index.html` directamente desde GitHub se muestra el código; para usar la interfaz se debe ingresar mediante GitHub Pages o abrir el archivo localmente.

## 6. Consultas de verificación

```sql
-- Auditoría de los cinco casos
SELECT * FROM db_test_7b.vw_trazabilidad_caso1;
SELECT * FROM db_test_7b.vw_trazabilidad_caso2;
SELECT * FROM db_test_7b.vw_practica04_caso_3 ORDER BY log_ID;
SELECT * FROM db_test_7b.vw_practica04_caso_4 ORDER BY log_ID;
SELECT * FROM db_test_7b.vw_practica04_caso_5 ORDER BY log_ID;

-- Conteos de los datos de prueba incorporados
SELECT COUNT(*) FROM db_test_7b.tbd_products_users_providers;
SELECT COUNT(DISTINCT user_ID) FROM db_test_7b.tbd_products_users_providers;
SELECT COUNT(*) FROM db_test_7b.tbd_users_wishlist_products;
SELECT COUNT(*) FROM db_test_7b.tbd_address_components;
SELECT COUNT(*) FROM db_test_7b.tb_payment_methods;
SELECT COUNT(*) FROM db_test_7b.tb_logs;

-- Estados de las órdenes
SELECT fulfillment_status, COUNT(*) AS total
FROM db_test_7b.tb_orders
WHERE ID IN (3, 4, 5, 6, 7, 8, 9)
GROUP BY fulfillment_status;
```

## 7. Resultados y consideraciones

Los cinco casos permiten comprobar los flujos de compra, pago, entrega, reclamación, reembolso y cancelación, junto con su trazabilidad. Las incorporaciones de proveedores y listas de deseos son **datos simulados para fines académicos**; no representan relaciones comerciales reales ni acciones confirmadas de los usuarios.

Un pago rechazado no equivale a una deuda saldada. Una reclamación resuelta mediante reemplazo no implica un segundo reembolso monetario y un cupón activo no demuestra devolución de saldo.

**Respaldo de referencia:** `respaldo_db_test_7b_final_061226.sql` (6 de diciembre de 2026, exportación finalizada a las 09:49:23). Se recomienda conservarlo de forma privada: puede incluir datos de usuarios y definiciones internas del servidor. La documentación publicada en GitHub Pages no requiere exponer el respaldo SQL completo.
