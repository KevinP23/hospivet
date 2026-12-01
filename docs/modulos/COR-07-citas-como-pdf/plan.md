# Plan — COR-07 Pantallas de Citas iguales al PDF

| Campo | Valor |
|---|---|
| Estado | Cerrado (pruebas aprobadas por el responsable el 2026-11-30) |
| Versión | 1 |
| Fecha | 2026-11-30 |
| Origen | Revisión de R05 del 2026-11-30: error E1 y diferencias D1 a D13 entre las pantallas de *Citas* y sus mockups |
| Requisitos | R5.1–R5.4 (sin cambios de reglas) |
| Fuente | `Iteracion5_Hospivet.pdf`, págs. 99 (Registrar cita), 104 (Modificar cita), 109 (Cancelar cita), 114–115 (Consultar citas del veterinario) y SD-09 a SD-11 |
| Módulos afectados | R05 Citas (solo las pantallas); el ajuste de E1 en `main.css` alcanza a todos los calendarios y relojes |

**Regla de este plan:** indicación del docente (D-19): lo que está en el PDF tiene que estar en las pantallas y no se puede agregar nada. Indicación del responsable (D-25): se mantiene lo que hace falta para llegar a las pantallas del PDF y todo tiene que seguir funcionando.

## 1. Error y diferencias, con la decisión del responsable

| ID | Hoy en la aplicación | En el PDF | Decisión |
|---|---|---|---|
| E1 | El mensaje bajo *Fecha* y *Hora* se monta sobre el campo: el contenedor del calendario mide 32 px y la caja 47 px. | Debajo del campo. | Corregir en `main.css` para todos los calendarios y relojes. |
| D1 | Etiquetas al lado de los campos en *Consultar citas* y *Cancelar cita*. | Encima. | Encima. |
| D2 | Sin citas desaparece la tabla; al cargar se ve "Sin Datos". | Títulos de la tabla y debajo la franja (pág. 115). | Igual que el PDF. |
| D3 | Fechas "1/12/2026". | "30/09/2026". | DD/MM/AAAA. |
| D4 | Botón *Registrar cita* y columna *Acciones* (*Modificar*, *Cancelar*). | No están. | **Se mantienen** (son el camino a las otras pantallas); los dos botones quedan en una sola fila. |
| D5 | Asteriscos en *Registrar* y *Modificar*. | Sin asteriscos. | Quitarlos. |
| D6 | Campo extra *Observaciones*. | No existe. | Quitarlo de la pantalla; la base lo sigue aceptando vacío. |
| D7 | *Veterinario* muestra el usuario ("kpinto"). | Nombre ("Dra. Ana Ibáñez"). | Nombre y apellido del veterinario de la sesión. |
| D8 | Textos dentro de los campos ("Seleccione un cliente", etc.). | Vacíos. | Quitarlos. |
| D9 | Bajo el campo vacío: "Seleccione el cliente", "Seleccione fecha y hora", "Complete el motivo", etc. | "Campo obligatorio" (como COR-04 y COR-05). | "Campo obligatorio". |
| D10 | Aviso "Cita registrada correctamente". | SD-09: "Cita registrada". | "Cita registrada". |
| D11 | *Buscar cita registrada* de solo lectura y *Buscar cita* deshabilitado. | Se busca la cita por su código (pág. 104). | Se escribe el código (por ejemplo `CITA-00031`) y *Buscar cita* la carga; solo encuentra citas programadas; si no existe: "Cita no encontrada". |
| D12 | Aviso "Cambios de la cita guardados". | SD-10: "Cita modificada". | "Cita modificada". |
| D13 | Aviso "Cita cancelada correctamente" y ninguno al volver sin confirmar. | SD-11: "Cita cancelada" y "Cancelación anulada; la cita se mantiene". | Usar los dos textos del SD-11. |

Nota: "Cita no encontrada" no está en el PDF; hace falta para que la búsqueda de la pág. 104 informe un código que no existe (mismo criterio que "Producto no encontrado").

## 2. Criterios de aceptación

| ID | Criterio verificable |
|---|---|
| CA-01 | *Consultar citas*: "Filtrar por día" encima del campo, fechas DD/MM/AAAA, *Modificar* y *Cancelar* en una fila; sin citas, títulos de la tabla y la franja "No hay citas registradas para la fecha seleccionada" (pág. 115). |
| CA-02 | *Registrar cita*: sin asteriscos, sin *Observaciones*, sin textos dentro de los campos y con el nombre del veterinario; vacía, "Complete los campos obligatorios" y "Campo obligatorio" debajo de cada campo (también de *Fecha* y *Hora*, sin montarse); horario ocupado como la pág. 99; al guardar, "Cita registrada". |
| CA-03 | *Modificar cita*: buscar por código carga cliente, mascota, servicio, fecha y hora; un código inexistente muestra "Cita no encontrada"; horario ocupado como la pág. 104; al guardar, "Cita modificada". |
| CA-04 | *Cancelar cita*: etiquetas encima y fecha DD/MM/AAAA (pág. 109); *Volver al listado* muestra "Cancelación anulada; la cita se mantiene" y la cita sigue programada; *Sí, cancelar cita* muestra "Cita cancelada". |

## 3. Cambios

- `frontend/src/views/citas/CitasView.vue`: formularios con etiquetas encima, tabla siempre visible con la franja de lista vacía, fecha DD/MM/AAAA, acciones en una fila, `hide-required-asterisk`, sin *Observaciones*, nombre del veterinario, campos sin textos de ayuda, "Campo obligatorio", búsqueda de la cita por código en *Modificar*, avisos de SD-09 a SD-11 y formulario limpio al abrir *Registrar*.
- `frontend/src/styles/main.css`: el contenedor de calendarios y relojes toma el alto de su caja (E1); acciones de la tabla en una fila.
- Sin cambios en el backend ni en la base de datos.
- Documentación: R05 (plan, pruebas y revisiones), decisión D-26 y comparación con las interfaces.

## 4. Tareas

- [x] T1 Cambios en `CitasView.vue` y `main.css`.
- [x] T2 Verificar CA-01 a CA-04 en la aplicación (y que *Reportes* siga viéndose bien con el ajuste de E1).
- [x] T3 Actualizar R05, `decisiones.md` y `comparacion-interfaces-iteracion5.md`.
