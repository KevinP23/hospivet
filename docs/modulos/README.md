# Módulos de HOSPIVET

Estado de cada módulo según `docs/METODOLOGIA.md`. Los módulos R01 a R05 se construyeron antes de adoptar la metodología: su plan es retroactivo; todos quedaron revisados y cerrados tras la prueba manual del responsable (2026-11-26 y 2026-11-30).

| Módulo | Requisitos | Secuencias | Estado | Plan |
|---|---|---|---|---|
| R01 Autenticación | R1.1 (R1.2 en su propio plan) | SD-01, SD-02 | Cerrado (2026-11-26) | [plan](R01-autenticacion/plan.md) |
| R02 Clientes | R2.1 | SD-03 | Cerrado (2026-11-26) | [plan](R02-clientes/plan.md) |
| R03 Mascotas | R3.1 | SD-04 | Cerrado (2026-11-26) | [plan](R03-mascotas/plan.md) |
| R04 Inventario | R4.1–R4.4 | SD-05 a SD-08 | Cerrado (2026-11-30) | [plan](R04-inventario/plan.md) |
| R05 Citas | R5.1–R5.4 | SD-09 a SD-12 | Cerrado (2026-11-30) | [plan](R05-citas/plan.md) |
| COR-01 Correcciones de la auditoría | AUD-01 a AUD-15 | — | Cerrado (2026-10-22) | [plan](COR-01-correcciones-auditoria/plan.md) |
| R08 Atención médica | R8.1–R8.4 | SD-22 a SD-25 | Cerrado (2026-10-23) | [plan](R08-atencion-medica/plan.md) |
| R09 Promociones | R9.1–R9.4 | SD-26 a SD-29 | Cerrado (2026-10-23) | [plan](R09-promociones/plan.md) |
| R07 Facturación | R7.1–R7.5 | SD-17 a SD-21 | Cerrado (2026-10-27) | [plan](R07-facturacion/plan.md) |
| COR-02 Menú principal | R1.1 · interfaz del menú principal | SD-01 | Cerrado (2026-10-27) | [plan](COR-02-menu-principal/plan.md) |
| R06 Reportes | R6.1–R6.4 | SD-13 a SD-16 | Cerrado (2026-11-24) | [plan](R06-reportes/plan.md) |
| R01 Recuperar contraseña | R1.2 | SD-02 | Cerrado (2026-11-25) | [plan](R01-recuperar-contrasena/plan.md) |
| R10 Consulta del cliente | R10.1–R10.3 | SD-30 a SD-32 | Cerrado (2026-11-25) | [plan](R10-consulta-cliente/plan.md) |
| COR-03 Login igual al PDF | R1.1 · interfaz *Iniciar sesión* | SD-01 | Cerrado (2026-11-26) | [plan](COR-03-login-como-pdf/plan.md) |
| COR-04 Clientes igual al PDF | R2.1 · interfaz *Registrar cliente* | SD-03 | Cerrado (2026-11-26) | [plan](COR-04-clientes-como-pdf/plan.md) |
| COR-05 Mascotas igual al PDF | R3.1 · interfaz *Registrar mascota* | SD-04 | Cerrado (2026-11-26) | [plan](COR-05-mascotas-como-pdf/plan.md) |
| COR-06 Inventario igual al PDF | R4.1–R4.4 · interfaces de *Inventario* | SD-05 a SD-08 | Cerrado (2026-11-30) | [plan](COR-06-inventario-como-pdf/plan.md) |
| COR-07 Citas igual al PDF | R5.1–R5.4 · interfaces de *Citas* | SD-09 a SD-12 | Cerrado (2026-11-30) | [plan](COR-07-citas-como-pdf/plan.md) |
| COR-08 Atención médica igual al PDF | R8.1–R8.4 · interfaces de *Atención médica* | SD-22 a SD-25 | Cerrado (2026-11-30) | [plan](COR-08-atencion-como-pdf/plan.md) |
| COR-09 Promociones igual al PDF | R9.1–R9.4 · interfaces de *Promociones* | SD-26 a SD-29 | Cerrado (2026-12-01) | [plan](COR-09-promociones-como-pdf/plan.md) |
| COR-10 Facturación igual al PDF | R7.1–R7.5 · interfaces de *Facturación* | SD-17 a SD-21 | Cerrado (2026-12-01) | [plan](COR-10-facturacion-como-pdf/plan.md) |

## Orden propuesto para los módulos nuevos

1. **R08 Atención médica**: base clínica; marca la cita como `ATENDIDA` y alimenta el historial.
2. **R09 Promociones**: la factura aplica el descuento de la promoción vigente.
3. **R07 Facturación**: usa atenciones, servicios, productos y promociones.
4. **R06 Reportes**: los ingresos y servicios se calculan desde facturas y citas.
5. **R1.2 Recuperar contraseña**: requiere definir el envío de correo.
6. **R10 Consulta del cliente**: requiere habilitar el acceso con rol `CLIENTE`.

Auditoría del avance inicial: [`docs/auditoria/2026-10-21-auditoria-avance-inicial.md`](../auditoria/2026-10-21-auditoria-avance-inicial.md).
