# Plan — COR-06 Pantallas de Inventario iguales al PDF

| Campo | Valor |
|---|---|
| Estado | Cerrado (pruebas aprobadas por el responsable el 2026-11-30) |
| Versión | 1 |
| Fecha | 2026-11-30 |
| Origen | Revisión de R04 del 2026-11-30: diferencias D1 a D13 entre las pantallas de *Inventario* y sus mockups |
| Requisitos | R4.1–R4.4 (sin cambios de funcionamiento) |
| Fuente | `Iteracion5_Hospivet.pdf`, págs. 76–77 (Consultar inventario), 82–83 (Agregar producto), 88 (Eliminar producto), 93–94 (Actualizar stock) y SD-06 a SD-08 |
| Módulos afectados | R04 Inventario (solo las pantallas) |

**Regla de este plan:** indicación del docente (D-19): lo que está en el PDF tiene que estar en las pantallas y no se puede agregar nada.

## 1. Diferencias, con la decisión del responsable

| ID | Hoy en la aplicación | En el PDF | Decisión |
|---|---|---|---|
| D1 | Filtro extra *Categoría* en *Consultar inventario*. | Solo *Buscar producto*. | Quitarlo. La búsqueda por nombre o código sigue igual. |
| D2 | Botón *Agregar producto* y columna *Acciones* (*Stock*, *Eliminar*). | No están en el mockup. | **Se mantienen** (indicación del responsable): son el único camino a las otras tres pantallas del PDF. |
| D3 | Código `PRD-…` debajo del nombre. | Solo el nombre. | Quitarlo del listado. |
| D4 | Estado como etiqueta de color. | Texto simple. | Texto simple. |
| D5 | Etiquetas al lado de los campos en *Consultar inventario*, *Actualizar stock* y *Eliminar producto*. | Encima del campo. | Encima. |
| D6 | "No hay productos registrados" como texto gris pequeño. | Franja verde a todo el ancho con el texto en negrita (pág. 77). | Igual que el PDF. |
| D7 | Asteriscos en *Agregar producto*. | Sin asteriscos. | Quitarlos. |
| D8 | Bajo el campo vacío: "Complete los campos obligatorios". | "Campo obligatorio" (pág. 83); con obligatorios vacíos solo se marcan esos campos. | Igual que el PDF. |
| D9 | Aviso "Producto guardado en el inventario". | SD-06: "Producto agregado". | "Producto agregado". |
| D10 | "Cantidad inválida" solo en la alerta. | También bajo *Nueva cantidad* (pág. 93). | Mostrarlo también bajo el campo. |
| D11 | El buscador de *Actualizar stock* muestra solo el nombre; con varias coincidencias aparece un selector extra *Coincidencias*; *Nueva cantidad* vacía y gris sin producto. | "AMX-250 — Amoxicilina 250 mg"; sin campo extra; "—" (pág. 94). | Formato "código — nombre"; las coincidencias se sugieren dentro del mismo buscador; "—" en *Nueva cantidad* sin producto. |
| D12 | Aviso "Existencia actualizada correctamente". | SD-08: "Stock actualizado". | "Stock actualizado". |
| D13 | Aviso "Producto eliminado del inventario" y ninguno al cancelar. | SD-07: "Producto eliminado del listado activo" y "Operación cancelada; el producto se conserva". | Usar los dos textos del SD-07. |

Encontrado al probar: el navegador mostraba su propio globo "El valor debe ser superior o igual a 0" con precios negativos e impedía ver "Precio o cantidad inválidos". Se desactiva la validación propia del navegador en ese formulario (`novalidate`).

## 2. Criterios de aceptación

| ID | Criterio verificable |
|---|---|
| CA-01 | *Consultar inventario* tiene solo *Buscar producto* (etiqueta encima), *Buscar*, *Agregar producto* y la tabla Producto, Categoría, Precio, Existencia, Estado (texto simple) y Acciones; sin coincidencias, la franja "No hay productos registrados" de la pág. 77. |
| CA-02 | *Agregar producto* sin asteriscos; con obligatorios vacíos, alerta "Complete los campos obligatorios" y "Campo obligatorio" solo bajo esos campos (pág. 83); con todo lleno y precio `-15`, "Precio o cantidad inválidos" en la alerta y bajo *Precio en Bs* (pág. 82); al guardar, "Producto agregado". |
| CA-03 | *Actualizar stock* con etiquetas encima; el buscador muestra "código — nombre" y sugiere las coincidencias en el mismo campo; "Cantidad inválida" en la alerta y bajo el campo (pág. 93); "Producto no encontrado" con "—" en *Existencia actual* y *Nueva cantidad* (pág. 94); al guardar, "Stock actualizado". |
| CA-04 | *Eliminar producto* con etiquetas encima (pág. 88); al cancelar, "Operación cancelada; el producto se conserva"; al confirmar, "Producto eliminado del listado activo". |

## 3. Cambios

- `frontend/src/views/inventario/InventarioView.vue`: sin filtro de categoría ni código en el listado, estado como texto, formularios con etiquetas encima, franja de lista vacía, `hide-required-asterisk` y `novalidate` en *Agregar producto*, "Campo obligatorio" con prioridad sobre "Precio o cantidad inválidos", buscador con sugerencias (`el-autocomplete`) en formato "código — nombre", "Cantidad inválida" bajo el campo, "—" sin producto y los avisos de SD-06 a SD-08.
- `frontend/src/styles/main.css`: estilo de la franja de lista vacía; se quitan los estilos que ya no se usan (`.inventory-search`, `.stock-status`).
- Sin cambios en el backend ni en la base de datos.
- Documentación: R04 (plan, pruebas y revisiones), decisión D-25 y comparación con las interfaces.

## 4. Tareas

- [x] T1 Cambios en `InventarioView.vue` y `main.css`.
- [x] T2 Verificar CA-01 a CA-04 en la aplicación.
- [x] T3 Actualizar R04, `decisiones.md` y `comparacion-interfaces-iteracion5.md`.
