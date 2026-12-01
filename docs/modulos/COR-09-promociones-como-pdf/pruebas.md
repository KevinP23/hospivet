# Pruebas manuales — COR-09 Pantallas de Promociones iguales al PDF

Entorno: backend en `http://localhost:8080`, frontend en `http://127.0.0.1:5173/`, base PostgreSQL local, sesión de veterinario. Comparar con `Iteracion5_Hospivet.pdf`, págs. 192–193, 199, 204–205 y 210.

Resultado de la revisión del responsable: `Aprobado` · `Observado` · `Rechazado`.

## Resumen

| Caso | Criterio | Verificación previa | Revisión del responsable |
|---|---|---|---|
| CP-COR09-01 | CA-01, CA-02 | Correcto (2026-11-30) | Aprobado (2026-12-01) |
| CP-COR09-02 | CA-03 | Correcto (2026-11-30) | Aprobado (2026-12-01) |
| CP-COR09-03 | CA-04 | Correcto (2026-11-30) | Aprobado (2026-12-01) |

## Casos

### CP-COR09-01 · Aspecto de Editar promoción
- **Criterio:** CA-01, CA-02 (D3, D4, D5)
- **Pasos:** 1. Crear una promoción de 20 % con *Consulta general*. 2. *Editar* desde el listado. 3. Abrir *Buscar promoción* y escribir `cachorros`.
- **Resultado esperado:** 2 → *Buscar promoción* muestra solo el código, el porcentaje "20" a la izquierda y "Consulta general" con letra normal (pág. 199). 3 → aparece `PROM-00005 — Vacunas para cachorros`.
- **Verificación previa:** 2026-11-30 · Correcto · con PROM-00007 (eliminada después).
- **Revisión del responsable:** Aprobado (2026-12-01)
- **Observaciones (funcionamiento y visual):**

### CP-COR09-02 · Alerta de vigencia
- **Criterio:** CA-03 (D6)
- **Pasos:** 1. Fecha de fin 29/11/2026 → *Guardar cambios*. 2. Además, vaciar el título → guardar.
- **Resultado esperado:** 1 → "Vigencia inválida: la fecha de fin debe ser posterior al inicio." y "Fin posterior al inicio" bajo el campo, como la pág. 199. 2 → "Datos inválidos", con "Campo obligatorio" bajo *Título*.
- **Verificación previa:** 2026-11-30 · Correcto.
- **Revisión del responsable:** Aprobado (2026-12-01)
- **Observaciones (funcionamiento y visual):**

### CP-COR09-03 · Funcionamiento sin cambios
- **Criterio:** CA-04
- **Pasos:** Restaurar los datos y *Guardar cambios*; repetir los casos de R09.
- **Resultado esperado:** "Promoción actualizada" y los demás avisos de SD-26 a SD-29, como antes.
- **Verificación previa:** 2026-11-30 · Correcto · "Promoción actualizada" con el porcentaje en 20; los 14 casos de R09 se comprobaron el mismo día antes del cambio (PROM-00006).
- **Revisión del responsable:** Aprobado (2026-12-01)
- **Observaciones (funcionamiento y visual):**
