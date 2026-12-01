# Pruebas manuales — COR-06 Pantallas de Inventario iguales al PDF

Entorno: backend en `http://localhost:8080`, frontend en `http://127.0.0.1:5173/`, base PostgreSQL local, sesión de veterinario. Comparar con `Iteracion5_Hospivet.pdf`, págs. 76–77, 82–83, 88, 93–94 y SD-06 a SD-08.

Resultado de la revisión del responsable: `Aprobado` · `Observado` · `Rechazado`.

## Resumen

| Caso | Criterio | Verificación previa | Revisión del responsable |
|---|---|---|---|
| CP-COR06-01 | CA-01 | Correcto (2026-11-30) | Aprobado (2026-11-30) |
| CP-COR06-02 | CA-02 | Correcto (2026-11-30) | Aprobado (2026-11-30) |
| CP-COR06-03 | CA-03 | Correcto (2026-11-30) | Aprobado (2026-11-30) |
| CP-COR06-04 | CA-04 | Correcto (2026-11-30) | Aprobado (2026-11-30) |

## Casos

### CP-COR06-01 · Consultar inventario
- **Criterio:** CA-01 (D1, D3, D4, D5, D6)
- **Pasos:** 1. Abrir *Inventario*. 2. Buscar `zzz`.
- **Resultado esperado:** solo *Buscar producto* con la etiqueta encima; la tabla sin código bajo el nombre y con el estado en texto simple; con `zzz`, la franja verde "No hay productos registrados" y el texto se conserva.
- **Verificación previa:** 2026-11-30 · Correcto · igual que las págs. 76 y 77, más el botón *Agregar producto* y la columna *Acciones* (D2, se mantienen).
- **Revisión del responsable:** Aprobado (2026-11-30)
- **Observaciones (funcionamiento y visual):**

### CP-COR06-02 · Agregar producto
- **Criterio:** CA-02 (D7, D8, D9)
- **Pasos:** 1. *Agregar producto*. 2. Dejar vacíos Nombre y Categoría; Descripción `Caja de 12 cápsulas`, precio `-15`, cantidad `42`, stock mínimo `5`; *Guardar producto*. 3. Llenar Nombre y Categoría y guardar. 4. Corregir el precio a `25` y guardar.
- **Resultado esperado:** 2 → "Complete los campos obligatorios" y "Campo obligatorio" solo bajo Nombre y Categoría (pág. 83). 3 → "Precio o cantidad inválidos" en la alerta y bajo *Precio en Bs* (pág. 82). 4 → "Producto agregado" y vuelve al listado.
- **Verificación previa:** 2026-11-30 · Correcto · los tres pasos igual que el PDF (producto de prueba "Amoxicilina prueba", eliminado después). Al probar se vio que el navegador mostraba su propio globo "El valor debe ser superior o igual a 0"; se desactivó y ahora sale el mensaje de la aplicación.
- **Revisión del responsable:** Aprobado (2026-11-30)
- **Observaciones (funcionamiento y visual):**

### CP-COR06-03 · Actualizar stock
- **Criterio:** CA-03 (D5, D10, D11, D12)
- **Pasos:** 1. *Stock* en un producto. 2. Nueva cantidad `-5` → *Guardar cambios*. 3. Escribir `Amoxi` en el buscador y elegir una sugerencia. 4. Nueva cantidad `3` → guardar. 5. *Stock* otra vez, buscar `PRD-999`.
- **Resultado esperado:** 1 → el buscador muestra "PRD-… — Nombre". 2 → "Cantidad inválida" en la alerta y bajo el campo (pág. 93). 3 → las coincidencias aparecen debajo del mismo buscador, sin campo extra. 4 → "Stock actualizado". 5 → "Producto no encontrado" con "—" en *Existencia actual* y *Nueva cantidad* (pág. 94).
- **Verificación previa:** 2026-11-30 · Correcto · `Amoxi` sugiere PRD-000016 y PRD-000023; al cambiar el texto se borran el producto elegido y los errores anteriores.
- **Revisión del responsable:** Aprobado (2026-11-30)
- **Observaciones (funcionamiento y visual):**

### CP-COR06-04 · Eliminar producto
- **Criterio:** CA-04 (D5, D13)
- **Pasos:** 1. *Eliminar* en un producto de prueba. 2. *Cancelar*. 3. *Eliminar* otra vez y *Sí, eliminar producto*.
- **Resultado esperado:** etiquetas encima (pág. 88); 2 → "Operación cancelada; el producto se conserva" y el producto sigue; 3 → "Producto eliminado del listado activo" y ya no aparece.
- **Verificación previa:** 2026-11-30 · Correcto · con "Amoxicilina prueba".
- **Revisión del responsable:** Aprobado (2026-11-30)
- **Observaciones (funcionamiento y visual):**
