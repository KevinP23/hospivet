# Pruebas manuales — R04 Gestión de inventario

Entorno: backend en `http://localhost:8080`, frontend en `http://127.0.0.1:5173/`, sesión de veterinario iniciada, productos de demostración de la migración V4 cargados, módulo *Inventario*.

## Resumen

| Caso | Criterio | Verificación previa | Revisión del responsable |
|---|---|---|---|
| CP-R04-01 | CA-01 | Correcto (2026-11-30) | Aprobado (2026-11-30) |
| CP-R04-02 | CA-01, CA-02 | Correcto (2026-11-30) | Aprobado (2026-11-30) |
| CP-R04-03 | CA-03 | Correcto (2026-11-30) | Aprobado (2026-11-30) |
| CP-R04-04 | CA-04 | Correcto (2026-11-30) | Aprobado (2026-11-30) |
| CP-R04-05 | CA-05 | Correcto (2026-11-30) | Aprobado (2026-11-30) |
| CP-R04-06 | CA-08 | Correcto (2026-11-30) | Aprobado (2026-11-30) |
| CP-R04-07 | CA-09 | Correcto (2026-11-30) | Aprobado (2026-11-30) |
| CP-R04-08 | CA-10 | Correcto (2026-11-30) | Aprobado (2026-11-30) |
| CP-R04-09 | CA-07 | Correcto (2026-11-30) | Aprobado (2026-11-30) |
| CP-R04-10 | CA-06 | Correcto (2026-11-30) | Aprobado (2026-11-30) |

## Casos

### CP-R04-01 · Listado inicial
- **Requisito / criterio:** R4.1.1–2 / CA-01
- **Pasos:** 1. Abrir *Inventario*.
- **Resultado esperado:** los productos de demostración con nombre, categoría, precio en Bs, existencia y estado en texto simple (COR-06).
- **Verificación previa:** 2026-11-30 · Correcto · aparecen 22 productos (los 7 de V4 y los de la semilla local), con código `PRD-…`, categoría, precio en Bs, existencia y estado. Diferencias con el mockup (pág. 76): filtro extra *Categoría*, botón *Agregar producto*, columna *Acciones* (*Stock*, *Eliminar*), el código debajo del nombre, el estado como etiqueta de color (PDF: texto simple) y la etiqueta "Buscar producto" al lado del campo (PDF: encima).
- **Revisión del responsable:** Aprobado (2026-11-30)
- **Observaciones (funcionamiento y visual):**

### CP-R04-02 · Búsqueda y filtros
- **Requisito / criterio:** R4.1 / CA-01, CA-02
- **Pasos:** 1. Buscar `pedigree` y presionar *Buscar*. 2. Buscar `PRD-000001`. 3. Buscar `zzz`.
- **Resultado esperado:** 1 → solo Pedigree. 2 → solo ese producto. 3 → franja "No hay productos registrados" y el texto `zzz` se conserva (COR-06 quitó el filtro de categoría).
- **Verificación previa:** 2026-11-30 · Correcto · `pedigree` → solo Pedigree; *Higiene para gatos* → solo Arena sanitaria; el selector conserva todas las categorías; `zzz` → "No hay productos registrados" y el texto se conserva. Diferencia con el mockup (pág. 77): el aviso sale como texto gris pequeño dentro de la tabla (PDF: franja verde con el texto en negrita).
- **Revisión del responsable:** Aprobado (2026-11-30)
- **Observaciones (funcionamiento y visual):**

### CP-R04-03 · Agregar sin campos obligatorios
- **Requisito / criterio:** R4.2.2–3 / CA-03
- **Pasos:** 1. *Agregar producto*. 2. Escribir solo el nombre y presionar *Guardar producto*.
- **Resultado esperado:** "Complete los campos obligatorios" y "Campo obligatorio" bajo cada campo vacío, sin asteriscos (COR-06); el nombre se conserva.
- **Verificación previa:** 2026-11-30 · Correcto · alerta "Complete los campos obligatorios" y el nombre se conserva. Diferencias con el mockup (pág. 83): asteriscos rojos y bajo cada campo vacío "Complete los campos obligatorios" (PDF: "Campo obligatorio").
- **Revisión del responsable:** Aprobado (2026-11-30)
- **Observaciones (funcionamiento y visual):**

### CP-R04-04 · Precio o cantidad inválidos
- **Requisito / criterio:** R4.2.4–5 / CA-04
- **Pasos:** 1. Completar todo con precio `0`. 2. Guardar. 3. Corregir precio a `25` y poner cantidad inicial `-1`. 4. Guardar.
- **Resultado esperado:** ambos intentos muestran "Precio o cantidad inválidos" y no guardan.
- **Verificación previa:** 2026-11-30 · Correcto · precio `0` y cantidad `-1` muestran "Precio o cantidad inválidos" y no guardan.
- **Revisión del responsable:** Aprobado (2026-11-30)
- **Observaciones (funcionamiento y visual):**

