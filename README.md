# blood-net

Pure-Blood networking and service protocol packages for the Blood language.

| Package | Path | Caps | Description |
|---|---|---|---|
| docker | pkg/docker | [.Net, .Clock] | Docker/Podman Engine HTTP/1.1 client over AF_UNIX and TCP: ping/detect, image pull/exists, container create/start/inspect/stop/restart/wait/logs/remove/exec, container listings, label reconciliation, host reachability helpers, and an injectable DockerEngine service/layer seam (Live + Fake) with verify property tests. |
| mqtt | pkg/mqtt | [] | MQTT 3.1.1 and 5.0 packet codec and topic filter matcher (CONNECT/CONNACK, PUBLISH/PUBACK, SUBSCRIBE/SUBACK, UNSUBSCRIBE/UNSUBACK, PING, DISCONNECT, retained/will fields, wildcard matching). |

## Install

Add packages from Git with path pkg/docker or pkg/mqtt.

## License

Apache-2.0.
