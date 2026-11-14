# ArDK – Agent Guidelines

## Overview

`ArDK` is the **Artie Development Kit** - the libraries, platform services, base
Docker images and firmware libraries that an Artie application or driver is built
*on top of*. It is the leaf of the Artie dependency graph: nothing it builds
comes from another component.

The project documentation, getting started guide and architecture overview live
in the main repository: https://github.com/ArtieBots/Artie

## Key Components

- `libraries/` - the Python (and C/C++) libraries:
  - `artie-util` - grab‑bag of helpers used by most other libraries.
  - `artie-i2c` / `artie-gpio` - uniform interfaces to the SBC I2C and GPIO
    subsystems, with mocks for testing.
  - `artie-can` - C/C++ and Python implementation of the Artie CAN protocol;
    heapless so it runs both on an OS and bare‑metal (UDP‑multicast backend for
    tests). See `docs/specifications/CANProtocol.md`.
  - `artie-service-client` - exposes the Artie microservices to one another and
    to upper layers (RPC + pub/sub); services derive from its `ArtieService`
    class and communicate through well‑defined interfaces.
  - `artie-tooling` - code common to the Artie tooling infrastructure (Artie
    Tool, Artie Workbench, Artie CLI), e.g. the `ArtieProfile` dataclass and API clients.
- `services/` - the platform microservices:
  - `artie-api-server` - the single HTTPS point of ingress/egress to the cluster.
  - `artie-service-broker` - RPC broker (RPyC) with runtime service discovery.
  - `artie-pubsub-broker` - topic/message delivery (Apache Kafka).
  - `telemetry/` - log collector (Fluent Bit) and metrics collector (Prometheus).
- `base-image/` - the `artie-base` Docker image (`Dockerfile`) that Artie
  containers derive from, plus `Dockerfile.pico` for firmware builds.
- `firmware/libraries/` - reusable Pico firmware libraries: `leds`, `errors`,
  `cmds`, `messages` (and `firmware/bootloader/`).
- `deploy/artie-base/` - the Helm chart that deploys the platform services onto
  an Artie cluster. See `deploy/HELM_ARCHITECTURE.md`.
- `.artie/tasks/` - this component's own Artie Tool build/deploy task
  definitions.

## Development & Testing

- Application libraries and services build inside the `artie-base` image; other
  build tasks pull it in via their Dockerfiles. Adding a library usually means
  adding it to the base image and letting Artie Tool rebuild the dependency chain.
- ArDK components *should* have their own test suites - one for each. They currently
  are hit-and-miss on this. Python unit tests should run with `pytest`;
  C/C++ tests via each library's `run_tests.py` / `build_and_test_c.ps1`.
- Build/test through Artie Tool, e.g. `artie-tool build --component ardk`.
- CI (`.circleci/config.yml`) builds the base image, the platform services and
  the telemetry collectors, and runs the library and service test suites.

## Adding an Interface

All Artie services communicate through well‑defined interfaces. A new interface
requires all of:

- an interface definition in
  `libraries/artie-service-client/src/artie_service_client/interfaces/`
- an API server definition in
  `services/artie-api-server/docs/api-interface-<your-interface>.md`
- a client implementation in
  `libraries/artie-tooling/src/artie_tooling/api_clients/<your_interface>_client.py`

And almost certainly a new addition to Artie CLI along with tests.

## Contribution Guidelines

- Follow `docs/contributing/library-contributions.md`.
- Follow `docs/specifications/ErrorHandling.md`.
- Components are versioned independently, coordinated by a release manifest; bump
  the affected library's own version when its public API changes. A library's version
  lives only in its `pyproject.toml` (it publishes to PyPI on its own); the repo `VERSION`
  is the version of ArDK's images.
- Libraries reach PyPI only through CI, from a tag `<library>-v<version>`; see
  `docs/contributing/publishing-to-pypi.md`. Never upload by hand.
- Libraries declare dependency *ranges*. Exact versions for the base image go in
  `base-image/constraints.txt`.
- Keep protocol specifications in `docs/specifications/` in sync with the
  libraries that implement them.
- Firmware libraries must stay **heapless** and buildable against the Pico SDK.
