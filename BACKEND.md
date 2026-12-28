[![🇺🇸
English](https://img.shields.io/badge/🇺🇸-English-orange?style=flat&labelColor=f5f5f5)](BACKEND.md)
[![🇧🇷
Português](https://img.shields.io/badge/🇧🇷-Português-green?style=flat&labelColor=f5f5f5)](BACKEND.pt.md)
[![🇪🇸
Español](https://img.shields.io/badge/🇪🇸-Español-red?style=flat&labelColor=f5f5f5)](BACKEND.es.md)

# minimals_architecture --- Backend

[![→
PROPOSAL](https://img.shields.io/badge/→_PROPOSAL-6f42c1?style=for-the-badge)](README.md)
[![→
FRONTEND](https://img.shields.io/badge/→_FRONTEND-02569B?style=for-the-badge)](FRONTEND.md)
[![→
BACKEND](https://img.shields.io/badge/→_BACKEND-0F766E?style=for-the-badge)](BACKEND.md)
[![→
EMBEDDED](https://img.shields.io/badge/→_EMBEDDED-D97706?style=for-the-badge)](EMBEDDED.md)

### Backend Generic Proposal

The backend follows the same responsibility-oriented principles
described in the Minimal Architecture proposal and used by the frontend
structure.

The directory names do not define the architecture by themselves. They
make responsibilities visible and provide a predictable place for each
kind of code. A directory should exist when the project has that
responsibility; optional abstractions should not be introduced just to
complete a template.

The main difference from a frontend is the application boundary. A
backend commonly receives requests, executes application operations,
accesses data sources, and returns responses. Therefore, routing,
request handling, middleware, persistence, and external integrations
take the place of screens and UI components.

``` text
src/
│
├── core/
│   ├── config/
│   ├── constants/
│   ├── errors/
│   ├── middleware/
│   └── security/
│
├── common/
│   ├── extensions/
│   ├── functions/
│   └── utils/
│       ├── formatters/
│       └── ...
│
├── domain/
│   ├── models/
│   ├── enums/
│   ├── types/
│   └── usecases/
│
├── data/
│   ├── dto/
│   ├── providers/
│   │   ├── db/
│   │   ├── cache/
│   │   ├── messaging/
│   │   └── api/
│   ├── repositories/
│   └── services/
│
├── features/
│   ├── auth/
│   │   ├── controller/
│   │   └── ...
│   ├── users/
│   │   ├── controller/
│   │   └── ...
│   └── ...
│
├── routes/
│   ├── router/
│   └── middlewares/
│
└── main
```

### Main Responsibilities

#### `core/`

Contains foundational application and runtime concerns that are shared
across the backend.

-   `config/`: application configuration, environment loading, and
    configuration composition.
-   `constants/`: stable constants used across multiple areas.
-   `errors/`: shared technical errors and error-handling conventions.
    Domain-specific errors should remain close to the domain that owns
    them.
-   `middleware/`: cross-cutting request-pipeline behavior, such as
    request IDs, logging, CORS, and rate limiting.
-   `security/`: security mechanisms such as password hashing, token
    verification, and security policies implemented by infrastructure.

Keep `core/` focused on application-wide foundations. It should not
become a place for unrelated helpers or business rules.

#### `common/`

Contains generic code that is genuinely reusable and does not belong to
a specific domain or feature.

-   `extensions/`: language or type extensions, where supported and
    useful.
-   `functions/`: small reusable functions.
-   `utils/`: generic utilities such as formatting, encoding, and
    parsing helpers.

A utility used by only one feature should normally remain near that
feature. `common/` should not become a dumping ground.

#### `domain/`

Contains the concepts and rules that express the problem the application
solves, without depending on HTTP, databases, frameworks, or external
services.

-   `models/`: domain entities and domain models.
-   `enums/`: finite domain classifications.
-   `types/`: meaningful domain types that may encapsulate validation,
    behavior, and representation.
-   `usecases/`: application operations that coordinate domain rules to
    accomplish a meaningful task.

A use case is not simply a wrapper around a function or database call.
It represents an operation the application needs to perform, such as
registering a user, approving an order, or changing an account's status.

Keep pure domain calculations in the domain type or rule that owns them
when that is clearer. Use cases coordinate an operation; they should not
become a generic place for every calculation.

#### `data/`

Contains implementations and adapters responsible for obtaining,
storing, translating, or exchanging data with external systems.

-   `dto/`: Data Transfer Objects used to represent external input and
    output formats. DTOs translate data at boundaries; they should not
    become domain models.
-   `providers/`: low-level integrations with data sources and external
    systems.
    -   `db/`: database clients and query-level access.
    -   `cache/`: cache integrations.
    -   `messaging/`: message brokers, queues, and event transports.
    -   `api/`: clients for external APIs.
-   `repositories/`: data-access abstractions and their implementations,
    when a repository boundary is useful. They provide the domain or use
    cases with data-oriented operations without exposing provider
    details.
-   `services/`: infrastructure services that do not fit naturally into
    a repository, such as email delivery, file storage, or external
    identity integration.

Do not create a repository for every provider automatically. A provider
can be used directly by a service or use case when a repository
abstraction does not add a meaningful boundary. Keep the dependency
direction explicit and avoid making domain code depend on database or
framework packages.

#### `features/`

Groups the backend's application-facing capabilities by cohesive area,
such as `auth`, `users`, `orders`, or `billing`.

A feature may contain controllers or handlers that translate transport
requests into application operations and translate results into
transport responses. It may also contain feature-specific coordination
code when that code is not shared elsewhere.

-   `controller/`: request-facing coordination for the feature. It
    validates transport-level input, calls the appropriate use case, and
    maps the result to an HTTP or protocol response. It should not
    contain database queries or duplicate domain rules.
-   Other feature-local files or directories should be added only when
    the feature has a real responsibility that benefits from being kept
    together.

A feature is not the same thing as a use case. A feature groups a
coherent application capability; its controllers expose that capability
through a transport boundary, while use cases perform the application
operations.

#### `routes/`

Defines how incoming endpoints are registered and connected to feature
controllers or handlers.

-   `router/`: route registration and router composition.
-   `middlewares/`: route-specific middleware composition when it
    belongs to routing. General middleware implementations can remain in
    `core/middleware/`.

Keep route declarations separate from the implementation of the
operations they expose. For non-HTTP backends, this boundary can
represent message consumers, RPC registration, or another transport
entry point instead of HTTP routes.

#### `main`

The application entry point. It loads configuration, initializes
infrastructure, composes dependencies, registers routes or transports,
and starts the application.

Keep initialization and dependency composition here; avoid placing
business behavior in the entry point.

### Rust Example Proposal

Rust commonly uses `src/` as the source root, `mod.rs` or module
declarations to define module boundaries, and `Cargo.toml` for package
configuration and dependencies.

The following is one possible mapping of the generic proposal to a Rust
backend. It is not a requirement to create every module or file. Rust
visibility rules and module boundaries should be used intentionally:
expose only what other modules need, and keep implementation details
private by default.

``` text
my_backend/
├── Cargo.toml
├── src/
│   ├── main.rs
│   │
│   ├── core/
│   │   ├── mod.rs
│   │   ├── config/
│   │   │   ├── mod.rs
│   │   │   └── settings.rs
│   │   ├── errors/
│   │   │   ├── mod.rs
│   │   │   └── app_error.rs
│   │   ├── middleware/
│   │   │   ├── mod.rs
│   │   │   └── request_context.rs
│   │   └── security/
│   │       ├── mod.rs
│   │       └── password.rs
│   │
│   ├── common/
│   │   ├── mod.rs
│   │   └── utils/
│   │       ├── mod.rs
│   │       └── ...
│   │
│   ├── domain/
│   │   ├── mod.rs
│   │   ├── models/
│   │   │   ├── mod.rs
│   │   │   └── user.rs
│   │   ├── enums/
│   │   │   ├── mod.rs
│   │   │   └── user_role.rs
│   │   ├── types/
│   │   │   ├── mod.rs
│   │   │   └── email.rs
│   │   └── usecases/
│   │       ├── mod.rs
│   │       └── register_user.rs
│   │
│   ├── data/
│   │   ├── mod.rs
│   │   ├── dto/
│   │   │   ├── mod.rs
│   │   │   └── user_dto.rs
│   │   ├── providers/
│   │   │   ├── mod.rs
│   │   │   ├── db/
│   │   │   │   ├── mod.rs
│   │   │   │   └── postgres.rs
│   │   │   ├── cache/
│   │   │   │   └── mod.rs
│   │   │   └── api/
│   │   │       └── mod.rs
│   │   ├── repositories/
│   │   │   ├── mod.rs
│   │   │   └── user_repository.rs
│   │   └── services/
│   │       ├── mod.rs
│   │       └── email_service.rs
│   │
│   ├── features/
│   │   ├── mod.rs
│   │   ├── auth/
│   │   │   ├── mod.rs
│   │   │   └── controller.rs
│   │   └── users/
│   │       ├── mod.rs
│   │       └── controller.rs
│   │
│   └── routes/
│       ├── mod.rs
│       └── router.rs
│
└── tests/
    └── ...
```

In this example, `main.rs` is the composition root: it wires concrete
implementations to the application and starts the server. `lib.rs` can
be added when the project also needs to expose a reusable library API or
share modules with integration tests and other binaries. It is not
mandatory for every backend.

Rust's ownership and type system can help make boundaries explicit, but
they do not automatically create a good architecture. Prefer concrete
types until there is a real need for a trait boundary, such as
substitutable infrastructure, testing isolation, or multiple
implementations. Avoid creating a trait for every struct by default.

### Node.js Example Proposal

Node.js projects can use JavaScript or TypeScript. The following example
uses TypeScript because explicit types are useful at application and
data boundaries. The same responsibility layout can be used with `.js`
files when working in JavaScript.

``` text
my_backend/
├── package.json
├── tsconfig.json
└── src/
    ├── main.ts
    │
    ├── core/
    │   ├── config/
    │   │   ├── environment.ts
    │   │   └── app_config.ts
    │   ├── errors/
    │   │   └── app_error.ts
    │   ├── middleware/
    │   │   └── request_context.ts
    │   └── security/
    │       └── password.ts
    │
    ├── common/
    │   └── utils/
    │       └── ...
    │
    ├── domain/
    │   ├── models/
    │   │   └── user.ts
    │   ├── enums/
    │   │   └── user_role.ts
    │   ├── types/
    │   │   └── email.ts
    │   └── usecases/
    │       └── register_user.ts
    │
    ├── data/
    │   ├── dto/
    │   │   └── user_dto.ts
    │   ├── providers/
    │   │   ├── db/
    │   │   ├── cache/
    │   │   └── api/
    │   ├── repositories/
    │   │   └── user_repository.ts
    │   └── services/
    │       └── email_service.ts
    │
    ├── features/
    │   ├── auth/
    │   │   └── controller.ts
    │   └── users/
    │       └── controller.ts
    │
    └── routes/
        ├── router.ts
        └── middlewares/
            └── authenticated.ts
```

### Go Example Proposal

Go has a language convention that changes how the feature boundary is
commonly represented. The `internal/` directory restricts packages so
they cannot be imported by code outside the parent module tree. For that
reason, the application code can live under `internal/`, with feature
packages organized inside it.

In this proposal, `internal/` is a Go visibility boundary, not a
replacement for the conceptual `features/` responsibility. The feature
directories remain explicit inside `internal/`.

``` text
my_backend/
├── go.mod
├── go.sum
├── cmd/
│   └── api/
│       └── main.go
│
└── internal/
    ├── core/
    │   ├── config/
    │   ├── errors/
    │   ├── middleware/
    │   └── security/
    │
    ├── common/
    │   └── utils/
    │       └── ...
    │
    ├── domain/
    │   ├── models/
    │   ├── enums/
    │   ├── types/
    │   └── usecases/
    │
    ├── data/
    │   ├── dto/
    │   ├── providers/
    │   │   ├── db/
    │   │   ├── cache/
    │   │   ├── messaging/
    │   │   └── api/
    │   ├── repositories/
    │   └── services/
    │
    ├── features/
    │   ├── auth/
    │   │   └── controller/
    │   └── users/
    │       └── controller/
    │
    └── routes/
        ├── router/
        └── middlewares/
```

The `cmd/api/main.go` file is the executable entry point and composition
root. `internal/` contains application packages that should remain
private to this Go module. Go does not require this exact layout; it is
a convention that provides a useful import boundary. For a small
service, `main.go` may also live at the module root if that is simpler.

### Architectural Notes

-   **Keep dependencies pointing inward.** Domain concepts and use cases
    should not depend on HTTP frameworks, database drivers, or vendor
    SDKs.
-   **Treat DTOs as boundary representations.** Convert external
    payloads into domain inputs rather than allowing transport formats
    to spread through the domain.
-   **Use providers for external integrations.** A database driver,
    cache client, message broker, or third-party API belongs behind a
    data boundary.
-   **Repositories are optional.** Add them when they provide a
    meaningful abstraction over data access; do not create empty
    interfaces or pass-through layers without a reason.
-   **Use cases represent application operations.** Keep them focused on
    meaningful tasks and coordinate domain rules and required
    dependencies.
-   **Features group cohesive capabilities.** They expose application
    behavior through controllers or handlers; they are not substitutes
    for domain models or use cases.
-   **Keep transport concerns at the edge.** HTTP routes, RPC endpoints,
    and message consumers should translate incoming data and invoke
    application behavior.
-   **Do not force identical structures across languages.** Preserve
    responsibilities while respecting each language's conventions and
    ecosystem.

The goal is not to maximize the number of folders or abstractions. The
goal is to make responsibilities recognizable, dependencies controlled,
and the codebase easy to navigate as it grows.
