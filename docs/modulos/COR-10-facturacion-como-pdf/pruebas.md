# Pruebas manuales — COR-10 Pantallas de Facturación iguales al PDF

Entorno: backend en `http://localhost:8080`, frontend en `http://127.0.0.1:5173/`, base PostgreSQL local, sesión de veterinario. Comparar con `Iteracion5_Hospivet.pdf`, págs. 144–166.

Resultado de la revisión del responsable: `Aprobado` · `Observado` · `Rechazado`.

## Resumen

| Caso | Criterio | Verificación previa | Revisión del responsable |
|---|---|---|---|
| CP-COR10-01 | CA-01 | Correcto (2026-12-01) | Aprobado (2026-12-01) |
| CP-COR10-02 | CA-02 | Correcto (2026-12-01) | Aprobado (2026-12-01) |
| CP-COR10-03 | CA-03 | Correcto (2026-12-01) | Aprobado (2026-12-01) |

## Casos

### CP-COR10-01 · Tablas y factura no encontrada
- **Criterio:** CA-01 (D3, D4)
- **Pasos:** 1. *Revisar* la factura 000014. 2. Buscar `999999`.
- **Resultado esperado:** 1 → cuatro columnas parejas. 2 → títulos de la tabla y la franja "Factura no encontrada" como la pág. 145.
- **Verificación previa:** 2026-12-01 · Correcto.
- **Revisión del responsable:** Aprobado (2026-12-01)
- **Observaciones (funcionamiento y visual):**

### CP-COR10-02 · Editar factura
- **Criterio:** CA-02 (D6, D7)
- **Pasos:** 1. *Editar* la factura 000014. 2. Cantidad `-1` → *Guardar cambios*. 3. Cantidad `1` y precio `-5` → guardar. 4. Precio `80,00` → guardar.
- **Resultado esperado:** 1 → precio "80,00" y descuento "49,50". 2 → "Cantidad inválida: debe ser numérica y mayor que 0." y "Cantidad mayor que 0" bajo el campo (pág. 150). 3 → "Datos inválidos" y "Precio no negativo". 4 → "Factura actualizada"; el total de la 000014 sigue en Bs 415,50.
- **Verificación previa:** 2026-12-01 · Correcto · se guardó con los valores originales, la factura no cambió.
- **Revisión del responsable:** Aprobado (2026-12-01)
- **Observaciones (funcionamiento y visual):**

### CP-COR10-03 · Generar factura
- **Criterio:** CA-03 (D8, D3)
- **Pasos:** 1. *Generar factura*: agregar *Consulta general* y *Vacunación antirrábica*. 2. *Cancelar* sin generar.
- **Resultado esperado:** el campo *Agregar servicio o producto* muestra "Consulta general / Vacunación antirrábica", la tabla tiene cuatro columnas parejas y los totales (Bs 130,00), como la pág. 155.
- **Verificación previa:** 2026-12-01 · Correcto · no se generó ninguna factura.
- **Revisión del responsable:** Aprobado (2026-12-01)
- **Observaciones (funcionamiento y visual):**
