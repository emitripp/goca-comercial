# GOCA Comercial

**Plataforma comercial, fiscal y operativa multiempresa para ventas, facturación CFDI 4.0, cobranza, inventario, producción y báscula.** Está desplegada en producción y centraliza procesos que antes vivían separados entre vendedores, administración, bancos y planta.

> Este repositorio público es un caso de estudio: contiene arquitectura, decisiones técnicas y capturas sintéticas. El código fuente, la infraestructura y los datos empresariales permanecen privados.

![Empresas, usuarios, clientes y vendedores](docs/portfolio/goca-comercial-relaciones.jpg)

## El problema

Un grupo empresarial mexicano puede vender desde distintas razones sociales, compartir clientes y personal, operar con varios regímenes fiscales y cobrar facturas PUE o PPD. Si cada área trabaja en una herramienta diferente, aparecen duplicados, permisos ambiguos y errores fiscales.

GOCA Comercial conecta toda la operación en un solo flujo:

**empresa → usuario → vendedor → cliente → venta → CFDI → pago → complemento**

## Capacidades

### Empresas, usuarios y clientes

- Un usuario puede pertenecer a una o varias empresas.
- Los permisos se configuran por empresa, rol y módulo.
- Cada cliente puede asignarse a uno o varios vendedores.
- El vendedor solo opera con sus empresas, clientes, ventas y facturas autorizadas.
- Los datos fiscales se conservan en un perfil maestro compartido entre empresas, con una instancia operativa por razón social.
- Las búsquedas reconocen RFC, nombre y clave empresarial normalizada.

### Ventas y facturación

- Punto de venta con productos, precios fijos o variables e impuestos por concepto.
- Ventas vinculadas a empresa, vendedor y cliente.
- CFDI 4.0 mediante Facturapi, con PDF/XML y envío por correo.
- Facturas PUE y PPD, pagos parciales y complementos de pago.
- Notas de crédito, cancelaciones y recuperación controlada de borradores.
- Notas de venta y facturas globales para operaciones sin RFC.
- Webhooks salientes firmados y trazabilidad de entregas.

### Operación de planta

- Inventario de insumos, existencias, movimientos y costos.
- Recetas de producción versionadas y cierre contra consumo real.
- Cálculo de costo por unidad producida.
- Báscula con entrada, salida, tara, peso bruto y peso neto.
- Generación de venta directamente desde un pesaje.
- Módulos activables por empresa y permisos operativos por usuario.

## Arquitectura

```mermaid
flowchart LR
    U["Usuarios por rol"] --> N["Next.js · App Router"]
    N --> D["DAL + validación Zod"]
    D --> P["Supabase · PostgreSQL"]
    P --> R["RLS multiempresa"]
    N --> F["Facturapi · CFDI 4.0"]
    N --> E["Resend · correo"]
    N --> W["Webhooks HMAC"]
    N --> B["Banxico · tipo de cambio"]
    G["GitHub Actions"] --> I["Docker · NAS"]
    I --> C["Cloudflare Tunnel"]
```

### Decisiones de ingeniería

- **Aislamiento multiempresa:** toda consulta y escritura valida sesión, rol, empresas asignadas y alcance del recurso.
- **Defensa en profundidad:** las comprobaciones de la aplicación se respaldan con Row Level Security en PostgreSQL.
- **Facturación compensable:** el flujo de timbrado usa una saga para revertir operaciones externas incompletas.
- **Checkout idempotente:** evita ventas duplicadas frente a reintentos o conexiones inestables.
- **Credenciales protegidas:** las API keys empresariales se guardan cifradas y nunca viajan al cliente.
- **Despliegue verificable:** cada cambio pasa por CI; el despliegue reconstruye el contenedor y valida el healthcheck público.

## Recorrido visual

### Flujo fiscal y cobranza

![Ventas, CFDI y cobranza](docs/portfolio/goca-comercial-fiscal.jpg)

### Inventario, producción y báscula

![Operación de planta](docs/portfolio/goca-comercial-operacion.jpg)

> Las capturas se generaron desde un harness local cerrado, con información completamente sintética. No contienen clientes, empresas, RFC, ventas ni montos reales.

## Roles

| Rol                      | Alcance                                                    |
| ------------------------ | ---------------------------------------------------------- |
| Administrador            | Todas las empresas, usuarios y configuraciones             |
| Administrador de empresa | Empresas asignadas y todos sus procesos comerciales        |
| Vendedor                 | Empresas, módulos, clientes, ventas y facturas autorizados |
| Cobranza                 | Seguimiento PUE/PPD, pagos y complementos                  |

## Seguridad

- Autenticación con Supabase Auth.
- RLS en tablas sensibles y helpers de autorización multiempresa.
- Validación de input con Zod.
- API keys de Facturapi cifradas en base de datos.
- Webhooks con firma HMAC-SHA256.
- Control de propiedad sobre ventas, facturas y borradores.
- Errores públicos sin stack traces ni secretos.
- Desarrollo local protegido contra conexiones accidentales al entorno equivocado.

## Calidad y despliegue

La integración continua del código privado ejecuta lint, TypeScript estricto, 87 pruebas del dominio fiscal, permisos, checkout, producción y servicios externos, además del build de producción. Los despliegues autorizados construyen una imagen Docker, actualizan el NAS mediante una conexión privada y verifican el servicio antes de cerrar.

## Stack

- Next.js 16, React 19 y TypeScript estricto.
- Supabase: PostgreSQL, Auth, Storage y Row Level Security.
- Facturapi para CFDI 4.0.
- Resend para correo transaccional.
- Tailwind CSS y Radix UI.
- Docker, GitHub Actions, Tailscale y Cloudflare Tunnel.
- Vitest para pruebas unitarias y de dominio.

## Autoría y estado

Diseñado, construido y operado por **Emiliano Tripp** para Grupo GOCA. El trabajo incluye levantamiento de procesos, arquitectura, implementación, seguridad, despliegue, soporte a usuarios y evolución continua en producción.

El código y los datos empresariales permanecen privados. El código fuente puede compartirse de forma controlada durante un proceso técnico.
