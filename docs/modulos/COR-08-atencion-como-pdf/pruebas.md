# Pruebas manuales — COR-08 Pantallas de Atención médica iguales al PDF

Entorno: backend en `http://localhost:8080`, frontend en `http://127.0.0.1:5173/`, base PostgreSQL local, sesión de veterinario. Comparar con `Iteracion5_Hospivet.pdf`, págs. 171–172, 177, 182 y 187.

Resultado de la revisión del responsable: `Aprobado` · `Observado` · `Rechazado`.

## Resumen

| Caso | Criterio | Verificación previa | Revisión del responsable |
|---|---|---|---|
| CP-COR08-01 | CA-01 | Correcto (2026-11-30) | Aprobado (2026-11-30) |
| CP-COR08-02 | CA-02 | Correcto (2026-11-30) | Aprobado (2026-11-30) |
| CP-COR08-03 | CA-03 | Correcto (2026-11-30) | Aprobado (2026-11-30) |

## Casos

### CP-COR08-01 · Consultar historial
- **Criterio:** CA-01 (D2, D3, D6)
- **Pasos:** 1. *Atención médica* → *Consultar historial*. 2. Buscar una mascota sin registros (Michi — Luis Mamani). 3. Buscar Firulais — Ana Rojas.
- **Resultado esperado:** "Buscar mascota" encima del campo y sin texto dentro; 2 → franja "Sin historial previo" como la pág. 172; 3 → filas con fecha DD/MM/AAAA, diagnóstico, tratamiento y receta.
- **Verificación previa:** 2026-11-30 · Correcto.
- **Revisión del responsable:** Aprobado (2026-11-30)
- **Observaciones (funcionamiento y visual):**

### CP-COR08-02 · Formularios
- **Criterio:** CA-02 (D3, D4, D5, D7)
- **Pasos:** 1. Abrir *Registrar diagnóstico*, *Registrar tratamiento* y *Registrar receta*. 2. En diagnóstico, elegir Firulais y abrir *Atención médica*. 3. En tratamiento, escribir en *Tratamiento indicado*.
- **Resultado esperado:** sin asteriscos ni textos dentro de los campos; 2 → opciones como `CITA-00033 — 01/12/2026 18:00` y `AT-00014 — 30/11/2026`; 3 → misma letra que los demás campos.
- **Verificación previa:** 2026-11-30 · Correcto · con una cita temporal (CITA-00033) que se canceló después.
- **Revisión del responsable:** Aprobado (2026-11-30)
- **Observaciones (funcionamiento y visual):**

### CP-COR08-03 · Mensajes y guardado sin cambios
- **Criterio:** CA-03
- **Pasos:** Repetir CP-R08-02 a CP-R08-10.
- **Resultado esperado:** "Ingrese un diagnóstico", "Diagnóstico guardado", "Ingrese un tratamiento", "Tratamiento guardado", "Complete medicamento y dosis" y "Receta guardada", como antes.
- **Verificación previa:** 2026-11-30 · Correcto · COR-08 solo cambió la presentación; los 12 casos de R08 se comprobaron el mismo día (AT-00014 de Firulais) y se revisaron los mensajes de campo vacío después del cambio.
- **Revisión del responsable:** Aprobado (2026-11-30)
- **Observaciones (funcionamiento y visual):**
