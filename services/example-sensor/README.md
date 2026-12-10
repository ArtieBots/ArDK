# Example Sensor Service

A minimal sensor service that fakes an IMU (`imu-1`). It exists mostly for testing: the
Pub/Sub broker integration tests
([pubsub-broker-integration-tests.yaml](../../.artie/tasks/test-tasks/misc-micro-services/pubsub-broker-integration-tests.yaml))
drive it with `artie-cli imu ...` and subscribe to the data it streams. It is also a small
example of a service built on the ArDK libraries.

It is built as the `artie-test-sensor-service` image, arm64 only
([test-sensor-service.yaml](../../.artie/tasks/build-tasks/test-services/test-sensor-service.yaml)).
