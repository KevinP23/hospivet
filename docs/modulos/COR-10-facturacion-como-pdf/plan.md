# Plan — COR-10 Pantallas de Facturación iguales al PDF

| Campo | Valor |
|---|---|
| Estado | Cerrado (pruebas aprobadas por el responsable el 2026-12-01) |
| Versión | 1 |
| Fecha | 2026-12-01 |
| Origen | Revisión de R07 contra el PDF del 2026-12-01: diferencias D1 a D8 |
| Requisitos | R7.1–R7.5 (sin cambios de reglas) |
| Fuente | `Iteracion5_Hospivet.pdf`, págs. 144–145 (Revisar factura), 150 (Editar factura), 155–156 (Generar factura), 161 (Imprimir factura) y 166 (Enviar factura) |
| Módulos afectados | R07 Facturación (solo las pantallas) |

**Regla de este plan:** indicación del docente (D-19): lo que está en el PDF tiene que estar en las pantallas y no se puede agregar nada.

## 1. Diferencias, con la decisión del responsable

| ID | Hoy en la aplicación | En el PDF | Decisión |
|---|---|---|---|
| D1 | Pantalla *Gestión de facturación* (listado con *Generar factura* y acciones). | No existe. | **Se mantiene** (camino a las cinco pantallas). |
| D2 | Textos de ayuda dentro de los campos. | Vacíos. | **Se mantiene**, como en Promociones (D-28). |
| D3 | En las tablas, *Precio unitario* se parte en dos líneas y las columnas no son parejas. | Cuatro columnas parejas. | Columnas del mismo ancho. |
| D4 | "Factura no encontrada" y "Servicio o producto no encontrado" con letra más grande. | Como las págs. 145 y 156. | Igual que el PDF. |
| D5 | Campo extra *Línea del detalle* en *Editar factura*. | No está. | **Se mantiene**: es necesario para editar facturas con varias líneas (D-17). |
| D6 | Montos "80.00" y "49.50" en *Editar factura*. | "80,00". | Con coma; se acepta escribir coma o punto. |
| D7 | Con cantidad inválida la alerta dice "Datos inválidos". | Mockup de la pág. 150: "Cantidad inválida: debe ser numérica y mayor que 0." (el texto de la interfaz y SD-18 dicen "Datos inválidos"). | Como el mockup cuando el único error es la cantidad; con otro error, "Datos inválidos" (mismo criterio que D-28). |
| D8 | En *Generar factura*, el campo *Agregar servicio o producto* queda vacío después de agregar. | Muestra lo agregado ("Consulta general / Vacunación"). | Mostrar lo agregado separado por " / ". |

## 2. Criterios de aceptación

| ID | Criterio verificable |
|---|---|
| CA-01 | Las tablas de *Revisar*, *Generar* e *Imprimir* tienen cuatro columnas parejas; "Factura no encontrada" como la pág. 145. |
| CA-02 | *Editar factura* muestra los montos con coma; con cantidad `-1`, la alerta y el mensaje de la pág. 150; con precio `-5`, "Datos inválidos" y "Precio no negativo"; guardar sigue funcionando. |
| CA-03 | *Generar factura* muestra en *Agregar servicio o producto* lo ya agregado, como la pág. 155. |

## 3. Cambios

- `frontend/src/views/facturacion/FacturacionView.vue`: columnas de igual ancho, franja de "no encontrado" con la letra del PDF, montos con coma en *Editar factura* (se convierten a número al validar y guardar), alerta del mockup para la cantidad inválida y texto de lo agregado en el campo de *Generar factura*.
- Sin cambios en el backend ni en la base de datos.

## 4. Tareas

- [x] T1 Cambios en `FacturacionView.vue`.
- [x] T2 Verificar CA-01 a CA-03 en la aplicación.
- [x] T3 Actualizar R07, `decisiones.md` y `comparacion-interfaces-iteracion5.md`.
