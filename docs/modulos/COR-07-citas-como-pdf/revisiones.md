# Revisiones — COR-07 Pantallas de Citas iguales al PDF

Registro de decisiones del responsable del proyecto. Cada fila es una revisión de plan o de pruebas.

| Fecha | Versión del plan | Fase revisada | Decisión | Observaciones del responsable | Respuesta / acción |
|---|---|---|---|---|---|
| 2026-11-30 | 1 | Plan | Aprobado | Igual que en Inventario: corregir todo mientras quede igual al PDF, mantener D4, y todo tiene que seguir funcionando. | Se registra como decisión D-26. Pasa a codificación. |
| 2026-11-30 | 1 | Pruebas | Pendiente | — | Codificación terminada (solo frontend). Verificación previa correcta en los 4 casos; durante la prueba se corrigió que *Guardar cambios* pedía campos ya completos (se validaba mal solo una parte del formulario). Queda a la espera de la revisión manual del responsable. |
| 2026-11-30 | 1 | Pruebas | Aprobado | Revisó manualmente las pantallas de *Citas* y aprueba las pruebas; pidió conservar el mensaje "Cita no encontrada". | Los 4 casos quedan aprobados y la corrección cerrada. Commits propuestos: `fix(frontend): pantallas de citas iguales al PDF` y `docs: COR-07 y revisión de R05`. |
