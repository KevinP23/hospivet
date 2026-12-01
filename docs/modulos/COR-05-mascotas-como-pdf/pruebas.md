# Pruebas manuales — COR-05 Pantalla Registrar mascota igual al PDF

Entorno: backend en `http://localhost:8080`, frontend en `http://127.0.0.1:5173/`, base PostgreSQL local, sesión de veterinario. Comparar con `Iteracion5_Hospivet.pdf`, págs. 70 y 71, y SD-04 (pág. 72).

Resultado de la revisión del responsable: `Aprobado` · `Observado` · `Rechazado`.

## Resumen

| Caso | Criterio | Verificación previa | Revisión del responsable |
|---|---|---|---|
| CP-COR05-01 | CA-01 | Correcto (2026-11-26) | Aprobado (2026-11-26) |
| CP-COR05-02 | CA-02 | Correcto (2026-11-26) | Aprobado (2026-11-26) |
| CP-COR05-03 | CA-03 | Correcto (2026-11-26) | Aprobado (2026-11-26) |
| CP-COR05-04 | CA-04 | Correcto (2026-11-26) | Aprobado (2026-11-26) |

## Casos

### CP-COR05-01 · Aspecto del formulario
- **Criterio:** CA-01 (D1, D3, D5)
- **Pasos:** 1. Abrir *Mascotas* con el formulario vacío.
- **Resultado esperado:** sin asteriscos; la etiqueta dice "Edad"; ningún campo muestra textos de ayuda.
- **Verificación previa:** 2026-11-26 · Correcto · igual que el mockup de la pág. 70 (sin los valores de ejemplo).
- **Revisión del responsable:** Aprobado (2026-11-26)
- **Observaciones (funcionamiento y visual):**

### CP-COR05-02 · Campos obligatorios
- **Criterio:** CA-02 (D2)
- **Pasos:** 1. Elegir propietario, escribir Raza y Peso, dejar vacíos Nombre y Especie. 2. Pulsar *Guardar mascota*.
- **Resultado esperado:** alerta "Complete los campos obligatorios" y "Campo obligatorio" bajo Nombre y Especie, como en la pág. 71.
- **Verificación previa:** 2026-11-26 · Correcto · con Luis Mamani, Mestizo y 4 kg: igual que la pág. 71.
- **Revisión del responsable:** Aprobado (2026-11-26)
- **Observaciones (funcionamiento y visual):**

### CP-COR05-03 · Registro y formulario limpio
- **Criterio:** CA-03 (D4, E1)
- **Pasos:** 1. Registrar una mascota válida. 2. Mirar el formulario unos segundos. 3. Elegir un propietario y pulsar *Cancelar*.
- **Resultado esperado:** aparece "Mascota registrada"; el formulario queda vacío y sin ningún campo en rojo, tanto al guardar como al cancelar.
- **Verificación previa:** 2026-11-26 · Correcto · se registraron Pelusa y Michi (gatos de Luis Mamani); con la primera versión de la corrección el propietario seguía quedando en rojo, se ajustó y con Michi el formulario queda limpio también 3 segundos después; *Cancelar* también lo deja limpio.
- **Revisión del responsable:** Aprobado (2026-11-26)
- **Observaciones (funcionamiento y visual):**

### CP-COR05-04 · Edad y peso inválido sin cambios
- **Criterio:** CA-04
- **Pasos:** 1. Elegir una fecha de nacimiento. 2. Guardar con peso `0` o `-2`.
- **Resultado esperado:** la edad se calcula ("3 años", etc.) y aparece "Edad o peso inválido", como antes de COR-05.
- **Verificación previa:** 2026-11-26 · Correcto · COR-05 no cambió esas reglas; se comprobaron en la revisión de R03 del mismo día (CP-R03-01 y CP-R03-03).
- **Revisión del responsable:** Aprobado (2026-11-26)
- **Observaciones (funcionamiento y visual):**
