# mqtt-codec-nv

**Status: NOT IMPLEMENTED — interface only.**

Every public function below is published with its signature and its
effect row, and every body is `todo()`.  Installing this package works;
calling it panics with `not implemented`.

## What this is

MQTT 3.1.1 and MQTT 5.0 packets to and from bytes, with no socket under
them: every control packet as a typed value, the variable-length
integer everything is measured in, topic-name and topic-filter
validation with the wildcard-matching rule as a pure function, QoS as a
type, and a feed-and-drain reader.

It does not connect, does not keep a session, does not answer a
PINGREQ, does not track in-flight identifiers and does not consult a
clock.  Those are all things an MQTT endpoint must do, all of them need
a clock or a store, and all of them are mqtt-nv's above this.  This is
the half that runs on the device.

## Adding it, and checking it

```bash
novo pkg add mqtt-codec-nv    # into your novo.toml
novo pkg build                # type- and effect-check the package
novo test --isolate tests/mqtttopic_tests.nv
```

`novo test` is red today and that is the point of the release: every
assertion below the protocol constants fails with `not implemented:
mqtt-codec-nv.<module>.<fn>`.  They turn green one at a time as bodies
land.

## The one example that will work

```novo
use mqttread
use mqttpkt
use mqttwrite

// A socket handed us some bytes.  Feed them, take what came out.
fn on_bytes(r: MqttReader, chunk: [u8]) -> Result<MqttReader, MqttDecodeError>
    var step = mqttread.feed(r, chunk)!
    var go = true
    while go
        match step.packet
            None    => go = false
            Some(p) =>
                handle(p)
                step = mqttread.take(step.reader)!
    Ok(step.reader)

fn handle(p: MqttPacket)
    match p
        PublishPacket(m) => deliver(m.topic, m.payload)
        PingReqPacket    => send(mqttwrite.encode(PingRespPacket, Mqtt50)!)
        ConnAckPacket(_) => nothing()
        _                => nothing()
```

## The layer, and why

`core`.  MQTT's whole reason to exist is the constrained device, so this
half of it has to be the half that costs nothing: everything here is
arithmetic over bytes the caller already holds, and the reader's state
is a value the caller owns rather than a buffer the package hides.

**There is no `tests/embedded_probe.nv` in this release, and its
absence is a filed defect rather than a decision** — which matters more
here than for the other two codecs, because this package's row on the
grid names the embedded tier explicitly.  `Result<T, E>` cannot be
spelled at `@tier(embedded)`: with the package's own error type the
compiler refuses `impl Error for MqttDecodeError` because the `Error`
trait is not in the prelude at that tier [E2005], and without the impl
it refuses the `Result` itself [E2018].  Both were reproduced from this
lane against the probe that was written for it.  That is
`result-is-unusable-at-tier-embedded-no-error-trait`, open against the
toolchain; the signatures keep their `Result` rather than retreating to
`?T` to make a probe build, because a codec whose refusals say only
"no" is a codec nobody can debug a device against.  **The device claim
is deferred, not withdrawn**: it is the first thing to add when that
defect closes.

## The load-bearing interface

One function, and the fact that it depends on nothing else in the
package.

```novo
pub fn matches(filter: Str, name: Str) -> Bool
```

Everything a broker does is downstream of this one predicate, and every
broker that has ever been written has got some corner of it wrong.  It
is pure, allocation-free and independent of the codec, so it can be
tested against the specification's own table, fuzzed against a
reference implementation, and called from a subscription index without
dragging a packet parser in.

The four corners, each of which is an assertion in
`tests/mqtttopic_tests.nv`:

- `#` matches the parent level too — `sport/#` matches `sport`.
- `+` matches ONE level and matches an EMPTY one — `sport/+/x` matches
  `sport//x`.
- A topic beginning `$` is matched by neither wildcard at the first
  level.  `$SYS/#` matches `$SYS/a`; `#` does not.  That rule is what
  keeps a wildcard subscription from picking up a broker's own
  statistics by accident.
- A filter is a filter and a name is a name.  A PUBLISH topic with a
  wildcard in it is a protocol error, not a broadcast — which is why
  `is_valid_topic_name` and `is_valid_topic_filter` are two functions
  and `mqttwrite.publish` calls the first.