### CP-R04-05 · Agregar producto correcto
- **Requisito / criterio:** R4.2.6 / CA-05
- **Pasos:** 1. Nombre `Vacuna antirrábica`, categoría `Medicamentos`, precio `35`, cantidad inicial `10`, stock mínimo `3`. 2. Guardar.
- **Resultado esperado:** "Producto agregado" (COR-06); aparece en el listado con estado "Disponible".
- **Verificación previa:** 2026-11-30 · Correcto · con precio Bs 25 se guardó *Vacuna antirrábica* (PRD-000022), estado "Disponible". Diferencia con SD-06: el aviso dice "Producto guardado en el inventario" (SD-06: "Producto agregado").
- **Revisión del responsable:** Aprobado (2026-11-30)
- **Observaciones (funcionamiento y visual):**

### CP-R04-06 · Producto no encontrado
- **Requisito / criterio:** R4.4.1–2 / CA-08
- **Pasos:** 1. Presionar *Stock* en cualquier fila. 2. Borrar el buscador, escribir `inexistente` y presionar *Buscar producto*.
- **Resultado esperado:** "Producto no encontrado".
- **Verificación previa:** 2026-11-30 · Correcto · "Producto no encontrado". Diferencias con el mockup (págs. 93–94): etiquetas al lado de los campos (PDF: encima) y el campo *Nueva cantidad* vacío y bloqueado (PDF: "—").
- **Revisión del responsable:** Aprobado (2026-11-30)
- **Observaciones (funcionamiento y visual):**

### CP-R04-07 · Cantidad inválida
- **Requisito / criterio:** R4.4.5–6 / CA-09
- **Pasos:** 1. *Stock* en *Vacuna antirrábica*. 2. Nueva cantidad `-5` → *Guardar cambios*. 3. Nueva cantidad `2.5` → guardar. 4. Borrar el campo y guardar.
- **Resultado esperado:** los tres intentos muestran "Cantidad inválida" en la alerta y bajo el campo (COR-06) y el stock no cambia.
- **Verificación previa:** 2026-11-30 · Correcto · `-5`, `2.5` y vacío muestran "Cantidad inválida" y la existencia no cambia. Diferencia con el mockup (pág. 93): "Cantidad inválida" solo sale en la alerta; el PDF también lo muestra bajo el campo. Además, al elegir el producto el buscador muestra solo el nombre (PDF: "AMX-250 — Amoxicilina 250 mg") y, si la búsqueda encuentra varios, aparece un selector extra *Coincidencias* que el mockup no tiene.
- **Revisión del responsable:** Aprobado (2026-11-30)
- **Observaciones (funcionamiento y visual):**

### CP-R04-08 · Actualizar stock correcto
- **Requisito / criterio:** R4.4.7 / CA-10
- **Pasos:** 1. *Stock* en *Vacuna antirrábica*, nueva cantidad `3`. 2. Guardar.
- **Resultado esperado:** "Stock actualizado" (COR-06); existencia 3 y estado "Stock bajo". Con `0`, estado "Agotado".
- **Verificación previa:** 2026-11-30 · Correcto · con `3`: existencia 3 y "Stock bajo"; con `0`: "Agotado". Diferencia con SD-08: el aviso dice "Existencia actualizada correctamente" (SD-08: "Stock actualizado").
- **Revisión del responsable:** Aprobado (2026-11-30)
- **Observaciones (funcionamiento y visual):**

### CP-R04-09 · Cancelar eliminación
- **Requisito / criterio:** R4.3.3 / CA-07
- **Pasos:** 1. *Eliminar* en *Vacuna antirrábica*. 2. Presionar *Cancelar*.
- **Resultado esperado:** "Operación cancelada; el producto se conserva" (COR-06); vuelve al listado y el producto sigue ahí.
- **Verificación previa:** 2026-11-30 · Correcto · vuelve al listado y el producto sigue ahí. Diferencias con el mockup (pág. 88) y SD-07: etiquetas al lado de los campos (PDF: encima) y no aparece el aviso "Operación cancelada; el producto se conserva" (SD-07, paso 10).
- **Revisión del responsable:** Aprobado (2026-11-30)
- **Observaciones (funcionamiento y visual):**

### CP-R04-10 · Eliminar producto
- **Requisito / criterio:** R4.3.1–2, R4.3.4 / CA-06
- **Pasos:** 1. *Eliminar* en *Vacuna antirrábica*. 2. Revisar nombre y existencia. 3. *Sí, eliminar producto*.
- **Resultado esperado:** "Producto eliminado del listado activo" (COR-06); ya no aparece en el listado.
- **Verificación previa:** 2026-11-30 · Correcto · muestra nombre y "0 unidades"; tras *Sí, eliminar producto* ya no aparece en el listado. Diferencia con SD-07: el aviso dice "Producto eliminado del inventario" (SD-07: "Producto eliminado del listado activo").
- **Revisión del responsable:** Aprobado (2026-11-30)
- **Observaciones (funcionamiento y visual):**
