# Pruebas manuales — R03 Registrar mascota

Entorno: backend en `http://localhost:8080`, frontend en `http://127.0.0.1:5173/`, sesión de veterinario iniciada, al menos un cliente registrado, módulo *Mascotas*.

## Resumen

| Caso | Criterio | Verificación previa | Revisión del responsable |
|---|---|---|---|
| CP-R03-01 | CA-01 | Correcto (2026-11-26) | Aprobado (2026-11-26) |
| CP-R03-02 | CA-02 | Correcto (2026-11-26) | Aprobado (2026-11-26) |
| CP-R03-03 | CA-03 | Correcto (2026-11-26) | Aprobado (2026-11-26) |
| CP-R03-04 | CA-03 | Correcto (2026-11-26) | Aprobado (2026-11-26) |
| CP-R03-05 | CA-04 | Correcto con un error (2026-11-26) | Aprobado (2026-11-26) |

## Casos

### CP-R03-01 · Formulario y edad calculada
- **Requisito / criterio:** R3.1.1 / CA-01
- **Pasos:** 1. Abrir *Mascotas*. 2. Elegir una fecha de nacimiento de hace 3 años.
- **Resultado esperado:** *Edad* muestra "3 años" (etiqueta como el mockup, COR-05); el calendario no permite elegir fechas futuras.
- **Verificación previa:** 2026-11-26 · Correcto · con fecha de nacimiento 26/11/2023 el campo de edad muestra "3 años"; el calendario no permite días futuros (`disabled-date`). Diferencias con el mockup (pág. 70): la etiqueta dice "Edad calculada" (PDF: "Edad"), hay asteriscos y textos de ayuda dentro de los campos ("Seleccione un cliente", "Se calcula con la fecha", "Seleccione").
- **Revisión del responsable:** Aprobado (2026-11-26)
- **Observaciones (funcionamiento y visual):**

### CP-R03-02 · Campos obligatorios
- **Requisito / criterio:** R3.1.2–3 / CA-02
- **Pasos:** 1. Escribir solo el Nombre. 2. Presionar *Guardar mascota*.
- **Resultado esperado:** alerta "Complete los campos obligatorios" y "Campo obligatorio" bajo cada campo vacío (COR-05); el nombre se conserva.
- **Verificación previa:** 2026-11-26 · Correcto · solo Nombre: alerta "Complete los campos obligatorios" y "Firulais" se conserva. Diferencia con el mockup (pág. 71): bajo los campos dice "Seleccione el cliente propietario" y "Complete los campos obligatorios"; en el PDF "Campo obligatorio".
- **Revisión del responsable:** Aprobado (2026-11-26)
- **Observaciones (funcionamiento y visual):**

### CP-R03-03 · Peso inválido
- **Requisito / criterio:** R3.1.4–5 / CA-03
- **Pasos:** 1. Llenar propietario, nombre y especie; peso `0`. 2. Guardar. 3. Repetir con peso `-2`.
- **Resultado esperado:** en ambos casos alerta "Edad o peso inválido"; no se guarda.
- **Verificación previa:** 2026-11-26 · Correcto · con peso `0` y con `-2`: alerta "Edad o peso inválido" y el mismo texto bajo *Peso en kg*, como el mockup de la pág. 70; no se guarda.
- **Revisión del responsable:** Aprobado (2026-11-26)
- **Observaciones (funcionamiento y visual):**

### CP-R03-04 · Fecha de nacimiento futura (después de las 20:00)
- **Requisito / criterio:** R3.1.4–5 / CA-03
- **Precondición:** realizar entre las 20:00 y las 23:59 (caso corregido AUD-02).
- **Pasos:** 1. Escribir manualmente en la fecha el día de mañana. 2. Guardar.
- **Resultado esperado:** "Edad o peso inválido"; no se guarda.
- **Verificación previa:** 2026-11-26 · Correcto · el calendario no permite elegir mañana, y el backend rechaza una fecha de nacimiento de mañana enviada directamente (400, "Edad o peso inválido" en `fechaNacimiento`).
- **Revisión del responsable:** Aprobado (2026-11-26)
- **Observaciones (funcionamiento y visual):**

### CP-R03-05 · Registro correcto
- **Requisito / criterio:** R3.1.6–7 / CA-04
- **Pasos:** 1. Propietario `Ana Rojas`, Nombre `Firulais`, Especie `Perro`, Peso `12.5`, Sexo `Macho`. 2. Guardar. 3. Ir a *Citas* → *Registrar cita* y elegir la propietaria.
- **Resultado esperado:** mensaje "Mascota registrada" (SD-04, COR-05) y el formulario queda limpio, sin errores; `Firulais` aparece como mascota de Ana Rojas.
- **Verificación previa:** 2026-11-26 · Correcto con un error · Ana Rojas, Firulais, Perro, 12,5 kg, Macho: aviso "Mascota registrada y vinculada al propietario", formulario vacío y la mascota queda vinculada a Ana Rojas en la base. Error: después de guardar, *Cliente propietario* queda en rojo con "Seleccione el cliente propietario". Diferencia: SD-04 dice "Mascota registrada".
- **Revisión del responsable:** Aprobado (2026-11-26)
- **Observaciones (funcionamiento y visual):**
