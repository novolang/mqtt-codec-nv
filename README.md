# mqtt-codec-nv

MQTT is a client/server publish/subscribe messaging transport protocol.
It is lightweight, open, simple and designed to be easy to implement,
which is why it is the protocol a device with kilobytes of memory most
often speaks. The current standard is
[MQTT Version 5.0](https://docs.oasis-open.org/mqtt/mqtt/v5.0/mqtt-v5.0.html),
published by OASIS, and
[MQTT Version 3.1.1](https://docs.oasis-open.org/mqtt/mqtt/v3.1.1/os/mqtt-v3.1.1-os.html)
is the version every existing deployment still carries. This package
brings the packet layer of both to novo-lang, with no socket underneath.
[mqtt-nv](https://novo-lang.org/packages/mqtt-nv) is the client that runs
on it.

**Status: NOT IMPLEMENTED — interface only.** Every function is declared
with its full signature, but every body is a `todo()` that panics when
called. The package is published so its design can be reviewed and
depended on before it is implemented. Version 0.1.0 will be the first
working release.

## What MQTT is

MQTT carries application messages between clients through a server,
which the specification also calls a **broker**. A client with something
to say sends a PUBLISH naming a **topic name**, such as
`sensors/7/temperature`. A client that wants to hear sends a SUBSCRIBE
naming a **topic filter**, such as `sensors/+/temperature`. The broker
delivers each message to every subscription whose filter matches the
topic name. No client addresses another and no client knows who is
listening.

Everything on the wire is a **control packet**. A control packet is a
fixed header, then a variable header, then a payload. The fixed header
is one byte — four bits of packet type and four bits of flags — followed
by the **remaining length**, which counts every byte of the packet after
it. Section 2.1.2 lists the fifteen packet types and section 2.1.3 fixes
the flags.

The remaining length is a **variable byte integer**: one to four bytes
carrying seven bits of value each, with the top bit set on every byte
but the last (section 1.5.5). A two-byte packet really is two bytes on
the wire. A fifth continuation byte is not a larger number, it is a
malformed packet.

**Quality of service** (QoS) is how hard the protocol tries to deliver
one message. Section 4.3 gives the three levels and the exchange each
one is.

| QoS | Name | The exchange | Packet identifier |
| --- | --- | --- | --- |
| 0 | At most once | the PUBLISH, and nothing comes back | none |
| 1 | At least once | PUBLISH, then PUBACK | required |
| 2 | Exactly once | PUBLISH, PUBREC, PUBREL, PUBCOMP | required |

A QoS above 0 needs a **packet identifier**, a number from 1 to 65,535
that ties an acknowledgement to the packet it acknowledges
(section 2.2.1). The same identifier may be reused once its exchange has
finished, and the value 0 is never a packet identifier.

The **session** is the state a client and a broker keep about each other
between connections: the subscriptions, the publications that were sent
and not acknowledged, and the QoS 2 identifiers that arrived and were
not released (section 4.1). A session is what makes QoS 1 and QoS 2 mean
anything across a dropped connection. This package holds no session,
because a session outlives the bytes in front of it.

MQTT 5.0 adds a **property section** to nearly every packet: a length,
then a list of identifier-and-value pairs such as a session expiry, a
response topic or a user property (section 2.2.2). A 3.1.1 packet has
none. Everything else the two versions share, so this package has one
set of types and takes the version as an argument.

| Item | MQTT 3.1.1 | MQTT 5.0 |
| --- | --- | --- |
| Protocol level byte in CONNECT | 4 | 5 |
| Property sections | none | on nearly every packet |
| AUTH packet | absent | present |
| Reason codes | the CONNACK return codes 0 to 5 | one byte on nine packets, failures from 0x80 up |
| A reason on PUBACK, PUBREC, PUBREL, PUBCOMP and UNSUBACK | absent from the wire | present |
| Subscription options beyond QoS | none | No Local, Retain As Published, Retain Handling |
| Shared subscriptions | absent | `$share/<group>/<filter>` |
| A DISCONNECT sent by the broker | not allowed | allowed, with a reason |
| The bit that starts a fresh session | *Clean Session* | *Clean Start* |

The numbers and limits every packet is measured against are these.

| Quantity | Value | Reference |
| --- | --- | --- |
| Variable byte integer | 1 to 4 bytes, 0 to 268,435,455 | section 1.5.5 |
| UTF-8 string | at most 65,535 bytes, no U+0000, no surrogate | section 1.5.4 |
| Packet identifier | 1 to 65,535 | section 2.2.1 |
| QoS field | 0, 1 or 2, and 3 is reserved | section 3.3.1.2 |
| Failure reason code | 0x80 and above | section 2.4 |
| Topic name and topic filter | 1 to 65,535 bytes | section 4.7.3 |

This package performs no input or output. It opens no socket, keeps no
session, answers no PINGREQ and consults no clock. Every function is
arithmetic over bytes the caller already holds, so the same code runs in
a broker on a server, in a client on a laptop, and on a microcontroller
reading a serial link.

## Install

```
novo pkg add mqtt-codec-nv
```

## Example

```novo
use std.list
use mqttread
use mqttwrite
use mqttpkt

fn main() [io]
    // Two bytes as they came off a socket: a PINGREQ, which is packet
    // type 12 in the high nibble and a remaining length of zero.
    let buf: [u8] = [0xC0 as u8, 0x00 as u8]

    // Ask how many bytes at the front of the buffer are one packet.
    match mqttread.scan(buf)
        NeedMore        => println("the packet has not all arrived")
        BadFirstByte(b) => println("no such packet type: ${b}")
        Complete(n)     => println("${n} bytes are one packet")

    // Read those bytes as a packet, at the version this connection speaks.
    match mqttread.decode(buf, Mqtt50, mqttread.default_limits())
        Err(e) => println("the peer sent something wrong: ${e.message()}")
        Ok(p)  =>
            match p
                PingReqPacket =>
                    // Build the answer. Sending it is the caller's work.
                    match mqttwrite.encode(PingRespPacket, Mqtt50)
                        Ok(out) => println("${list.len(out)} bytes to send")
                        Err(e)  => println(e.message())
                _ => println("some other packet")
```

Build and test with `novo pkg build` and `novo test`. Today `novo test`
fails on purpose: every test reaches a
`not implemented: mqtt-codec-nv.<module>.<fn>` panic. The tests are the
specification the implementation will have to satisfy.

## What the package contains

| Module | Contents |
| --- | --- |
| `mqttwire` | The two protocol versions, the three qualities of service, the variable byte integer, and MQTT's UTF-8 string. |
| `mqtttopic` | Topic names, topic filters, the wildcard matching rule, and the shared-subscription prefix. |
| `mqttpkt` | Every control packet as a typed value, the reason codes, the MQTT 5.0 properties, and the rules that say which packet carries what. |
| `mqttread` | Reading: the framing arithmetic, a reader that takes bytes in any pieces and gives packets back, and a one-shot decode. |
| `mqttwrite` | Writing: a packet as bytes, the length without the bytes, and constructors for the packets a client sends most. |
| `mqtterr` | Why a packet would not decode, why one would not encode, and the MQTT 5.0 reason code an endpoint answers a protocol error with. |

## How to choose an entry point

There are three ways to read, and they differ in how much of the
buffering you do yourself.

**`mqttread.decode` reads one whole packet from one buffer.** Use it
when something upstream has already given you exactly one packet's
bytes, as a capture reader, a test harness and a fuzzer each have.

**`mqttread.scan` reads only the fixed header.** It answers how many
bytes at the front of the buffer are one packet, and it copies nothing.
Use it when you hold a receive buffer and slice packets out of it
yourself, or when you forward packets without inspecting them.

**`mqttread.reader` is the state machine.** Feed it whatever TCP gave
you with `feed`, then call `take` until it stops producing packets. Use
it in any program that owns a socket, because a socket delivers a packet
in two pieces as readily as in one. `feed_byte` is the same call for a
caller holding one byte rather than a slice, which is the shape an
interrupt handler has. `drain` reads from a source until it stops giving
and hands back every packet at once.

There are two ways to write. **`mqttwrite.encode` produces a whole
packet.** `encode_body` produces the packet without its fixed header,
and `fixed_header_bytes` produces the header over a body length the
caller supplies. Use the second pair when you are streaming a payload
larger than memory, or rewriting a packet you did not fully decode.

`mqttwrite.connect`, `.publish`, `.subscribe`, `.ack` and
`.disconnect_with` build the packet structs with the protocol's own
rules already applied. Fill `MqttConnect`, `MqttPublish` and the rest by
hand when you need a field those constructors do not take.

## The rules a user needs

1. **A packet that has not all arrived is not an error.** `scan` answers
   `NeedMore` for a prefix, and `feed` answers a step whose `packet` is
   `None`. Both mean the caller keeps its bytes and comes back. An
   `MqttDecodeError` means something arrived complete and was wrong.
   MQTT has no resynchronisation, because the stream carries no framing
   outside the packets themselves, so a caller that meets one closes the
   connection (section 4.13).
2. **`feed` drains one packet per call.** A single read from a socket
   can complete three packets. Call `take` in a loop until it answers
   `None`, or call `drain`, which is that loop written once.
3. **The QoS decides the shape of a PUBLISH.** QoS 0 carries no packet
   identifier and its DUP flag is always 0. QoS 1 and QoS 2 carry an
   identifier from 1 to 65,535 (sections 2.2.1 and 3.3.1.2). Both
   mistakes are refused rather than written, as `PacketIdForbidden` and
   `PacketIdRequired`.
4. **A topic filter is not a topic name.** A PUBLISH topic containing
   `+` or `#` is a protocol error and not a broadcast (section 4.7.3).
   That is why `is_valid_topic_name` and `is_valid_topic_filter` are two
   functions and `mqttwrite.publish` calls the first.
5. **The wildcard rules have four corners, and `mqtttopic.matches` is
   where they live** (section 4.7.1). `#` occupies a whole level and
   only the last one, and it matches its own parent, so `sport/#`
   matches `sport`. `+` occupies a whole level and matches an empty one,
   so `sport/+/x` matches `sport//x`. Neither wildcard matches a topic
   whose first level begins with `$` (section 4.7.2), which keeps a
   wildcard subscription off a broker's own statistics tree. An invalid
   filter matches nothing rather than raising.
6. **A shared subscription is matched on its second half.** MQTT 5.0
   spells one `$share/<group>/<filter>` (section 4.8.2). Pass
   `share_filter`'s answer to `matches` rather than the whole string.
   MQTT 3.1.1 has no shared subscriptions, and an endpoint speaking it
   refuses one with `SharedSubscriptionNotInVersion`.
7. **The version is an argument to every encode and a field on the
   reader.** A broker answers 3.1.1 and 5.0 clients on the same port and
   learns which each one is from its CONNECT (section 3.1.2.2). Read the
   protocol level with `protocol_level_of` before decoding anything
   else, then move the reader with `with_version`, which keeps whatever
   bytes are already buffered.
8. **A 5.0 field on a 3.1.1 packet is refused, not dropped.** The packet
   structs carry the 5.0 fields for both versions. An encode at
   `Mqtt311` that finds a non-empty property list, a reason code or a
   subscription option answers `FieldNotInVersion`, naming the field. A
   decode of a 3.1.1 acknowledgement fills its reason with
   `REASON_SUCCESS`, because that byte is not on the wire.
9. **An unknown property identifier is fatal.** MQTT 5.0 gives every
   identifier a wire shape (section 2.2.2), so a decoder that does not
   know the identifier cannot know how many bytes to step over.
   `UnknownProperty` refuses the packet. A property in a packet that may
   not carry it, and a repeat of one that may not repeat, are refused
   the same way.
10. **A reason code of 0x80 or above is a failure in MQTT 5.0**
    (section 2.4). In MQTT 3.1.1 the failures are the CONNACK return
    codes 1 to 5. `is_failure` takes the version for that reason, and
    reading the number against one rule is wrong on the other.
11. **The fixed header's low nibble is fixed.** It is 2 for PUBREL,
    SUBSCRIBE and UNSUBSCRIBE, 0 for most of the rest, and computed from
    DUP, QoS and RETAIN for PUBLISH (section 2.1.3). A receiver that
    meets any other value must close the connection, which is
    `BadFixedHeaderFlags`.
12. **Set the limits before the first read.** `MqttLimits` bounds the
    largest packet a reader will assemble and the most properties one
    packet may hold. `default_limits()` is 256 KiB and 256 properties.
    `embedded_limits()` is 1 KiB and 16 properties, which is also the
    number a device announces as its MQTT 5.0 Maximum Packet Size
    (section 3.1.2.11). Without a bound, one open socket is a denial of
    service.
13. **A decode refusal already names the answer.** `disconnect_reason`
    gives the MQTT 5.0 reason code to put in the DISCONNECT that closes
    the connection (section 4.13). `offset_of` gives the byte the
    refusal stopped at, or `-1` where the fault belongs to the whole
    packet rather than to a byte in it.
14. **`drain` costs whatever its source costs.** It is the only function
    in the package that declares an effect, and the effect is the one
    its argument brings. Reading a `TcpStream` costs `[io, net]`, and
    reading an in-memory buffer costs nothing.

## Running on a microcontroller

novo-lang lets a package state which of its modules can run on a device
with no heap allocator, and the compiler checks that claim on every
build. Here the claim covers the whole package. Every function is
integer arithmetic over bytes the caller supplies, and the reader's
state is a value the caller owns rather than a buffer this package
hides. No function allocates anything the caller did not ask for.

Two entry points exist for that path. `mqttread.embedded_limits()` is a
1 KiB packet and 16 properties, which is what a part with 64 KiB of RAM
can hold and what it should announce to the broker.
`mqttread.feed_byte` takes one byte rather than a slice, so an interrupt
handler on a serial link to a cellular module allocates nothing to hand
a byte over.

The claim is not yet checked by a build. This release ships no probe
program, and a device build does not succeed today: the compiler refuses
a `Result` in a build for a device, because the `Error` trait that a
`Result`'s error type must implement is not available there. Every
refusal in this package is a `Result`, and the signatures keep it. The
device build therefore waits on the toolchain rather than on this
package.

## What is not included

- **A session.** Retained messages, the in-flight state of a QoS 2
  exchange and subscription persistence are all storage, and storage
  outlives the bytes in front of a codec.
  [mqtt-nv](https://novo-lang.org/packages/mqtt-nv) keeps them.
- **A clock.** Keep-alive, message expiry, session expiry and the will
  delay arrive here as numbers and are never counted down. Nothing here
  times out and nothing here retransmits.
- **Topic alias resolution.** MQTT 5.0's alias table is per-connection
  state that outlives a packet (section 3.3.2.3.4), so
  `PROP_TOPIC_ALIAS` arrives as a property and the table lives in
  mqtt-nv.
- **MQTT 3.1.** Protocol level 3 has a different protocol name in its
  CONNECT and a shorter client identifier limit. A codec that half
  accepted it would accept packets it cannot answer, so that level is
  refused with `UnsupportedProtocolLevel`.
- **A broker.** A subscription index, retained message storage and a
  client table are not here. `mqtttopic.matches` is the predicate one
  would be built on, and it depends on nothing else in this package for
  that reason.

## Related packages

- [mqtt-nv](https://novo-lang.org/packages/mqtt-nv) is the other half of
  MQTT: the client that owns a socket, keeps the session, counts the
  keep-alive and retransmits what was not acknowledged. Take that
  package to talk to a broker. Take this one to read and write packets
  with no connection in the program, which is what a broker, a proxy, a
  capture tool and a device with its own socket each do.
- [websocket-codec-nv](https://novo-lang.org/packages/websocket-codec-nv)
  is the same shape for WebSocket frames, and is what MQTT over
  WebSocket needs underneath this package.
- [http-codec-nv](https://novo-lang.org/packages/http-codec-nv) is the
  same shape for HTTP/1.1, for a program that carries both protocols on
  one listener.
- `std.net` in the standard library is where the bytes come from and
  where they go. The standard library's `Read` trait is what `drain`
  binds, so any source it can read is a source this package can drain.

## Tests

```bash
novo test tests/mqttwire_tests.nv      # 10 tests: the versions, QoS, the varint
novo test tests/mqtttopic_tests.nv     # 14 tests: validation and the match rule
novo test tests/mqttpkt_tests.nv       # 12 tests: the packets and the version rules
novo test tests/mqttread_tests.nv      # 20 tests: framing, the reader, the writer
```

The vectors are the OASIS specifications' own. The variable byte integer
is asserted at the eight boundaries of section 1.5.5: 0, 127, 128,
16,383, 16,384, 2,097,151, 2,097,152 and 268,435,455. The matching cases
are section 4.7's own table, plus the four corners named above. The
packet bytes are read against `mqttbytes`, the codec half of the Rust
client `rumqttc`, which is this package's reference implementation. The
suite also checks that each refusal is raised by the input that should
raise it, and that `drain` over an in-memory buffer declares no effect,
which the compiler decides before the run starts.

The tests compile today and fail at run, each on the
`not implemented: mqtt-codec-nv.<module>.<fn>` panic that is its body.
That is the expected state of an interface release. They turn green one
at a time as bodies land.

## Implementation status

| Item | Implemented |
| --- | --- |
| `mqttwire.VARINT_MAX`, `.VARINT_MAX_BYTES`, `.PROTOCOL_NAME`, `.PROTOCOL_LEVEL_311`, `.PROTOCOL_LEVEL_50` | yes (they are constants) |
| `mqttpkt`'s `REASON_*` and `PROP_*` constants | yes (they are constants) |
| `mqttwire.version_level`, `.version_of`, `.qos_number`, `.qos_of` | no |
| `mqttwire.varint_len`, `.encode_varint`, `.decode_varint` | no |
| `mqttwire.encode_string`, `.decode_string`, `.is_valid_mqtt_string` | no |
| `mqtttopic.is_valid_topic_name`, `.is_valid_topic_filter`, `.topic_name_fault`, `.topic_filter_fault` | no |
| `mqtttopic.matches`, `.level_count`, `.is_dollar_topic` | no |
| `mqtttopic.is_shared_filter`, `.share_group`, `.share_filter` | no |
| `mqttpkt.kind_byte`, `.kind_of`, `.packet_kind`, `.kind_in_version` | no |
| `mqttpkt.needs_packet_id`, `.fixed_header_flags` | no |
| `mqttpkt.is_failure`, `.reason_text` | no |
| `mqttpkt.property_kind`, `.property_allowed_in`, `.property_repeatable`, `.find_property`, `.user_properties` | no |
| `mqttread.default_limits`, `.embedded_limits`, `.reader`, `.with_version`, `.version_of` | no |
| `mqttread.scan`, `.feed`, `.feed_byte`, `.take`, `.pending_len`, `.offset` | no |
| `mqttread.decode`, `.protocol_level_of`, `.drain` | no |
| `mqttwrite.encode`, `.encoded_len`, `.encode_body`, `.fixed_header_bytes` | no |
| `mqttwrite.connect`, `.publish`, `.subscribe`, `.ack`, `.disconnect_with`, `.encode_properties` | no |
| `mqtterr.offset_of`, `.disconnect_reason`, both `message` implementations | no |

## Licence

Apache-2.0. See `LICENSE`.

<!-- docs/writing-a-readme.md is the style guide for this page. -->
