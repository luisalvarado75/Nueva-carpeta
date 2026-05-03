# Service Architecture

Este documento describe la arquitectura base del servicio siguiendo el estandar Forza Tech v3 y las reglas definidas en `.github/copilot-instructions.md`.

## 1. Descripcion del servicio

El servicio expone una API sobre .NET 8 para operaciones de negocio y procesamiento de eventos. El trafico de clientes entra por APISIX, que delega autenticacion y autorizacion con Keycloak antes de enrutar solicitudes a la API. La API persiste datos transaccionales en PostgreSQL, publica eventos en NATS y delega procesos asincronos a workers. Los workers consumen eventos desde NATS y consolidan datos analiticos o de observabilidad en ClickHouse. Temporal puede intervenir para orquestar procesos de larga duracion y reintentos controlados cuando el dominio lo requiera.

## 2. Diagrama de flujo de componentes

```mermaid
flowchart LR
    Client[Client] --> APISIX[APISIX]
    APISIX --> Keycloak[Keycloak]
    APISIX --> API[API (.NET Core)]
    API --> Postgres[(PostgreSQL)]
    API --> NATS[NATS]
    NATS --> Worker[Worker]
    Worker --> ClickHouse[(ClickHouse)]
```

## 3. Diagrama de secuencia de autenticacion

```mermaid
sequenceDiagram
    autonumber
    participant Client
    participant APISIX
    participant Keycloak
    participant API

    Client->>APISIX: Request con token o credenciales
    APISIX->>Keycloak: Validacion / introspeccion del token
    Keycloak-->>APISIX: Token valido + claims
    APISIX->>API: Request autorizada con contexto de identidad
    API-->>APISIX: Respuesta de negocio
    APISIX-->>Client: Response
```

## 4. Stack de dependencias

| Capa | Tecnologia | Uso principal |
| --- | --- | --- |
| Edge / Gateway | APISIX | Enrutamiento, politicas, autenticacion, rate limiting |
| Identity | Keycloak | Federacion de identidad, OIDC/OAuth2, manejo de roles |
| Backend | .NET 8 + C# | Implementacion de APIs y casos de uso |
| Aplicacion | MediatR | CQRS, desacoplamiento entre handlers y controladores |
| Persistencia | Entity Framework Core | Acceso a PostgreSQL |
| Base transaccional | PostgreSQL | Datos operacionales |
| Mensajeria | NATS | Publicacion y consumo de eventos |
| Orquestacion | Temporal | Workflows distribuidos y procesos de larga duracion |
| Procesamiento async | Worker Services | Consumo de eventos y tareas batch/stream |
| Analitica | ClickHouse | Consultas analiticas y almacenamiento orientado a eventos |
| Calidad | Codacy | Analisis estatico y gobierno de calidad |

## 5. Convenciones de nombres del equipo

### Codigo y soluciones

- Namespaces y proyectos en PascalCase: `ForzaTech.Payments.Api`.
- Clases, records, interfaces y enums en PascalCase.
- Interfaces con prefijo `I`: `IOrderRepository`.
- Metodos publicos y propiedades en PascalCase.
- Variables locales y parametros en camelCase.
- Constantes en PascalCase si son miembros estaticos tipados; evitar estilos mixtos.

### CQRS y casos de uso

- Comandos terminan en `Command`: `CreateOrderCommand`.
- Consultas terminan en `Query`: `GetOrderByIdQuery`.
- Handlers terminan en `Handler`: `CreateOrderCommandHandler`.
- DTOs y responses deben ser explicitos: `OrderResponse`, `OrderSummaryDto`.

### Persistencia e integracion

- Entidades de dominio en singular: `Order`, `Invoice`, `Customer`.
- Tablas en `snake_case` cuando la convencion de base de datos lo requiera.
- Topics o subjects de NATS con dominio y accion: `orders.created`, `billing.invoice-issued`.
- Workflows y activities de Temporal con nombres verbales y de dominio claro.

### APIs y frontend

- Rutas REST versionadas: `/api/v1/orders/{id}`.
- Contratos JSON con `camelCase`.
- Componentes React o Angular en PascalCase.
- Hooks, servicios y utilidades en camelCase.

## 6. Principios operativos

- Clean Architecture como estructura base.
- API-First para contratos y evolucion de integraciones.
- Repository Pattern y EF Core en infraestructura, no en dominio.
- Seguridad alineada a OWASP Top 10, TLS obligatorio y secretos solo en Vault.
- Todo codigo generado por IA debe pasar revision humana y Codacy antes de merge.