# Library Requirements

[Back to Library Contributions](../contributing/library-contributions.md) | [All requirements](https://github.com/ArtieBots/Artie/blob/main/docs/requirements/README.md)

Terms such as *SBC* are defined in the [glossary](https://github.com/ArtieBots/Artie/blob/main/docs/requirements/README.md#glossary).

ArDK (Artie Development Kit) is a set of libraries and base software components required for integration with Artie Tool and Artie Workbench.

ArDK's other requirements are kept next to the contribution guides that cover them:
- The firmware bootloader: [Firmware Requirements](https://github.com/ArtieBots/Artie/blob/main/docs/requirements/firmware-requirements.md)
- The services in the base Helm Chart: [Chart Requirements](https://github.com/ArtieBots/ArtieTool/blob/main/docs/requirements/chart-requirements.md).

## ArDK CAN Library

ArDK comes with a CAN library equipped with a protocol that allows for virtually all communication within the robot to go over CAN bus.

| ID | Name | Description | Milestone |
| :---: | :---: | ----- | :---: |
| CL1 | Programming Language | ArDK CAN must be provided in the C programming language without any use of the standard library. It must also be provided in Python (possibly by means of a foreign function interface) for use by SBC applications. | Aardvark |
| CL2 | Specification | The ArDK CAN library must adhere to the Artie CAN specification, documented in its own document: [CANProtocol](https://github.com/ArtieBots/ArDK/blob/main/docs/specifications/CANProtocol.md). | Aardvark |
| CL3 | Hardware Interface | The ArDK CAN library must communicate with the CAN bus by means of a well-defined hardware interface API, provided by the application that incorporates the library. For example, the Pico 1 might communicate with CAN over SPI, in which case the hardware interface is a SPI driver provided to the ArDK CAN library. | Aardvark |
| CL4 | Hard Real Time Constraints | The ArDK CAN library must make no significant contributions to the time duration of a CAN transaction. The bulk of the time spent on a transaction must instead be composed of actual CAN traffic (and whatever application-specific processing is required). | Aardvark |

## Firmware Libraries

ArDK comes with firmware libraries to make common tasks in the various MCUs off-the-shelf, reusable, and maintainable.

| ID | Name | Description | Milestone |
| :---: | :---: | ----- | :---: |
| FL1 | MCU Compatibility | All firmware libraries must be compatible with Raspberry Pi Pico 1. Pico 2 support is reserved for the future. Where possible, libraries should be hardware agnostic, often by dependency injection of memory-mapped hardware peripherals or pins. | Aardvark |
| FL2 | Error Library | ArDK must come equipped with a FW library that can be used by the MCUs to process and propagate errors according to the [error-handling document](https://github.com/ArtieBots/ArDK/blob/main/docs/specifications/ErrorHandling.md). | Aardvark |
| FL3 | LED Library | ArDK must come equipped with a FW library that can be used to manipulate an on-board LED. The following LED states must be supported: ON, OFF, HEARTBEAT. | Aardvark |
| FL4 | Logging Library | ArDK must come equipped with a FW library that can be used to log messages to the CAN bus which conform to [the logging specification](https://github.com/ArtieBots/ArDK/blob/main/docs/specifications/Logging.md) for data capture and retention during experiments. | Aardvark |

## Software Libraries

ArDK comes with several software libraries for use in making Artie Framework-compliant applications. These libraries can be used by Docker images.

| ID | Name | Description | Milestone |
| :---: | :---: | ----- | :---: |
| SL1 | Artie GPIO | ArDK must provide a GPIO library for use on SBCs. | Aardvark |
| SL2 | Logging | ArDK must provide a logging library that can be used to log messages to the Log Collector service. | Aardvark |
| SL3 | Metrics Collecting | ArDK must provide a metrics collecting library that can be used to log metrics to the Metrics Collector service. | Aardvark |
| SL4 | RPC | ArDK must provide a library for doing remote procedure calls, which must be compatible with the RPC service. | Aardvark |
| SL5 | Pub/Sub | ArDK must provide a library for the publisher/subscriber paradigm of interprocess communication, which must be compatible with the pub/sub service. | Aardvark |
| SL6 | FW Update | ArDK must provide a library for updating the firmware images on MCUs attached to the CAN bus. | Aardvark |

## Base Images

ArDK provides base Docker images for easy integration with Artie Framework.

| ID | Name | Description | Milestone |
| :---: | :---: | ----- | :---: |
| BI1 | SBC Base Image | ArDK must provide a base image for all applications that are meant to run containerized on an SBC. This image must come pre-equipped with *at least* the following software libraries: Artie GPIO (SL1) Logging (SL2) Metrics (SL3) RPC (SL4) Pub/sub (SL5) FW Updates (SL6) Artie CAN (CL1) | Aardvark |

[Back to Library Contributions](../contributing/library-contributions.md) | [All requirements](https://github.com/ArtieBots/Artie/blob/main/docs/requirements/README.md)
