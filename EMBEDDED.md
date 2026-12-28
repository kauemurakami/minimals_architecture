[![🇺🇸
English](https://img.shields.io/badge/🇺🇸-English-orange?style=flat&labelColor=f5f5f5)](EMBEDDED.md)
[![🇧🇷
Português](https://img.shields.io/badge/🇧🇷-Português-green?style=flat&labelColor=f5f5f5)](EMBEDDED.pt.md)
[![🇪🇸
Español](https://img.shields.io/badge/🇪🇸-Español-red?style=flat&labelColor=f5f5f5)](EMBEDDED.es.md)

# minimals_architecture --- Embedded

[![→
PROPOSAL](https://img.shields.io/badge/→_PROPOSAL-6f42c1?style=for-the-badge)](README.md)
[![→
FRONTEND](https://img.shields.io/badge/→_FRONTEND-02569B?style=for-the-badge)](FRONTEND.md)
[![→
BACKEND](https://img.shields.io/badge/→_BACKEND-0F766E?style=for-the-badge)](BACKEND.md)
[![→
EMBEDDED](https://img.shields.io/badge/→_EMBEDDED-D97706?style=for-the-badge)](EMBEDDED.md)

### Embedded Generic Proposal

Embedded systems apply the same responsibility-oriented principles as
the frontend and backend proposals. The structure remains recognizable,
but its implementation is adapted to devices that interact with physical
hardware.

An embedded application may read sensors, control actuators, communicate
with other devices, store information, and execute tasks under resource
or timing constraints. These concerns should remain separated so that
hardware details do not spread into application behavior.

A sensor is not a feature. It is a data source accessed through a
provider. An accelerometer, for example, supplies acceleration readings.
A use case may interpret those readings to calculate a vibration level.
A feature may then use that use case, together with other capabilities,
to monitor industrial equipment and trigger an alarm.

``` text
src/
│
├── core/
│   ├── config/
│   ├── constants/
│   ├── errors/
│   ├── hardware/
│   │   ├── gpio/
│   │   ├── i2c/
│   │   ├── spi/
│   │   └── uart/
│   └── runtime/
│       ├── scheduler/
│       └── tasks/
│
├── common/
│   ├── extensions/
│   ├── functions/
│   └── utils/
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
│   │   ├── sensors/
│   │   ├── actuators/
│   │   ├── communication/
│   │   └── storage/
│   ├── repositories/
│   └── services/
│
├── features/
│   ├── industrial_monitoring/
│   │   ├── components/
│   │   ├── controller/
│   │   └── ...
│   └── components/
│
└── main
```

### Main Responsibilities

#### `core/`

Contains the foundations required to run the device and interact with
its hardware.

-   `config/`: board configuration, pin assignments, clock settings, and
    device-level configuration.
-   `constants/`: stable values shared across the application, such as
    protocol identifiers or hardware-independent limits.
-   `errors/`: shared technical error types and error-handling
    conventions.
-   `hardware/`: low-level access to hardware capabilities and
    communication buses.
    -   `gpio/`: digital input/output and pin-level operations.
    -   `i2c/`: I²C bus access and shared bus configuration.
    -   `spi/`: SPI bus access and shared bus configuration.
    -   `uart/`: serial communication primitives.
-   `runtime/`: integration with the device execution model.
    -   `scheduler/`: scheduling support when the platform uses a
        scheduler or RTOS.
    -   `tasks/`: task definitions and runtime coordination when
        concurrent tasks are used.

Not every board uses every bus or a real-time operating system. Include
only the parts required by the target device. Keep board-specific
details in configuration and hardware implementations rather than
spreading pin numbers or bus setup throughout the application.

#### `common/`

Contains generic reusable code that does not belong to a specific
hardware component, domain concept, or feature.

-   `extensions/`: reusable extensions where supported by the language.
-   `functions/`: small reusable functions.
-   `utils/`: generic helpers such as unit conversion, formatting,
    buffers, or data manipulation.

Utilities should remain independent of specific sensors or application
features. A helper used only by one sensor driver should stay with that
provider.

#### `domain/`

Contains the concepts and rules that describe the problem the device
solves, independently of a specific board, sensor model, vendor library,
or communication bus.

-   `models/`: domain entities and structured concepts, such as a
    machine status or a measurement record.
-   `enums/`: finite domain classifications, such as operating modes or
    alarm states.
-   `types/`: meaningful types that may encapsulate validation, units,
    constraints, and behavior, such as `Temperature`, `Acceleration`, or
    `VibrationLevel`.
-   `usecases/`: application operations that coordinate domain rules and
    required data sources to accomplish a meaningful task.

A calculation can belong to a domain type or rule when it is a
self-contained domain behavior. A use case is appropriate when the
operation coordinates inputs, applies domain behavior, and produces an
application-relevant result.

For example, converting a raw accelerometer reading into acceleration
units may belong to the provider or a measurement type, depending on
whether it is hardware-specific. Calculating a vibration indicator from
a series of acceleration samples and evaluating it against domain
thresholds may belong to a vibration-analysis use case.

#### `data/`

Contains adapters that obtain, store, translate, or exchange data with
hardware components and external systems.

-   `dto/`: boundary representations used when data must be translated
    between external formats and application/domain representations. Not
    every embedded project needs DTOs.
-   `providers/`: integrations with concrete data sources and hardware
    capabilities.
    -   `sensors/`: sensor drivers and adapters, such as accelerometers,
        gyroscopes, temperature sensors, humidity sensors, pressure
        sensors, and distance sensors.
    -   `actuators/`: adapters for components that perform physical
        actions, such as servos, relays, motors, LEDs, and displays.
    -   `communication/`: integrations for Wi-Fi, Bluetooth, Ethernet,
        CAN, MQTT, or other communication mechanisms.
    -   `storage/`: integrations for EEPROM, flash memory, SD cards,
        filesystems, or other storage media.
-   `repositories/`: data-access abstractions and implementations that
    combine or expose data to use cases when a repository boundary is
    useful.
-   `services/`: infrastructure services that coordinate technical
    capabilities and do not fit naturally into a provider or repository,
    such as telemetry delivery or device connectivity management.

A provider encapsulates the concrete component or library. The rest of
the application should not need to know the vendor-specific API or
driver details.

Do not create a repository for every sensor. A use case can depend on a
provider-facing abstraction directly when that is the simplest clear
design. Introduce a repository when it provides a meaningful data
boundary, such as combining multiple sensors, caching readings, or
exposing a coherent set of measurements.

#### `features/`

Groups cohesive applications or device capabilities that use providers,
domain concepts, and use cases together.

Examples include `industrial_monitoring`, `smart_environment`,
`access_control`, or `robot_navigation`.

A feature is not a sensor, actuator, communication protocol, or driver.
Those are infrastructure capabilities. A feature represents what the
device does with those capabilities.

-   `components/`: feature-specific components that compose part of the
    feature's behavior.
-   `controller/`: coordinates the feature's application flow, such as
    starting monitoring, handling state transitions, or reacting to
    events.
-   Other feature-local directories should be introduced only when a
    real responsibility requires them.

The top-level `features/components/` directory is reserved for
components genuinely shared by unrelated features. Keep feature-specific
components inside their feature rather than promoting them prematurely.

#### `main`

The device entry point and composition root. It initializes the board
and required hardware, configures providers, composes repositories and
use cases, starts tasks or the main loop, and launches the device
behavior.

Keep `main` focused on initialization and dependency composition. It
should not become the place for sensor logic, domain calculations, or
feature behavior.

### Example: Accelerometer-Based Vibration Monitoring

Consider a device that monitors industrial equipment using an
accelerometer.

``` text
src/
│
├── core/
│   ├── config/
│   │   └── board_config
│   ├── hardware/
│   │   └── i2c/
│   └── runtime/
│
├── domain/
│   ├── types/
│   │   ├── acceleration
│   │   └── vibration_level
│   └── usecases/
│       └── vibration_analysis
│
├── data/
│   ├── providers/
│   │   └── sensors/
│   │       └── accelerometer/
│   │           ├── accelerometer_provider
│   │           └── ...
│   └── repositories/
│       └── vibration_repository
│
├── features/
│   └── industrial_monitoring/
│       ├── controller/
│       └── components/
│
└── main
```

The responsibilities are distinct:

1.  **Accelerometer provider:** communicates with the physical sensor,
    reads raw samples, and handles sensor-specific details such as
    register access, calibration data, and conversion to physical units
    when appropriate.
2.  **Repository (optional):** provides a coherent stream or collection
    of measurements to the application. It may combine samples, manage
    buffering, or hide how readings are obtained.
3.  **Vibration analysis use case:** processes a set or stream of
    acceleration measurements, calculates the required vibration
    indicator, and evaluates domain thresholds.
4.  **Industrial monitoring feature:** decides how the application
    responds to the result, for example updating device state, recording
    an event, or requesting an actuator to trigger an alarm.
5.  **Actuator provider:** controls the physical alarm, relay, or
    indicator without exposing its hardware-specific API to the feature.

``` text
Physical Accelerometer
        |
        v
Accelerometer Provider
        |
        v
   Repository
   (if needed)
        |
        v
Vibration Analysis
     Use Case
        |
        v
Industrial Monitoring
      Feature
        |
        v
   Alarm Controller
        |
        v
   Actuator Provider
        |
        v
 Physical Alarm / Relay
```

The repository is optional in this flow. The important boundary is that
the use case works with meaningful measurement data and does not depend
on the accelerometer's vendor library.

### Platform Considerations

The same responsibility structure can be applied to microcontrollers and
single-board computers, but their runtime and hardware capabilities are
different.

#### Arduino and Microcontrollers

On Arduino-class boards and microcontrollers such as ESP32 or STM32:

-   The application may use `setup()` and `loop()`, an RTOS, interrupts,
    or event-driven execution.
-   Memory and processing constraints may favor static allocation,
    fixed-size buffers, and simpler dependency composition.
-   Hardware access is often provided by board support packages, HALs,
    peripheral drivers, or vendor libraries.
-   File systems, dynamic loading, and operating-system services may not
    exist.

The architecture should not require features such as dynamic allocation,
threads, or filesystem access when the target platform does not support
them or cannot afford their cost.

#### Raspberry Pi and Single-Board Computers

On a Raspberry Pi or a similar Linux-based single-board computer:

-   The application can use operating-system services, processes,
    threads, filesystems, and standard networking.
-   GPIO, I²C, SPI, and serial access are exposed through
    operating-system interfaces or libraries.
-   The runtime may use a normal application loop, asynchronous
    execution, or a task system.
-   Providers can encapsulate Linux device interfaces, external
    libraries, and hardware modules.

A Raspberry Pi application may look closer to a conventional backend in
its runtime, but its hardware integrations still belong behind
providers.

### Architectural Notes

-   **Sensors are providers, not features.** They supply measurements
    and encapsulate hardware-specific communication.
-   **Actuators are providers, not features.** They expose physical
    actions such as switching a relay or moving a motor.
-   **Use cases interpret and coordinate.** They apply domain behavior
    to measurements and other inputs to produce meaningful application
    results.
-   **Features represent what the device does.** They combine use cases
    and infrastructure capabilities into cohesive device applications.
-   **Keep hardware details at the boundary.** Vendor libraries,
    register maps, pin assignments, and bus-specific code should not
    leak into domain rules.
-   **Repositories are optional.** Use them when they provide a useful
    data boundary, not simply because a sensor exists.
-   **Runtime choices are platform-specific.** The architecture should
    work with a simple main loop, an RTOS, or an operating-system
    process without forcing one execution model.
-   **Respect resource constraints.** Abstractions should clarify
    responsibilities without introducing unnecessary allocation,
    indirection, or runtime overhead.

The goal is to keep the same architectural language across frontend,
backend, and embedded systems while allowing each platform to use its
own idioms and constraints. The structure should make responsibilities
recognizable, not impose ceremony on small projects.
