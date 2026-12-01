# Revisiones — R03 Registrar mascota

Registro de decisiones del responsable del proyecto. Cada fila es una revisión de plan o de pruebas.

| Fecha | Versión del plan | Fase revisada | Decisión | Observaciones del responsable | Respuesta / acción |
|---|---|---|---|---|---|
| 2026-10-21 | 1 | Plan retroactivo | Pendiente | — | Plan creado a partir del código existente y de la auditoría AUD-2026-10-21. |
| 2026-10-21 | 1 | Correcciones propuestas (sección 6) | Aprobadas | Decisiones: AUD-O1 citas solo a futuro; AUD-O2 solapamiento según la duración del servicio; AUD-O3 motivo obligatorio. | Se ejecutan mediante el plan COR-01. La revisión manual del plan retroactivo sigue pendiente. |
| 2026-11-26 | 1 (retroactivo) | Pruebas | Pendiente | — | Verificación previa de los 5 casos: funcionan, con un error en CP-R03-05 (E1: después de guardar, *Cliente propietario* queda en rojo con "Seleccione el cliente propietario", porque la validación del selector se dispara después de limpiar los errores). Diferencias con el mockup (págs. 70–71) y SD-04: D1 asteriscos; D2 bajo el campo vacío dice "Complete los campos obligatorios" o "Seleccione el cliente propietario" (PDF: "Campo obligatorio"); D3 etiqueta "Edad calculada" (PDF: "Edad"); D4 aviso "Mascota registrada y vinculada al propietario" (SD-04: "Mascota registrada"); D5 textos de ayuda dentro de los campos ("Seleccione un cliente", "Se calcula con la fecha", "Seleccione"). |
| 2026-11-26 | 1 (retroactivo) | Pruebas | Observado (respuesta) | Aprueba corregir E1 y D1 a D5. | Corregido en COR-05 (decisión D-24): formulario limpio después de guardar o cancelar, sin asteriscos, "Campo obligatorio", etiqueta "Edad", aviso "Mascota registrada" y sin textos de ayuda. CA-02, CA-04 y los casos CP-R03-01, 02 y 05 actualizados. Los casos de R03 quedan listos para la revisión manual del responsable. |
| 2026-11-26 | 1 (retroactivo) | Pruebas | Aprobado | Revisó manualmente *Registrar mascota* (con las correcciones de COR-05) y aprueba las pruebas. | Los 5 casos quedan aprobados y R03 cerrado. |