It returns `Bool` and not `Result` because a subscription index calls it
once per subscription per message and both arguments were validated
when they arrived.  Every validation comes in two forms for the same
reason: `is_valid_topic_name` for a caller that branches,
`topic_name_fault` for one that has to tell a person which byte is
wrong.

The second load-bearing decision is that **the version is a parameter,
never a build flag**:

```novo
pub fn encode(p: MqttPacket, v: MqttVersion) -> Result<[u8], MqttEncodeError>
pub fn with_version(r: MqttReader, version: MqttVersion) -> MqttReader
```

A real deployment has both protocols on the wire at once — a broker
answers 3.1.1 clients and 5.0 clients on the same port and learns which
each one is from that connection's CONNECT.  So the version travels
with the call and with the reader, `protocol_level_of` reads it out of
a CONNECT before anything else is decoded, and `with_version` moves a
reader across without dropping what it has buffered.  A codec that made
the version a compile-time choice would be a codec a broker cannot use.

## Which version owns what

Every type belongs to **both** versions unless the table says
otherwise.  What 5.0 adds is a property section on nearly every packet,
a reason code on the acknowledgements, and the AUTH packet; what it
takes away is nothing.  So the structs carry the 5.0 fields and a
3.1.1 encode refuses a non-empty one — `FieldNotInVersion` — rather
than there being two of every struct.

| item | 3.1.1 | 5.0 |
| --- | --- | --- |
| `MqttConnect`, `MqttConnAck`, `MqttPublish`, `MqttAck`, `MqttSubscribe`, `MqttSubAck`, `MqttUnsubscribe`, `MqttUnsubAck`, `MqttDisconnect`, `MqttWill` | yes | yes |
| `MqttQos`, `MqttVarInt`, `MqttPacketKind`, `MqttScan`, `MqttReader`, `MqttLimits` | yes | yes |
| `MqttPacket` — every variant except `AuthPacket` | yes | yes |
| `MqttAuth` and `MqttPacket.AuthPacket` | — | **5.0 only** |
| `MqttProperty`, `MqttPropertyValue`, `MqttPropertyKind`, every `PROP_*` | — | **5.0 only** |
| every `properties` field | always empty | the section |
| `MqttReasonCode` | the CONNACK return codes 0–5 | the full reason set |
| `MqttAck.reason`, `MqttUnsubAck.reasons`, `MqttDisconnect.reason` | absent on the wire; filled with success on decode | the wire value |
| `MqttSubscription.no_local`, `.retain_as_published`, `.retain_handling` | absent; false, false, 0 | the subscription options |
| `MqttConnect.clean_start` | the *Clean Session* bit | the *Clean Start* bit |
| shared subscriptions (`$share/`) | refused — `SharedSubscriptionNotInVersion` | yes |
| a `DISCONNECT` from the broker | not allowed | allowed, with a reason |

## What this does not do, on purpose

- **It does not keep a session.**  Retained messages, the QoS 2
  four-packet exchange's in-flight state, subscription persistence: all
  of that is a store, and a store is not `core`.
- **It does not consult a clock.**  Keep-alive, message expiry, session
  expiry and the will delay are all durations this package carries as
  numbers and never counts down.
- **It does not resolve topic aliases.**  MQTT 5.0's alias table is
  per-connection state that outlives a packet, so `PROP_TOPIC_ALIAS`
  arrives as a property and mqtt-nv keeps the table.
- **It does not speak MQTT 3.1.**  Protocol level 3 has a different
  protocol name in its CONNECT and a shorter client-identifier limit,
  and a codec that half-accepted it would be accepting packets it
  cannot answer.  `UnsupportedProtocolLevel` is what it gets.
- **It does not decode a property it does not know.**  An unassigned
  identifier has an unknown wire shape, so a decoder cannot know how
  many bytes to step over — `UnknownProperty` is fatal rather than
  skippable, which is what the specification requires.

## Taking a stream from the host

`drain` is the one function in the package with an effect row, and the
row is a parameter rather than an effect:

```novo
pub fn drain<S: Read[e]>(r: MqttReader, src: S) -> Result<MqttDrained, MqttDecodeError> [e]
```

