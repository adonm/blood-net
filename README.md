# blood-net

Pure-Blood networking and service protocol packages for the Blood language.

| Package | Path | Caps | Description |
|---|---|---|---|
| docker | pkg/docker | [.Net, .Clock] | Docker/Podman Engine HTTP/1.1 client over AF_UNIX and TCP: ping/detect, image pull/exists, container create/start/inspect/stop/restart/wait/logs/remove/exec, container listings, label reconciliation, host reachability helpers, and an injectable DockerEngine service/layer seam (Live + Fake) with verify property tests. |
| mdns | pkg/mdns | [] | RFC 6762 / RFC 6763 pure-Blood mDNS-SD multicast advertiser and responder built on `dns_wire`: LAN IPv4 selection (`pick_lan_ipv4`), PTR/SRV/TXT/A announce and TTL=0 goodbye packet encoding (`build_announce_packet`), DNS query matching (`is_matching_query`), and a cooperative multicast responder loop (`run_advertiser`) over caller-provided `std.sys.Net` and `std.tasks.Tasks`. |
| mqtt | pkg/mqtt | [] | MQTT 3.1.1 and 5.0 packet codec and topic filter matcher (CONNECT/CONNACK, PUBLISH/PUBACK, SUBSCRIBE/SUBACK, UNSUBSCRIBE/UNSUBACK, PING, DISCONNECT, retained/will fields, wildcard matching). |
| mqtt_broker | pkg/mqtt_broker | [] | Generic pure-Blood MQTT 3.1.1/5.0 broker state machine: retained messages, persistent sessions/offline QoS 1 queue, wills, generic event/snapshot hooks, and an optional TCP Server adapter needing caller-provided std.sys Net/Poll/Tasks. |
| open_meteo | pkg/open_meteo | [.Clock, .Fs, .Net, .Process, .Random, .Scheduler] | Keyless Open-Meteo geocoding and current weather client (`WeatherSnapshot`, WMO code summaries/emojis, display/spoken formatters, JSON parsers, and `fetch_current`/`geocode_location` over caller-provided `http.Client` such as `http.Client.Reactor` or `http.Client.Stub`). |

## Install

Add packages from Git with path `pkg/docker`, `pkg/mdns`, `pkg/mqtt`, `pkg/mqtt_broker`, or `pkg/open_meteo`.

## License

Apache-2.0.