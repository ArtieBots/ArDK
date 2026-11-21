# Logging Specification

**Status: draft.** Most of this writes down what Artie's services already do. Where the
existing pieces disagree, this document says which way it should go, and the places that do
not match yet are listed under [Known deviations](#known-deviations). Decisions that are still
open are marked **Open** and collected under [Open questions](#open-questions).

This document specifies how log messages are produced, carried, stored and retrieved across an
Artie, from the microservices on the SBCs down to the firmware on the MCUs. It covers
production logging - the logs that are kept, and that Artie Workbench shows. Debug output during
development is out of scope (see [Debug output](#debug-output-not-covered)).

Requirements this specification serves, in the
[Artie requirements](https://github.com/ArtieBots/Artie/blob/main/docs/requirements/README.md):

| ID | Requirement |
|---|---|
| SL2 | A logging library for applications, logging to the Log Collector service |
| FL4 | A firmware library that logs to the CAN bus, for data capture and retention during experiments |
| FL2 | A firmware library that processes and propagates errors (see also [Error Handling](./ErrorHandling.md)) |
| FW4 | The firmware bootloader logs its activity and status over the CAN bus |
| SC2 | A Log Collector service, storing logs so Workbench can access, display and delete them |
| SC6 | A Data Collector service that forwards everything on the CAN bus to the Log Collector |
| W10 | Workbench live-streams logs and queries them by timestamp, level and contents |

## Overview

```
 SBC microservice                         MCU firmware
 ----------------                         ------------
 artie_logging (SL2)                      firmware logging library (FL4)
        |                                        |
        | JSON over TLS/TCP                      | PSACP, low priority, log topic
        v                                        v
 +-----------------------------+         Data Collector (SC6), on an SBC
 | Log Collector (SC2)         | <------- turns each CAN log message into a log record
 | Fluent Bit, in artie-base   |
 +-----------------------------+
        |
        | files of log records
        v
 Artie API server  -- /logs/recent, /logs/query, /logs/services -->  Artie Workbench (W10)
```

Every log message ends up as one [log record](#the-log-record): the same fields whether it came
from a Python service or an MCU.

## Log levels

| Level | Value | Use |
|---|:---:|---|
| `DEBUG` | 0 | Detail for diagnosing a problem. Off by default. |
| `INFO` | 1 | Normal operation worth recording. |
| `WARNING` | 2 | Something suspicious that is probably transient: a slow response, a partial read. |
| `ERROR` | 3 | A recoverable failure that probably degrades the component, for example a submodule that stopped responding. |
| `CRITICAL` | 4 | An unrecoverable failure. In firmware, the cause of a reset, logged at the next power-up. |

`UNKNOWN` is never produced. A consumer uses it for a record whose level it cannot read.

The levels match Python's `logging` levels and [Error Handling](./ErrorHandling.md)'s firmware
error categories (warning, error, critical). The value is what goes on the wire where a level has
to be encoded as a number (see [Firmware logging over CAN](#firmware-logging-over-can)).

A component logs at its configured level and above. The default is `INFO`.

- Services read their level from `ARTIE_LOG_LEVEL` (or a `--loglevel` argument, where they have one).
- Firmware sets its level at compile time with `LOG_LEVEL`. Release builds should compile out `DEBUG`.

## The log record

A log record is a JSON object with these fields:

| Field | Type | Required | Meaning |
|---|---|:---:|---|
| `timestamp` | string | yes | When the message was logged, as ISO 8601 in UTC with milliseconds: `2026-11-21T18:04:05.123Z`. For MCU messages, when the Data Collector received it. |
| `level` | string | yes | One of the [log levels](#log-levels), by name. |
| `message` | string | yes | The log message. |
| `artieid` | string | yes | The Artie that logged it (`ARTIE_ID`). |
| `servicename` | string | yes | The component that logged it: the service name given to `artie_logging.init()`, or `mcu/<node>` for an MCU (see [Forwarding CAN logs](#forwarding-can-logs-sc6)). |
| `processname` | string | no | The process that logged it, if there is one. |
| `threadname` | string | no | The thread that logged it, if there is one. |
| `submodule` | string | no | The part of the component the message is about, for example the submodule that stopped working. Error Handling asks firmware to name it. |
| `node` | integer | no | For MCU messages, the CAN address of the node that sent it. |
| `uptime_ms` | integer | no | For MCU messages, the node's uptime when it logged the message. Orders an MCU's messages, and shows resets. |

The field names are the ones the services already send. Consumers must ignore fields they do not
know, so fields can be added later.

**Open:** whether records should also carry an experiment ID. FL4 says logs are kept "for data
capture and retention during experiments", and TE3 exports an experiment with everything needed to
recreate it, which suggests every record logged during an experiment should say which one.

## Service logging (SL2)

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
- If the Log Collector cannot be reached, records are dropped, not retried.

Exceptions are logged rather than allowed to crash the service, as [Error Handling](./ErrorHandling.md)
requires: `exception()` logs at `ERROR`, with a stack trace if asked.

## Firmware logging over CAN

This section is a proposal: nothing implements it yet. It is what FL4's library would produce, and
what FW4's bootloader and [Error Handling](./ErrorHandling.md)'s
[CAN Bus Error Specification](./ErrorHandling.md#can-bus-error-specification) would use.

### Transport

A log message is one [PSACP](./CANProtocol.md#pubsub-artie-can-protocol-psacp) message:

- **Low priority** pub/sub (ID prefix `110`). CAN Protocol already puts logging in the low
  priority band so that it cannot get in the way of block writes such as firmware updates, and a
  log message longer than one frame has to be low priority anyway.
- **The log topic.** **Open:** which topic number. This document proposes `0x0B`, the first
  usable topic, reserved for logs by all nodes.
- **The user-assigned priority** follows the level, so that more serious messages win arbitration:

  | Level | `pp` |
  |---|---|
  | `CRITICAL`, `ERROR` | `00` (HIGH) |
  | `WARNING` | `01` (MED-HIGH) |
  | `INFO` | `10` (MED-LOW) |
  | `DEBUG` | `11` (LOW) |

- The sender address in the CAN ID identifies the node.

PSACP has no acknowledgement or retransmission. A log message that is damaged in transit is
dropped whole, never delivered in part.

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

There is no timestamp, because an MCU has no wall clock. The Data Collector stamps each message on
arrival. The uptime orders one node's messages, and an uptime that goes backwards shows a reset.

A binary header rather than MsgPack, because MCU logging must be possible from fault handlers and
the bootloader, without a heap or an encoder.

### Firmware rules

- Log through FL4's library, which implements the above. The `errors` firmware library's
  `log_debug()` to `log_error()` should become that library's interface.
- After a reset, read the reset cause, and if it was not a normal power-up, log it at `CRITICAL`
  once the CAN bus is up.
- Keep logging off the hot path. Compile out `DEBUG` in release builds, and rate-limit anything
  that could repeat quickly.

## Forwarding CAN logs (SC6)

The Data Collector subscribes to the log topic and turns each message into a
[log record](#the-log-record):

| Record field | From |
|---|---|
| `timestamp` | The time the Data Collector received the message |
| `level` | The level byte |
| `message` | The message text |
| `submodule` | The submodule name, if any |
| `node` | The sender address from the CAN ID |
| `uptime_ms` | The uptime field |
| `servicename` | `mcu/<node name>`, from the Artie's hardware configuration; `mcu/<address>` if the address is not in it |
| `artieid` | The Data Collector's own `ARTIE_ID` |

It sends the record to the Log Collector the same way a service does, so to everything downstream,
MCU logs and service logs look the same.

## Collection and storage (SC2)

The Log Collector is Fluent Bit, deployed by the `artie-base` chart as `log-collector-<artieId>`:

- It accepts JSON log records over TLS on TCP port 5170, tagged `artie_logs`.
- It writes them to files under `/data/logs`, **one record per line, as plain JSON** - which is
  what the API server reads.

**Open:** retention. SC2 requires that logs can be deleted from Workbench; nothing yet says how
long they are kept, or how files are rotated.

## Retrieval

The API server serves the stored logs to Workbench and other clients as documented in
[the logging API](../../services/artie-api-server/docs/services/api-logging.md), which, with
`artie-tooling`'s `LoggingClient`, is the contract:

- `GET /logs/recent` - the records from the last N seconds.
- `GET /logs/query` - records filtered by time range, level, contents, service, process and thread.
- `GET /logs/services` - the values of `servicename` that appear in the logs.

Filters:

- `level` returns records **at or above** that level.
- `service` matches the record's `servicename`.
- Times are ISO 8601, as in the records.

**Open:** live streaming. W10 wants logs live-streamed; the logging API's own TODO notes that
polling `/logs/recent` is not a good way to do that, and that a different egress is needed.

## Debug output (not covered)

Two kinds of debug output are not log records and are not collected:

- `artie-can`'s `ARTIE_CAN_LOG()`, compiled in only with `ARTIE_CAN_LOGGING_ENABLED`, which
  prints to stdout for debugging the library itself.
- printf output from firmware over UART or USB while developing it.

## Known deviations

Where the code does not yet do what this document says:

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

## Open questions

1. **Experiment ID.** Should every record logged during an experiment carry the experiment's ID?
2. **Log topic.** Is `0x0B` the right PSACP topic for logs, and should there be one topic for all
   nodes or one per node?
3. **Node names.** Where does the Data Collector get node names from: the hardware configuration
   (`artie00.yml`), or the HW config Artie Tool reads from the robot?
4. **Retention.** How long are logs kept, how are files rotated, and how does deletion from Workbench work?
5. **Live streaming.** How do logs reach Workbench live, if not through the REST API?
6. **Timestamps.** UTC everywhere, with Workbench converting to local time for display - or local time?
7. **TLS.** The Log Collector generates a self-signed certificate at start-up, and senders do not
   verify it. Is that acceptable inside the cluster?
