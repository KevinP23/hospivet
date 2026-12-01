# Plan — COR-09 Pantallas de Promociones iguales al PDF

| Campo | Valor |
|---|---|
| Estado | Cerrado (pruebas aprobadas por el responsable el 2026-12-01) |
| Versión | 1 |
| Fecha | 2026-11-30 |
| Origen | Revisión de R09 contra el PDF del 2026-11-30: diferencias D1 a D6 |
| Requisitos | R9.1–R9.4 (sin cambios de reglas) |
| Fuente | `Iteracion5_Hospivet.pdf`, págs. 192–193 (Crear promoción), 199 (Editar promoción), 204–205 (Publicar promoción) y 210 (Eliminar promoción) |
| Módulos afectados | R09 Promociones (solo las pantallas) |

**Regla de este plan:** indicación del docente (D-19): lo que está en el PDF tiene que estar en las pantallas y no se puede agregar nada.

## 1. Diferencias, con la decisión del responsable

| ID | Hoy en la aplicación | En el PDF | Decisión |
|---|---|---|---|
| D1 | Pantalla *Gestión de promociones* (listado con *Crear promoción* y columna *Acciones*). | No existe. | **Se mantiene** (camino a las cuatro pantallas). |
| D2 | Textos de ayuda dentro de los campos ("Código o título", "Seleccione", "Seleccione una promoción"). | Vacíos. | **Se mantiene**: el responsable lo considera una ayuda para el usuario. |
| D3 | Porcentaje "20,00" centrado. | "20" a la izquierda. | Igual que el PDF. |
| D4 | Servicios o productos elegidos como etiquetas grises pequeñas. | Texto normal ("Vacunación"). | Misma letra que los demás campos; se siguen pudiendo elegir varios (D-15). |
| D5 | *Buscar promoción* muestra "PROM-00006 — título". | Solo el código ("PROM-00124"). | Solo el código; la lista sigue mostrando código y título y se busca por cualquiera de los dos. |
| D6 | Al editar con fecha de fin no posterior, la alerta dice "Datos inválidos". | Mockup de la pág. 199: "Vigencia inválida: la fecha de fin debe ser posterior al inicio." (el texto de la interfaz y SD-27 dicen "Datos inválidos"). | Como el mockup cuando el único error es la fecha de fin; con cualquier otro error, "Datos inválidos" (SD-27). |

## 2. Criterios de aceptación

| ID | Criterio verificable |
|---|---|
| CA-01 | *Crear* y *Editar promoción*: porcentaje "20" a la izquierda y los servicios o productos elegidos con letra normal. |
| CA-02 | *Editar promoción*: el buscador muestra solo el código y encuentra la promoción escribiendo parte del código o del título. |
| CA-03 | *Editar promoción* con fecha de fin anterior: alerta "Vigencia inválida: la fecha de fin debe ser posterior al inicio." y "Fin posterior al inicio" bajo el campo (pág. 199); con otro error, "Datos inválidos". |
| CA-04 | Crear, editar, publicar y eliminar siguen funcionando con los mismos avisos. |

## 3. Cambios

- `frontend/src/views/promociones/PromocionesView.vue`: porcentaje sin decimales forzados y alineado a la izquierda, etiquetas de *Aplicar a servicio o producto* con letra normal, buscador con etiqueta de solo código y filtro por código o título, alerta del mockup para la vigencia inválida.
- Sin cambios en el backend ni en la base de datos.

## 4. Tareas

- [x] T1 Cambios en `PromocionesView.vue`.
- [x] T2 Verificar CA-01 a CA-04 en la aplicación.
- [x] T3 Actualizar R09, `decisiones.md` y `comparacion-interfaces-iteracion5.md`.
