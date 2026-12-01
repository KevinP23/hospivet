# Plan — COR-08 Pantallas de Atención médica iguales al PDF

| Campo | Valor |
|---|---|
| Estado | Cerrado (pruebas aprobadas por el responsable el 2026-11-30) |
| Versión | 1 |
| Fecha | 2026-11-30 |
| Origen | Revisión de R08 contra el PDF del 2026-11-30: diferencias D1 a D7 |
| Requisitos | R8.1–R8.4 (sin cambios de reglas) |
| Fuente | `Iteracion5_Hospivet.pdf`, págs. 171–172 (Consultar historial), 177 (Registrar diagnóstico), 182 (Registrar tratamiento) y 187 (Registrar receta) |
| Módulos afectados | R08 Atención médica (solo las pantallas) |

**Regla de este plan:** indicación del docente (D-19): lo que está en el PDF tiene que estar en las pantallas y no se puede agregar nada.

## 1. Diferencias, con la decisión del responsable

| ID | Hoy en la aplicación | En el PDF | Decisión |
|---|---|---|---|
| D1 | Fila de botones *Consultar historial* / *Registrar diagnóstico* / *Registrar tratamiento* / *Registrar receta*. | No está. | **Se mantiene**; el responsable lo conversa con el docente. |
| D2 | "Buscar mascota" al lado del campo. | Encima. | Encima. |
| D3 | Textos dentro de los campos ("Seleccione una mascota", "Seleccione la atención", "Seleccione el diagnóstico"). | Vacíos. | Quitarlos. |
| D4 | Asteriscos en Diagnóstico, Tratamiento indicado, Medicamento, Dosis y Frecuencia. | Sin asteriscos. | Quitarlos. |
| D5 | Fechas "1/12/2026" en las opciones de atención. | DD/MM/AAAA. | DD/MM/AAAA. |
| D6 | "Sin historial previo" con letra más grande. | Como la pág. 172. | Igual que el PDF. |
| D7 | Texto de *Diagnóstico* y *Tratamiento indicado* más pequeño que el de los demás campos. | Mismo tamaño. | Mismo tamaño. |

Se mantiene (D-14): la lista *Atención médica* ofrece también las citas programadas, porque la atención nace de la cita.

## 2. Criterios de aceptación

| ID | Criterio verificable |
|---|---|
| CA-01 | *Consultar historial* con la etiqueta encima y, sin registros, la franja "Sin historial previo" como la pág. 172. |
| CA-02 | *Registrar diagnóstico*, *tratamiento* y *receta* sin asteriscos ni textos dentro de los campos, con la misma letra en todos los campos y fechas DD/MM/AAAA. |
| CA-03 | Los mensajes y avisos de SD-22 a SD-25 siguen igual. |

## 3. Cambios

- `frontend/src/views/atencion/AtencionView.vue`: formulario con etiqueta encima en el historial, `placeholder=""` en los selectores, `hide-required-asterisk` en los tres formularios, fecha DD/MM/AAAA, franja de historial vacío y letra de los campos de texto largo.
- Sin cambios en el backend ni en la base de datos.

## 4. Tareas

- [x] T1 Cambios en `AtencionView.vue`.
- [x] T2 Verificar CA-01 a CA-03 en la aplicación.
- [x] T3 Actualizar R08, `decisiones.md` y `comparacion-interfaces-iteracion5.md`.