It binds the standard library's `Read` effect parameter, so it costs
whatever the caller's source costs — `[io, net]` against a `TcpStream`,
nothing against an in-memory `Buffer` (SPEC § 5.6).
`tests/mqttread_tests.nv` asserts that over a `Buffer`, and the
assertion is made by the compiler before the run starts.

Beside it, `feed_byte` is the shape an interrupt handler wants — a
byte, not a slice, and nothing allocated to pass it.  hci-codec-nv
carries the same function for the same reason, and MQTT over a serial
link to a cellular module is the case that needs it here.

## The reference implementation

`mqttbytes`, the codec half of `rumqttc`.  Its packet-per-struct layout
and its `read`/`write` pair over a shared buffer are the two shapes
this package starts from, and the MQTT 3.1.1 and 5.0 OASIS
specifications are the source of the test vectors — § 4.7's topic
table in particular, which is where every `matches` assertion comes
from.

Three things change in the port.  `mqttbytes` has two modules, `v4` and
`v5`, with a near-duplicate of every packet in each; here there is one
set with `MqttVersion` as an argument, because a broker serving both on
one port cannot use two parallel type sets.  Its four acknowledgement
packets become one `MqttAck` told apart by the `MqttPacket` variant,
because the four are identical on the wire and four decoders would have
been four chances to differ.  And its forty-odd reason-code variants
become one `MqttReasonCode` around an `Int` with `is_failure` and
`reason_text` beside it: the useful question is almost never "which
one" but "is this a failure", and forty variant names is forty chances
to collide with another package's.

## Status

| item | implemented |
| --- | --- |
| `mqttwire` — `MqttVersion`, `MqttQos`, `MqttVarInt`, `MqttStringAt` | types only |
| `mqttwire.VARINT_MAX`, `.VARINT_MAX_BYTES`, `.PROTOCOL_NAME`, `.PROTOCOL_LEVEL_311`, `.PROTOCOL_LEVEL_50` | yes — they are constants |
| `mqttwire.version_level`, `.version_of`, `.qos_number`, `.qos_of` | no |
| `mqttwire.varint_len`, `.encode_varint`, `.decode_varint` | no |
| `mqttwire.encode_string`, `.decode_string`, `.is_valid_mqtt_string` | no |
| `mqtttopic` — `MqttTopicFault` | type only |
| `mqtttopic.is_valid_topic_name`, `.is_valid_topic_filter`, `.topic_name_fault`, `.topic_filter_fault` | no |
| `mqtttopic.matches`, `.level_count`, `.is_dollar_topic` | no |
| `mqtttopic.is_shared_filter`, `.share_group`, `.share_filter` | no |
| `mqttpkt` — the fifteen packet structs, `MqttPacket`, `MqttPacketKind`, `MqttReasonCode`, `MqttProperty` | types only |
| `mqttpkt` — every `REASON_*` and `PROP_*` | yes — they are constants |
| `mqttpkt.kind_byte`, `.kind_of`, `.packet_kind`, `.kind_in_version` | no |
| `mqttpkt.needs_packet_id`, `.fixed_header_flags` | no |
| `mqttpkt.is_failure`, `.reason_text` | no |
| `mqttpkt.property_kind`, `.property_allowed_in`, `.property_repeatable`, `.find_property`, `.user_properties` | no |
| `mqttread` — `MqttScan`, `MqttLimits`, `MqttStep`, `MqttReader`, `MqttDrained` | types only |
| `mqttread.default_limits`, `.embedded_limits`, `.reader`, `.with_version`, `.version_of` | no |
| `mqttread.scan`, `.feed`, `.feed_byte`, `.take`, `.pending_len`, `.offset` | no |
| `mqttread.decode`, `.protocol_level_of`, `.drain` | no |
| `mqttwrite.encode`, `.encoded_len`, `.encode_body`, `.fixed_header_bytes` | no |
| `mqttwrite.connect`, `.publish`, `.subscribe`, `.ack`, `.disconnect_with`, `.encode_properties` | no |
| `mqtterr` — `MqttDecodeError`, `MqttEncodeError`, `.offset_of`, `.disconnect_reason`, both `message` impls | types only |
