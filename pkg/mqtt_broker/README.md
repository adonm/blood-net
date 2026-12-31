# mqtt_broker

Generic pure-Blood MQTT 3.1.1 / 5.0 broker state machine with an optional non-blocking TCP adapter. The package has no dependency on AWS IoT, floci, or any JSON persistence format; host services integrate through generic events and snapshots.

## Features

- MQTT 3.1.1 (level 4) and MQTT 5.0 (level 5): CONNECT/CONNACK, SUBSCRIBE/SUBACK, UNSUBSCRIBE/UNSUBACK, PUBLISH QoS 0/1, PUBACK, PINGREQ/PINGRESP, DISCONNECT.
- Topic wildcard matching (`+`, `#`) via the sibling `mqtt` codec/matcher package.
- Retained messages (including empty-payload clear and retained delivery on subscribe).
- Persistent sessions (`clean_session = false`), session-present reconnect, and offline QoS 1 queuing.
- Last Will & Testament on protocol errors and unexpected disconnects; clean DISCONNECT suppresses the will.
- Duplicate client-ID replacement, MQTT 5.0 property skipping, fragmented packet buffering.
- Generic `Event` stream for connected/disconnected presence, subscription sync, and published messages (with `PublishOrigin` Client/Will/External).
- Generic state snapshots (sessions + retained messages) for host-side WAL/checkpoint storage.
- Optional TCP `Server` adapter over `std.sys.Net`, `std.sys.Poll`, and `std.tasks`; no host effects in the broker core.

## Package capabilities

`package.blood` declares `caps: []`. Pure broker methods take and return plain values, so the core works in capability-free contexts and tests. The TCP adapter lives in `server.blood` and declares explicit `needs` (`std.sys.Net`, `std.sys.Poll`, `std.tasks.Tasks`); callers provide those layers only when they run the live server.

## API sketch

```blood
namespace mqtt_broker

let broker = Broker.new()
let conn = broker.attach()                 // logical connection / poll token
broker.feed(conn, connect_packet_bytes)    // decode + handle complete/partial frames
let tx = broker.take_outbound(conn)        // CONNACK, SUBACK, PUBLISH, etc.
let events = broker.drain_events()         // presence/subscription/publish hooks

broker.publish("devices/a/state", std.bytes.of_str("on"), 0u8, true)
let snapshot = broker.snapshot()           // sessions + retained
broker.restore(snapshot)
```

Core operations:

- Lifecycle: `Broker.new`, `attach`, `feed`, `detach`, `disconnect_client`, `publish`.
- Output: `outbound`, `consume_outbound`, `take_outbound`, `take_closed`.
- State: `connection_ids`, `connection_count`, `client_id`, `is_online`, `online_clients`, `sessions`, `session`, `subscriptions`, `client_subscriptions`, `retained`, `retained_message`, `snapshot`, `restore`, `drain_events`.

## TCP server

`Server.bind(host, port, broker_handle)` binds a listener (port `0` selects an ephemeral port exposed as `Server.port`), and `Server.run(move server, cancel)` runs the structured-task poll loop. The shared broker handle stays usable by host APIs for `publish` and `disconnect_client`; the loop slices poll waits at 100 ms to flush externally queued outbound bytes.

```blood
let broker = std.sync.Shared.new_mutex<Broker>(Broker.new())
let .Some(server) = Server.bind("127.0.0.1", 1883u16, broker) else { ... }
// Provide std.sys.Net.Live, std.sys.Poll.Live, and std.tasks.PoolTasks at the app/test boundary.
scope {
    let task = fork { server.run(cancel) }
    // ... clients connect, or host code calls
    // std.sync.Shared.with_mutex<Broker, ()>(broker, { mut b => b.publish(...) })
    cancel.cancel()
    task.join_ok()
}
```

Host integrations implement presence, shadow dispatch, or HTTP bridges by draining `Event` values (especially `Published` with `origin` and `client_id`) and calling `Broker.publish` for responses. Use `take_closed`/socket cleanup for actual resource closure in the adapter.

## Tests

```sh
PATH="$HOME/.blood/bin:$PATH" TMPDIR=/home/bazzite/tmp blood test --engine native pkg/mqtt_broker
```

The suite covers connect/subscribe/publish/QoS 1/retain/persistent session/offline queue/unsubscribe/will/events/snapshot/duplicate client-id/MQTT 5.0 plus a live loopback TCP round-trip.
