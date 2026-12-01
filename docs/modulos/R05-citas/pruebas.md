# Pruebas manuales — R05 Gestión de citas

Entorno: backend en `http://localhost:8080`, frontend en `http://127.0.0.1:5173/`, sesión de veterinario iniciada, cliente `Ana Rojas` con la mascota `Firulais` y otro cliente con su propia mascota, módulo *Citas*.

## Resumen

| Caso | Criterio | Verificación previa | Revisión del responsable |
|---|---|---|---|
| CP-R05-01 | CA-08, CA-09 | Correcto (2026-11-30) | Aprobado (2026-11-30) |
| CP-R05-02 | CA-01 | Correcto (2026-11-30) | Aprobado (2026-11-30) |
| CP-R05-03 | CA-02 | Correcto (2026-11-30) | Aprobado (2026-11-30) |
| CP-R05-04 | CA-04 | Correcto (2026-11-30) | Aprobado (2026-11-30) |
| CP-R05-05 | CA-03 | Correcto (2026-11-30) | Aprobado (2026-11-30) |
| CP-R05-06 | CA-05 | Correcto (2026-11-30) | Aprobado (2026-11-30) |
| CP-R05-07 | CA-07 | Correcto (2026-11-30) | Aprobado (2026-11-30) |
| CP-R05-08 | CA-06, CA-10 | Correcto (2026-11-30) | Aprobado (2026-11-30) |
| CP-R05-09 | CA-11 | Correcto (2026-11-30) | Aprobado (2026-11-30) |

## Casos

### CP-R05-01 · Listado y día sin citas
- **Requisito / criterio:** R5.4 / CA-08, CA-09
- **Pasos:** 1. Abrir *Citas*. 2. Elegir un día sin citas y presionar *Filtrar citas*.
- **Resultado esperado:** el filtro inicia en la fecha de hoy; para el día sin citas aparece "No hay citas registradas para la fecha seleccionada" y la fecha elegida se conserva.
- **Verificación previa:** 2026-11-30 · Correcto · el filtro inicia en 30/11/2026; sin citas aparece "No hay citas registradas para la fecha seleccionada" y la fecha se conserva. Diferencias con el mockup (págs. 114–115): la etiqueta "Filtrar por día" va al lado del campo (PDF: encima); sin citas desaparece la tabla entera (PDF: se ve la fila de títulos y debajo la franja) y mientras carga se ve un instante "Sin Datos"; además están el botón *Registrar cita* en la cabecera y la columna *Acciones*, que el mockup no tiene.
- **Revisión del responsable:** Aprobado (2026-11-30)
- **Observaciones (funcionamiento y visual):**

### CP-R05-02 · Mascotas del cliente
- **Requisito / criterio:** R5.1.1 / CA-01
- **Pasos:** 1. *Registrar cita*. 2. Abrir *Mascota* sin cliente. 3. Elegir `Ana Rojas` y abrir *Mascota*. 4. Cambiar a otro cliente.
- **Resultado esperado:** 2 → selector deshabilitado. 3 → solo `Firulais`. 4 → la mascota elegida se limpia y aparecen las del otro cliente.
- **Verificación previa:** 2026-11-30 · Correcto · sin cliente el selector de mascota está bloqueado; con Ana Rojas solo aparece Firulais; al cambiar a Luis Mamani la mascota se limpia y aparecen Michi y Pelusa. Diferencias con el mockup (pág. 99): asteriscos, textos dentro de los campos ("Seleccione un cliente", "Seleccione una mascota", "Seleccione el servicio"), campo extra *Observaciones* y *Veterinario* muestra el usuario "kpinto" (PDF: nombre del veterinario).
- **Revisión del responsable:** Aprobado (2026-11-30)
- **Observaciones (funcionamiento y visual):**

### CP-R05-03 · Campos obligatorios
- **Requisito / criterio:** R5.1.2 / CA-02
- **Pasos:** 1. Elegir solo cliente y mascota. 2. Presionar *Registrar cita*.
- **Resultado esperado:** "Complete los campos obligatorios" y "Campo obligatorio" bajo cada campo vacío (COR-07); cliente y mascota se conservan.
- **Verificación previa:** 2026-11-30 · Correcto · alerta "Complete los campos obligatorios"; cliente y mascota se conservan. Diferencias: bajo los campos dice "Seleccione el servicio solicitado", "Seleccione fecha y hora" y "Complete el motivo" (en los demás formularios corregidos: "Campo obligatorio") y el mensaje de *Fecha* y *Hora* se monta sobre el propio campo (error visual).
- **Revisión del responsable:** Aprobado (2026-11-30)
- **Observaciones (funcionamiento y visual):**

