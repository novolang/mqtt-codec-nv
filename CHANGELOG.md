# Changelog

Every published version, newest first. This file is on the publish
allow-list, so it travels with the package: it is the only thing a
consumer deciding whether to upgrade can read.

## 0.1.3 — 2026-11-30

### Changed

- The reader of the packet body takes its two-byte and four-byte big-endian fields with `bytes.read_u16_be` and `bytes.read_u32_be` instead of two private helpers.  No signature and no answer changes.  The embedded probe image is 128 bytes smaller.

This release requires novo 0.26.7 or later: from that release on the readers of `std.bytes` over a `[u8]` link no more code than the helpers they replace.

## 0.1.2 — 2026-11-03

This release requires novo 0.23.0 or later.

## 0.1.1 — 2026-10-25

A call that passes a variable to a `var` parameter now writes the `var` marker, which the 0.21.1 compiler asks for (E2050).  The package needs Novo 0.21.1 or later.  A file that names a sibling module's type, function or constant now has the `use` line for that module (E2033, E2003).  No signature and no behaviour changed.

## 0.1.0 — 2026-09-27

First implementation of the interface published as 0.0.1.

- Every function has a body: the variable byte integer and MQTT's
  UTF-8 string, topic validation and the matching rule, every control
  packet of MQTT 3.1.1 and 5.0 read and written, the property and
  reason-code tables of MQTT 5.0, the reader and the constructors.
- Breaking: `drain` and `MqttDrained` move from `mqttread` to a new
  module, `mqttdrain`.  `drain` binds the standard library's `Read`
  trait, which a device build does not have, and the move lets every
  other module build for a device.  Write `mqttdrain.drain(r, src)`.
- Breaking: `MqttScan` gains `BadLength(at)`, for a remaining length
  with a fifth continuation byte.  A `match` over `MqttScan` needs the
  new arm.
- Breaking: `MqttDecodeError` gains `TooManyProperties(count, cap)`,
  for a property section past the reader's `max_properties`, and
  `SourceReadFailed(detail)`, for a source `drain` could not read.
  `MqttEncodeError` gains `DupOnQos0ToWrite`,
  `PropertyNotAllowedToWrite(id, kind)` and
  `DuplicatePropertyToWrite(id)`, so the encoder refuses what the
  reader refuses.  A `match` over either type needs the new arms.
- `mqttpkt` gains `REASON_MALFORMED_PACKET` (0x81),
  `PROP_WILL_DELAY_INTERVAL` (0x18) and `will_property_allowed`.
  `mqttwire` gains `str_bytes`, `text_of` and `utf8_fault`, and
  `mqtterr` gains `kind_name` and `fault_text`.
- `kind_of(15)` is AUTH rather than `None`, because type 15 is AUTH in
  MQTT 5.0; `scan` refuses only type 0.
- `disconnect_reason` answers `REASON_MALFORMED_PACKET` for a packet
  that could not be parsed and `REASON_SHARED_SUBSCRIPTIONS_NOT_SUPPORTED`
  for a shared subscription on 3.1.1.
- Every module but `mqttdrain` is `@tier(rt)` and builds for
  `--target=nrf52-qemu`; `tests/embedded_probe.nv` checks six answers
  on the device.
- Four new suites: every packet byte for byte, every refusal, the
  specification's tables, and properties over generated packets.
  `tests/coverage.sh` measures line coverage over `src/`.
- The toolchain floor is 0.13.0.

## 0.0.3 — 2026-09-15

README rewritten to the package README style guide (docs/writing-a-readme.md); no change to the interface.

## 0.0.2 — 2026-09-10

- **Toolchain floor is 0.8.9**: the bodies and signatures use what 0.8.9 added (`todo()`, a bound effect parameter, the four layers), and the manifest says so instead of letting an older toolchain fail on an undefined function.  No signature changed.

## 0.0.1 — 2026-09-09

The **interface**, before anyone implements it. Every signature, every
type and every effect row is published; every body is `todo()`, and the
release is stamped `NOT IMPLEMENTED — interface only`. Adding this
package works and calling it panics.

- Every MQTT control packet as a typed value, for **both** protocol
  versions at once. The README's table says which fields are 5.0's;
  the rule is that a 3.1.1 encode refuses a non-empty one rather than
  there being two of every struct.
- `MqttVersion` as an argument to every encode and a field on the
  reader, never a build flag — a broker answers 3.1.1 and 5.0 clients
  on the same port, so `protocol_level_of` reads the version out of a
  CONNECT and `with_version` moves a reader across without dropping
  what it has buffered.
- `mqtttopic.matches` — the wildcard rule as a pure, allocation-free
  function that depends on nothing else in the package, so a
  subscription index can call it without a codec attached. Its four
  corners are four assertions: `#` matches its own parent, `+` matches
  an empty level, neither reaches a `$`-topic at the first level, and a
  wildcard in a PUBLISH topic is a protocol error and not a broadcast.
- Every topic check in two forms: a `Bool` for a caller that branches,
  and a `?MqttTopicFault` with a byte offset for one that has to tell a
  person which character is wrong.
- `MqttVarInt` with three outcomes, not two: "the bytes have not all
  arrived" and "the peer sent a fifth continuation byte" are different
  things, and a reader that conflated them either waits forever on a
  malformed stream or refuses a legitimate partial one.
- One `MqttAck` for PUBACK, PUBREC, PUBREL and PUBCOMP, told apart by
  the `MqttPacket` variant — the four are identical on the wire, and
  four decoders would have been four chances to differ.
- `MqttReasonCode` as one number with `is_failure` and `reason_text`
  beside it rather than forty variants, because the question a caller
  asks is almost never which one.
- `MqttDecodeError` and `MqttEncodeError` as two types, with
  `disconnect_reason` choosing the MQTT 5.0 reason code an endpoint
  answers a protocol error with — once, here, rather than in every
  endpoint with the specification open beside it.
- `feed_byte` beside `feed`, for the interrupt handler that has a byte
  and not a slice; and `drain`, the one function with an effect row,
  which binds the standard library's `Read[e]`.

One toolchain defect travels with the release rather than being
designed around, and it costs this package more than the other two
codecs because its row on the grid names the embedded tier explicitly.
There is **no `tests/embedded_probe.nv`**: `Result<T, E>` cannot be
spelled at `@tier(embedded)` — the `Error` trait is not in the prelude
there [E2005], and without the impl `Result` itself is refused [E2018].
That is `result-is-unusable-at-tier-embedded-no-error-trait`, open
against the toolchain. The signatures keep their `Result`, and the
device claim is deferred rather than withdrawn.

`tests/mqtttopic_tests.nv` writes every `$` as `\$`, and says so at the
top of the file: MQTT's two reserved prefixes both begin with one, and
an undefined upper-case interpolation name reaches codegen and produces
invalid LLVM IR rather than an E2003
(`an-undefined-uppercase-interpolation-name-reaches-codegen-instead-of-e2003`,
filed from this lane).

### Design notes

The port starts from `mqttbytes`, the codec half of `rumqttc`, and
changes three of its shapes.  `mqttbytes` has two modules, `v4` and
`v5`, with a near-duplicate of every packet in each; here there is one
set of types with `MqttVersion` as an argument, because a broker
serving both versions on one port cannot use two parallel type sets.
Its four acknowledgement packets become one `MqttAck` told apart by the
`MqttPacket` variant, because the four are identical on the wire.  And
its forty-odd reason-code variants become one `MqttReasonCode` around an
`Int` with `is_failure` and `reason_text` beside it, because the
question a caller asks is almost never which code it is.
