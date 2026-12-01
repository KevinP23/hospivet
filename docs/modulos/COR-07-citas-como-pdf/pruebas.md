# Pruebas manuales — COR-07 Pantallas de Citas iguales al PDF

Entorno: backend en `http://localhost:8080`, frontend en `http://127.0.0.1:5173/`, base PostgreSQL local, sesión de veterinario. Comparar con `Iteracion5_Hospivet.pdf`, págs. 99, 104, 109, 114–115 y SD-09 a SD-11.

Resultado de la revisión del responsable: `Aprobado` · `Observado` · `Rechazado`.

## Resumen

| Caso | Criterio | Verificación previa | Revisión del responsable |
|---|---|---|---|
| CP-COR07-01 | CA-01 | Correcto (2026-11-30) | Aprobado (2026-11-30) |
| CP-COR07-02 | CA-02 | Correcto (2026-11-30) | Aprobado (2026-11-30) |
| CP-COR07-03 | CA-03 | Correcto (2026-11-30) | Aprobado (2026-11-30) |
| CP-COR07-04 | CA-04 | Correcto (2026-11-30) | Aprobado (2026-11-30) |

## Casos

### CP-COR07-01 · Consultar citas
- **Criterio:** CA-01 (D1, D2, D3, D4)
- **Pasos:** 1. Abrir *Citas* en un día sin citas. 2. Filtrar un día con citas.
- **Resultado esperado:** 1 → títulos de la tabla y la franja "No hay citas registradas para la fecha seleccionada" (pág. 115). 2 → fechas "01/12/2026" y *Modificar* / *Cancelar* en una fila.
- **Verificación previa:** 2026-11-30 · Correcto · igual que las págs. 114–115, más el botón *Registrar cita* y la columna *Acciones* (D4, se mantienen).
- **Revisión del responsable:** Aprobado (2026-11-30)
- **Observaciones (funcionamiento y visual):**

### CP-COR07-02 · Registrar cita
- **Criterio:** CA-02 (E1, D5 a D10)
- **Pasos:** 1. *Registrar cita* y pulsar *Registrar cita* sin datos. 2. *Cancelar* y volver a abrir. 3. Ana Rojas, Firulais, Consulta general, mañana 10:00 (ocupado), motivo `Control anual`; registrar. 4. Cambiar a una hora libre y registrar.
- **Resultado esperado:** 1 → "Complete los campos obligatorios" y "Campo obligatorio" debajo de cada campo, sin montarse sobre *Fecha* ni *Hora*; sin asteriscos, sin *Observaciones*, *Veterinario* con el nombre. 2 → formulario limpio. 3 → como la pág. 99. 4 → "Cita registrada".
- **Verificación previa:** 2026-11-30 · Correcto · con 01/12/2026 10:00 (cita de la semilla) y luego 15:00 (CITA-00031).
- **Revisión del responsable:** Aprobado (2026-11-30)
- **Observaciones (funcionamiento y visual):**

### CP-COR07-03 · Modificar cita
- **Criterio:** CA-03 (D5, D11, D12)
- **Pasos:** 1. *Modificar* en una cita programada. 2. Escribir `CITA-99999` y *Buscar cita*. 3. Escribir el código de la cita (sirve en minúsculas) y *Buscar cita*. 4. Hora ocupada → *Guardar cambios*. 5. Hora libre → guardar. 6. En otra cita, borrar la hora y guardar.
- **Resultado esperado:** 2 → "Cita no encontrada" y campos vacíos. 3 → carga cliente y mascota, servicio, fecha y hora. 4 → como la pág. 104. 5 → "Cita modificada". 6 → "Complete los campos obligatorios" y "Campo obligatorio" bajo *Hora*; no se guarda.
- **Verificación previa:** 2026-11-30 · Correcto · `cita-00031` cargó Ana Rojas — Firulais; 10:00 ocupado; 16:00 guardado; con CITA-00023 sin hora no se guardó (sigue a las 10:00).
- **Revisión del responsable:** Aprobado (2026-11-30)
- **Observaciones (funcionamiento y visual):**

### CP-COR07-04 · Cancelar cita
- **Criterio:** CA-04 (D1, D3, D13)
- **Pasos:** 1. *Cancelar* en una cita programada. 2. *Volver al listado*. 3. *Cancelar* otra vez y *Sí, cancelar cita*.
- **Resultado esperado:** 1 → como la pág. 109 (etiquetas encima, "01/12/2026, 16:00"). 2 → "Cancelación anulada; la cita se mantiene" y sigue programada. 3 → "Cita cancelada" y queda *Cancelada*.
- **Verificación previa:** 2026-11-30 · Correcto · con CITA-00031.
- **Revisión del responsable:** Aprobado (2026-11-30)
- **Observaciones (funcionamiento y visual):**