### CP-R05-04 · Registrar cita
- **Requisito / criterio:** R5.1.5 / CA-04
- **Pasos:** 1. Cliente `Ana Rojas`, mascota `Firulais`, servicio *Consulta general*, fecha de mañana, hora `10:00`, motivo `Control anual`. 2. Registrar. 3. Filtrar el día de mañana.
- **Resultado esperado:** "Cita registrada" (COR-07); la cita aparece a las 10:00 en estado *Programada*.
- **Verificación previa:** 2026-11-30 · Correcto · Ana Rojas, Firulais, Consulta general, 01/12/2026 15:00 (a las 10:00 ya había una cita de la semilla): aparece a las 15:00 *Programada*. Diferencias: el aviso dice "Cita registrada correctamente" (SD-09: "Cita registrada") y la fecha de la tabla sale "1/12/2026" (PDF: dos dígitos, "30/09/2026").
- **Revisión del responsable:** Aprobado (2026-11-30)
- **Observaciones (funcionamiento y visual):**

### CP-R05-05 · Horario ocupado
- **Requisito / criterio:** R5.1.3–4 / CA-03
- **Pasos:** 1. Registrar otra cita para mañana a las `10:00` con otro cliente. 2. Repetir con la hora `10:15`.
- **Resultado esperado:** 1 → "Horario no disponible, seleccione otro" y los datos se conservan. 2 → también "Horario no disponible, seleccione otro", porque se solapa con la cita de 30 min (D-11).
- **Verificación previa:** 2026-11-30 · Correcto · a las 10:00 y a las 10:15 (choca con la cita de la semilla de las 10:00): "Horario no disponible, seleccione otro" en la alerta y bajo *Hora*, como la pág. 99, y los datos se conservan.
- **Revisión del responsable:** Aprobado (2026-11-30)
- **Observaciones (funcionamiento y visual):**

### CP-R05-06 · Modificar cita
- **Requisito / criterio:** R5.2 / CA-05
- **Pasos:** 1. *Modificar* en la cita de las 10:00. 2. Cambiar la hora a `11:00` y guardar. 3. Modificarla otra vez a una hora ya ocupada.
- **Resultado esperado:** 2 → "Cita modificada" (COR-07) y aparece a las 11:00. 3 → "Horario no disponible, seleccione otro".
- **Verificación previa:** 2026-11-30 · Correcto · pasa a las 11:00 con "Cambios de la cita guardados"; a las 10:00 muestra "Horario no disponible, seleccione otro". Diferencias con el mockup (pág. 104) y SD-10: *Buscar cita registrada* es solo lectura y *Buscar cita* está deshabilitado (PDF: se busca la cita por su código), asteriscos y el aviso (SD-10: "Cita modificada").
- **Revisión del responsable:** Aprobado (2026-11-30)
- **Observaciones (funcionamiento y visual):**

### CP-R05-07 · No confirmar cancelación
- **Requisito / criterio:** R5.3.3 / CA-07
- **Pasos:** 1. *Cancelar* en una cita programada. 2. *Volver al listado*.
- **Resultado esperado:** "Cancelación anulada; la cita se mantiene" (COR-07) y la cita sigue *Programada*.
- **Verificación previa:** 2026-11-30 · Correcto · *Volver al listado* deja la cita *Programada*. Diferencias con el mockup (pág. 109) y SD-11: etiquetas al lado de los campos (PDF: encima), fecha "1/12/2026, 11:00" (PDF: "30/09/2026, 10:00") y no aparece el aviso "Cancelación anulada; la cita se mantiene" (SD-11, paso 10).
- **Revisión del responsable:** Aprobado (2026-11-30)
- **Observaciones (funcionamiento y visual):**

### CP-R05-08 · Cancelar cita y liberar horario
- **Requisito / criterio:** R5.3.1–2, R5.3.4 / CA-06, CA-10
- **Pasos:** 1. *Cancelar* en la cita de las 11:00 y confirmar con *Sí, cancelar cita*. 2. Registrar una nueva cita mañana a las `11:00`.
- **Resultado esperado:** 1 → "Cita cancelada" (COR-07); queda *Cancelada*, sin botones de acción. 2 → se registra sin conflicto.
- **Verificación previa:** 2026-11-30 · Correcto · "Cita cancelada correctamente", queda *Cancelada* sin botones; a las 11:00 se registró otra cita sin conflicto (después se canceló). Diferencia con SD-11: el aviso dice "Cita cancelada".
- **Revisión del responsable:** Aprobado (2026-11-30)
- **Observaciones (funcionamiento y visual):**

### CP-R05-09 · Cita en fecha pasada
- **Requisito / criterio:** CA-11 (D-10)
- **Pasos:** 1. Abrir el calendario de *Registrar cita*. 2. Elegir hoy con una hora que ya pasó y registrar.
- **Resultado esperado:** 1 → los días anteriores están deshabilitados. 2 → "Seleccione una fecha y hora futuras"; no se guarda.
- **Verificación previa:** 2026-11-30 · Correcto · el calendario no deja elegir días anteriores a hoy; una cita hoy a las 00:30 se rechaza con "Seleccione una fecha y hora futuras".
- **Revisión del responsable:** Aprobado (2026-11-30)
- **Observaciones (funcionamiento y visual):**
