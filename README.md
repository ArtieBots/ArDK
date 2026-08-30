# ArDK

The Artie Development Kit.

Libraries, services, base Docker images and firmware libraries for the Artie
developmental robotics platform. This is what you build an Artie application or a
driver *on top of*.

- `libraries/` - the Python libraries: `artie-util`, `artie-i2c`, `artie-gpio`,
  `artie-can`, `artie-service-client`, `artie-tooling`
- `services/` - the platform services: API server, RPC broker, pub/sub broker, telemetry
- `base-image/` - the `artie-base` Docker image that Artie containers derive from
- `firmware/libraries/` - reusable Pico firmware libraries (`leds`, `errors`, `cmds`)
- `deploy/artie-base/` - the Helm chart that deploys the platform services

## About Artie

Artie is an open source developmental robotics platform. The documentation,
the getting started guide and the architecture overview live in the main
repository: https://github.com/ArtieBots/Artie

This repository was split out of that one; its history is preserved.
