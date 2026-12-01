# Comparación de interfaces con Iteración 5

Fuente visual revisada: `Iteracion5_Hospivet_integrada.docx`. El documento Word se mantuvo sin modificaciones.

## Criterios conservados

- Cabecera blanca con marca `HV`, nombre del sistema y perfil veterinario.
- Navegación horizontal sobre fondo verde claro y módulo activo dentro de una cápsula blanca.
- Fondo general gris claro, paneles blancos con borde fino y controles redondeados.
- Títulos, referencias, formularios de dos columnas, alertas rojas y botones principales verdes.
- Los valores introducidos se mantienen ante errores de validación o respuestas rechazadas por el backend.

## Inicio de sesión

- Campos: usuario y contraseña.
- Acción: `Ingresar`.
- Estados contemplados: `Usuario no encontrado` y `Contraseña incorrecta`, en la alerta debajo de *Contraseña* como el mockup; con campos vacíos *Ingresar* no hace nada y no hay asteriscos (COR-03, D-22).
- "Recuperar contraseña" abre la interfaz *Recuperar contraseña* (R1.2), implementada según `requisitos-recuperar-contrasena.md`.
- El perfil mostrado proviene de la sesión real y no del nombre ficticio utilizado en el mockup; antes de iniciar sesión no se muestra (COR-03).

## Registro de cliente

- Distribución del mockup: nombre/apellido, carnet de identidad/teléfono y correo/dirección.
- Corrección aprobada aplicada: `apellido` obligatorio.
- Acciones: `Guardar cliente` y `Cancelar`.
- Estados contemplados: `Complete los campos obligatorios` (con "Campo obligatorio" bajo cada campo vacío, sin asteriscos) y `CI inválido`, como el mockup; además `Correo inválido` y `El CI ya está registrado` (COR-04, D-23).

## Registro de mascota

- Distribución del mockup: propietario/nombre, especie/raza, fecha de nacimiento/edad, peso/sexo y observaciones (etiqueta "Edad" y sin textos de ayuda, COR-05).
- Corrección aprobada aplicada: se almacena `fechaNacimiento`; la edad solo se calcula y muestra, no se persiste.
- La mascota se vincula a un cliente existente mediante `idCliente`.
- Acciones: `Guardar mascota` y `Cancelar`.
- Estados contemplados: `Complete los campos obligatorios` (con "Campo obligatorio" bajo cada campo vacío, sin asteriscos) y `Edad o peso inválido`, como el mockup; aviso "Mascota registrada" (COR-05, D-24).

## Inventario

- *Consultar inventario*: *Buscar producto* (nombre o código), tabla Producto, Categoría, Precio, Existencia y Estado en texto, y la franja "No hay productos registrados" (págs. 76–77).
- *Agregar producto*: sin asteriscos, "Campo obligatorio" bajo el campo vacío, "Precio o cantidad inválidos" y aviso "Producto agregado" (págs. 82–83, SD-06).
- *Actualizar stock*: buscador "código — nombre" con las coincidencias sugeridas en el mismo campo, "Cantidad inválida" en la alerta y bajo el campo, "Producto no encontrado" con "—" y aviso "Stock actualizado" (págs. 93–94, SD-08).
- *Eliminar producto*: como la pág. 88, con los avisos del SD-07.
- Agregado sobre el mockup, por decisión del responsable: el botón *Agregar producto* y la columna *Acciones* (*Stock*, *Eliminar*), único camino a las otras tres pantallas (COR-06, D-25).

## Citas

- *Consultar citas del veterinario*: *Filtrar por día*, *Filtrar citas*, *Ver todas* y tabla Fecha (DD/MM/AAAA), Hora, Cliente, Mascota, Servicio y Estado; sin citas, títulos y la franja "No hay citas registradas para la fecha seleccionada" (págs. 114–115).
- *Registrar cita*: Cliente, Mascota, Veterinario (nombre de la sesión), Servicio solicitado, Fecha, Hora y Motivo; "Horario no disponible, seleccione otro" en la alerta y bajo *Hora*; aviso "Cita registrada" (pág. 99, SD-09).
- *Modificar cita*: búsqueda por código, Cliente y mascota, Servicio, Fecha y Hora; aviso "Cita modificada" (pág. 104, SD-10).
- *Cancelar cita*: como la pág. 109, con los avisos del SD-11.
- Agregado sobre el mockup, por decisión del responsable: el botón *Registrar cita* y la columna *Acciones* (*Modificar*, *Cancelar*), y el mensaje "Cita no encontrada" de la búsqueda (COR-07, D-26).

## Atención médica

- *Consultar historial*: *Buscar mascota*, *Buscar historial*, *Volver a la ficha* y tabla Fecha, Atención, Diagnóstico, Tratamiento y Receta; sin registros, la franja "Sin historial previo" (págs. 171–172).
- *Registrar diagnóstico*, *Registrar tratamiento* y *Registrar receta* con los campos, mensajes y avisos de las págs. 177, 182 y 187 y SD-23 a SD-25, sin asteriscos ni textos dentro de los campos.
- Agregado sobre el mockup, por decisión del responsable: la fila de botones de las cuatro operaciones (COR-08, D-27).

## Promociones

- *Crear*, *Editar*, *Publicar* y *Eliminar promoción* con los campos, mensajes y avisos de las págs. 192–210 y SD-26 a SD-29; porcentaje "20", *Buscar promoción* con el código y la alerta "Vigencia inválida: la fecha de fin debe ser posterior al inicio." de la pág. 199.
- Agregado sobre el mockup, por decisión del responsable: el listado *Gestión de promociones* y los textos de ayuda dentro de los campos (COR-09, D-28).

## Facturación

- *Revisar*, *Editar*, *Generar*, *Imprimir* y *Enviar factura* con los campos, mensajes y avisos de las págs. 144–166 y SD-17 a SD-21; montos con coma, tablas de cuatro columnas y la alerta "Cantidad inválida: debe ser numérica y mayor que 0." de la pág. 150.
- Agregado sobre el mockup, por decisión del responsable: el listado *Gestión de facturación*, los textos de ayuda dentro de los campos y el campo *Línea del detalle* de *Editar factura* (COR-10, D-29).

## Elementos fuera del alcance

El menú principal (interfaz de navegación de 3.1.1) está implementado según COR-02. Inventario, citas, atención médica, promociones, facturación y reportes ya están implementados; *Reportes* quedó habilitado en la navegación y en el menú al construir R06. Su correspondencia con las interfaces está en `requisitos-inventario.md`, `requisitos-citas.md`, `requisitos-facturacion.md`, `requisitos-reportes.md` y en los planes de `docs/modulos`.
