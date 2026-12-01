# Plan — COR-05 Pantalla Registrar mascota igual al PDF

| Campo | Valor |
|---|---|
| Estado | Cerrado (pruebas aprobadas por el responsable el 2026-11-26) |
| Versión | 1 |
| Fecha | 2026-11-26 |
| Origen | Revisión de R03 del 2026-11-26: error E1 y diferencias D1 a D5 entre *Registrar mascota* y su mockup |
| Requisitos | R3.1, R3.1.1–7 (sin cambios de funcionamiento) |
| Fuente | `Iteracion5_Hospivet.pdf`, págs. 70 (Interfaz Registrar mascota), 71 (estado "campos obligatorios incompletos") y 72 (SD-04) |
| Módulos afectados | R03 Mascotas (solo la pantalla) |

**Regla de este plan:** indicación del docente (D-19): lo que está en el PDF tiene que estar en las pantallas y no se puede agregar nada.

## 1. Error y diferencias, con la decisión del responsable

| ID | Hoy en la aplicación | En el PDF / lo correcto | Decisión |
|---|---|---|---|
| E1 | Después de guardar (o de *Cancelar*), *Cliente propietario* queda en rojo con "Seleccione el cliente propietario": la validación del selector se dispara después de limpiar los errores. | El formulario queda limpio y sin errores. | Corregir: limpiar los errores después de que el formulario se actualice. |
| D1 | Asteriscos rojos en los obligatorios. | Sin asteriscos. | Quitarlos. |
| D2 | Bajo el campo vacío: "Complete los campos obligatorios" o "Seleccione el cliente propietario". | "Campo obligatorio" (pág. 71); el texto largo solo en la alerta. | Usar "Campo obligatorio". |
| D3 | Etiqueta "Edad calculada". | "Edad". | Cambiar a "Edad". |
| D4 | Aviso "Mascota registrada y vinculada al propietario". | SD-04, pasos 14 y 16: "Mascota registrada". | Usar "Mascota registrada". |
| D5 | Textos de ayuda dentro de los campos: "Seleccione un cliente", "Se calcula con la fecha", "Seleccione". | El mockup no los tiene. | Quitarlos (campos vacíos hasta elegir). |

## 2. Criterios de aceptación

| ID | Criterio verificable |
|---|---|
| CA-01 | Sin asteriscos, etiqueta "Edad" y sin textos de ayuda dentro de los campos. |
| CA-02 | Con obligatorios vacíos: alerta "Complete los campos obligatorios" y "Campo obligatorio" bajo cada campo vacío, como en la pág. 71. |
| CA-03 | Al guardar aparece "Mascota registrada"; el formulario queda vacío y sin ningún error marcado. *Cancelar* también deja el formulario sin errores. |
| CA-04 | "Edad o peso inválido" y el cálculo de la edad siguen funcionando igual. |

## 3. Cambios

- `frontend/src/views/mascotas/MascotasView.vue`: `hide-required-asterisk` (D1); "Campo obligatorio" en las reglas de obligatorios (D2); etiqueta "Edad" (D3); aviso "Mascota registrada" (D4); textos de ayuda vacíos (D5); limpiar los errores después de que termine la validación del selector, al guardar y al cancelar (E1; un solo `nextTick` no alcanzaba).
- Sin cambios en el backend ni en la base de datos.
- Documentación: CA-01, CA-02 y CA-04 de R03 y sus casos; decisión D-24; comparación con las interfaces.

## 4. Tareas

- [x] T1 Cambios en `MascotasView.vue`.
- [x] T2 Verificar CA-01 a CA-04 en la aplicación.
- [x] T3 Actualizar R03 (plan y pruebas), `decisiones.md` y `comparacion-interfaces-iteracion5.md`.
