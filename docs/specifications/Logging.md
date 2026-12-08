# Logging Specification

This document specifies how log messages are produced, carried, stored, and retrieved across an
Artie, from the microservices on the SBCs down to the firmware on the MCUs. It covers
production logging - the logs that are kept, and that Artie Workbench shows.

## Overview

```
 SBC microservice                         MCU firmware
 ----------------                         ------------
 artie_logging                            firmware logging library
        |                                        |
        | JSON over TLS/TCP                      | PSACP, low priority, log topic
        v                                        v
 +-----------------------------+          Data Collector, on an SBC
 | Log Collector               | <------- turns each CAN log message into a log record
 | Fluent Bit, in artie-base   |
 +-----------------------------+
        |
        | files of log records
        v
 Artie API server  -- /logs/recent, /logs/query, /logs/services -->  Artie Workbench
```

Every log message ends up as one [log record](#the-log-record) with the same fields whether it came
from a Python service or an MCU.

## Log levels

| Level      | Value | Use |
|------------|:-----:|-----|
| `DEBUG`    | 0     | Detail for diagnosing a problem. Off by default. |
| `INFO`     | 1     | Normal operation worth recording. |
| `WARNING`  | 2     | Something suspicious that is probably transient. |
| `ERROR`    | 3     | A recoverable failure that probably degrades the component, for example a submodule that stopped responding. |
| `CRITICAL` | 4     | An unrecoverable failure. In firmware for example, the cause of a reset (logged at the next power-up). |

`UNKNOWN` is never produced. A consumer uses it for a record if it can't figure out the level for some reason.

A component logs at its configured level and above. The default should be `INFO`.

- Services read their level from `ARTIE_LOG_LEVEL` (or a `--loglevel` argument, where they have one).
- Firmware sets its level at compile time with `LOG_LEVEL`. Release builds should compile out `DEBUG`.
  This specification does not preclude firmware from being able to set its log level at runtime, but it does not require it either.

## The log record

A log record is a JSON object with these fields:

| Field | Type | Required | Meaning |
|---|---|:---:|---|
| `timestamp` | string | yes | When the message was logged, as ISO 8601 in UTC with milliseconds, e.g., `2026-11-21T18:04:05.123Z`. For MCU messages, when the Data Collector received it. |
| `level` | string | yes | One of the [log levels](#log-levels), by name. |
| `message` | string | yes | The log message. |
| `artieid` | string | yes | The Artie that logged it (`ARTIE_ID`). |
| `servicename` | string | yes | The component that logged it: the service name given to `artie_logging.init()`, or `mcu/<node>` for an MCU (see [Forwarding CAN logs](#forwarding-can-logs)). |
| `processname` | string | no | The process that logged it, if there is one. |
| `threadname` | string | no | The thread that logged it, if there is one. |
| `submodule` | string | no | The part of the component the message is about, for example the submodule that stopped working. |
| `node` | integer | no | For MCU messages, the CAN address of the node that sent it. |
| `uptime_ms` | integer | no | For MCU messages, the node's uptime when it logged the message. |

Consumers must ignore fields they do not know to allow for fields to be added later.

## Service logging

Python services log through `artie_util.artie_logging`:

```python
from artie_util import artie_logging as alog

alog.init("my-service", args)      # once, at start-up
alog.info("Started")
alog.exception("Could not read sensor", e, stack_trace=True)
```

`init()` takes the service's name, which becomes `servicename` in every record, and reads its
configuration from the environment. The `artie-base` and robot Helm charts set these for every
container:

| Variable | Meaning |
|---|---|
| `ARTIE_ID` | The Artie, for `artieid`. |
| `ARTIE_LOG_LEVEL` | The log level. Default `INFO`. |
| `ARTIE_RUN_MODE` | `production`, `integration`, `development`, `sanity` or `unit`. |
| `LOG_COLLECTOR_HOSTNAME` | The Log Collector's host, `log-collector-<artieId>` in a deployment. |
| `LOG_COLLECTOR_PORT` | The Log Collector's port, 5170. |

In `production` and `integration` run modes, each record goes to the Log Collector and to stdout.
In `development`, `sanity` and `unit` modes it goes to stdout only.

Sending to the Log Collector:

- Each record is sent as one JSON object over TLS on TCP.
- Sending never blocks the service. Records wait in a queue of 1000 and are sent by a background
  process; when the queue is full, new records are dropped (and the drop is printed).
- If the Log Collector cannot be reached, records are dropped.

Exceptions are logged rather than allowed to crash the service, as [Error Handling](./ErrorHandling.md)
requires: `exception()` logs at `ERROR`, with a stack trace if asked.

## Firmware logging over CAN

### Transport

A log message is one [PSACP](./CANProtocol.md#pubsub-artie-can-protocol-psacp) message:

- **Low priority** pub/sub (ID prefix `110`)
- **The log topic.** `0x01`, reserved for logs by all nodes (see [the reserved topic values](./CANProtocol.md#pubsub-artie-can-protocol-psacp)).
- **The user-assigned priority** follows the level, so that more serious messages win arbitration:

  | Level | `pp` |
  |---|---|
  | `CRITICAL` and `ERROR` | `00` (HIGH) |
  | `WARNING` | `01` (MED-HIGH) |
  | `INFO` | `10` (MED-LOW) |
  | `DEBUG` | `11` (LOW) |

- The sender address in the CAN ID identifies the node.

PSACP has no acknowledgment or retransmission. A log message that is damaged in transit is
dropped whole.

### Payload

The PSACP message is a fixed header followed by text:

| Offset | Size | Field |
|---|---|---|
| 0 | 1 | Format version, `0x01` |
| 1 | 1 | Level, as its [value](#log-levels) (0 to 4) |
| 2 | 4 | Uptime in milliseconds, unsigned, little-endian |
| 6 | 1 | Submodule name length `N`, 0 to 32 |
| 7 | `N` | Submodule name, ASCII, not NUL-terminated |
| 7 + `N` | rest | Message, UTF-8, not NUL-terminated |

A PSACP message is at most 527 bytes, so the message text is at most `520 - N` bytes; a longer
message is truncated. A receiver ignores a message whose format version it does not know.

There is no timestamp, because an MCU may not have an RTC. The Data Collector stamps each message on
arrival instead. The uptime orders one node's messages, and an uptime that goes backwards shows a reset.

We use a binary header rather than MsgPack because MCU logging must be possible from all manner of contexts,
including fault handlers and the bootloader, without a heap or an encoder.

### Firmware rules

- Log through the ArDK firmware library, which implements the above. The `errors` firmware library's
  `log_debug()` to `log_error()` should become that library's interface. **TODO**
- After a reset, read the reset cause, and if it was not a normal power-up, log it at `CRITICAL`
  once the CAN bus is up.
- Keep logging off the hot path. Compile out `DEBUG` in release builds, and rate-limit anything
  that could repeat quickly.

## Forwarding CAN logs

The Data Collector serves as the translator from the MCU layer to the services layer.
It subscribes to the PSACP log topic and turns each message into a
[log record](#the-log-record):

| Record field | From |
|---|---|
| `timestamp` | The time the Data Collector received the message (which in practice should be extremely close to the event being logged) |
| `level` | The level byte |
| `message` | The message text |
| `submodule` | The submodule name, if any |
| `node` | The sender address from the CAN ID |
| `uptime_ms` | The uptime field |
| `servicename` | `mcu/<node name>`, from the Artie's hardware configuration; `mcu/<address>` if the address is not in it |
| `artieid` | The Data Collector's own `ARTIE_ID` |

It sends the record to the Log Collector the same way a service does, so to everything downstream,
MCU logs and service logs look the same.

## Collection and storage

The Log Collector is Fluent Bit, deployed by the `artie-base` chart as `log-collector-<artieId>`:

- It accepts JSON log records over TLS on TCP port 5170 (by default), tagged as `artie_logs`.
- It writes them to files under `/data/logs`, one record per line, as plain JSON - which is
  what the API server reads.

**TODO:** retention. Requirement SC2 requires that logs can be deleted from Workbench; nothing yet says how
long they are kept, or how files are rotated. They should be packaged up as part of an experiment's artifacts.

## Retrieval

The API server serves the stored logs to Workbench and other clients as documented in
[the logging API](../../services/artie-api-server/docs/services/api-logging.md), which, with
`artie-tooling`'s `LoggingClient`, is the contract:

- `GET /logs/recent` - the records from the last N seconds.
- `GET /logs/query` - records filtered by time range, level, contents, service, process and thread.
- `GET /logs/services` - the values of `servicename` that appear in the logs.

Filters:

- `level` returns records at or above that level.
- `service` matches the record's `servicename`.
- Times are ISO 8601, as in the records.

**TODO:** live streaming. W10 wants logs live-streamed; the logging API's own TODO notes that
polling `/logs/recent` is not a good way to do that, and that a different egress is needed.

## Debug output (not covered)

Two kinds of debug output are not log records and are not collected:

- `artie-can`'s `ARTIE_CAN_LOG()`, compiled in only with `ARTIE_CAN_LOGGING_ENABLED`, which
  prints to stdout for debugging the library itself.
- printf output from firmware over UART or USB while developing it.

## Open items

These are deviations where the code does not yet do what this document says. Each one is a TODO
that needs to get fixed at some point.

| Where | Today | This specification |
|---|---|---|
| `artie_logging` | `timestamp` is `%Y-%m-%d %H:%M:%S` in local time, with no timezone and whole seconds | ISO 8601, UTC, milliseconds |
| `artie_logging` | No `critical()` function | A `CRITICAL` level |
| Fluent Bit `config.conf` | File output in `out_file` format (`artie_logs: [<time>, {...}]`), into a file named after the tag | Plain JSON, one record per line, in a file the API server finds. As things stand the API server can read none of the stored logs. |
| API server `logs_api.py` | `GET /logs/live` | `GET /logs/recent` |
| API server `logs_api.py` | `POST /logs/query` with a JSON body (`start_time`, `message_contains`, ...) | `GET /logs/query` with query parameters (`starttime`, `messagecontains`, ...), as the API doc and client use |
| API server `logs_api.py` | Matches `level` exactly | At or above |
| API server `logs_api.py` | Filters and lists services by a `service` field | By `servicename`. Records have no `service` field, so today the service filter never matches and the services list is always empty. |
| Logging API doc | Records in responses have no `artieid` | Records are returned with all their fields |
| `artie-tooling` `LoggingClient` | `LogLevel` has no `CRITICAL` or `UNKNOWN`, so a record with either raises an error | All levels, and `UNKNOWN` |
| `errors` firmware library | `log_*()` only `printf`; no `CRITICAL`; `LOG_LEVEL` defaults to `INFO` rather than `LOG_LEVEL_INFO` | Logs over CAN as specified |
| Error Handling | The CAN Bus Error Specification is a TODO | Errors are logged as specified in [Firmware logging over CAN](#firmware-logging-over-can) |
| Data Collector (SC6) | Does not exist | Forwards CAN logs as specified |
