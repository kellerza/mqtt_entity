# CHANGELOG

## Unreleased

### What's changed

- Entity `send_state` (and tracker/light state helpers) default to **retained** publishes; pass `retain=False` to override.
- Optional `discovery_retain` on `MQTTClient` (default **false**): retain device discovery configs when set.
- Debounce `homeassistant/status` **online** by 3s before publishing discovery (fixes MQTT integration reload without a preceding **offline**; #48).
  Each **online** restarts the timer so subscribe races still publish once.
- Optional `mqtt_republish` / `MQTT_REPUBLISH`: seconds after that debounce for one
  follow-up discovery publish (default `0`, disabled).
- `mqtt-entity[options]` now depends on yamlrocks instead of PyYAML.
- Cache ``MQTTDevice.discovery_info`` as ``(topic, payload)``; ``flag_discovery()`` drops the memo immediately so the next rebuild sees updated number min/max (and similar discovery fields).
  The client discovery poll republishes only when the compact JSON payload changes.
  Cache clears on HA offline / MQTT disconnect so a real restart still rediscovers.
- After a ``homeassistant/status`` timeout (no online message), keep that discovery poll running so later
  ``flag_discovery()`` still publishes.
- Avoid double discovery publish from a subscribe race on `homeassistant/status`
  (`topic_subscribe` vs `_resubscribe_topics`).
- Keep `_ha_online` across CONNACK so retained status redelivery after resubscribe
  does not republish discovery; reset on disconnect / HA offline instead.

| Before | After |
| --- | --- |
| `connect_async` + `loop_start()` | `async_start()` + `async_connect()` |
| `loop_stop()` via `asyncio.to_thread` | `async_stop()` |
| `asyncio.to_thread(client.publish, …)` | `async_publish()` with broker ACK wait |
| sync `client.subscribe()` / `unsubscribe()` | `async_subscribe()` / `async_unsubscribe()` with broker ACK wait |
| paho callbacks on background thread | callbacks on the event loop |
| `call_soon_threadsafe(create_task(...))` for async handlers | direct `create_task()` |

- MQTT transport now runs on the asyncio event loop via `AClient` (Home Assistant-style
  async paho wrapper) instead of `connect_async` + `loop_start()` in a background thread.
- `MQTTAsyncClient` runs a Home Assistant-style reconnect loop after disconnect instead
  of relying on paho's `loop_misc` auto-reconnect.
- `publish`, `topic_subscribe`, and `topic_unsubscribe` wait for broker ACKs.
- Reconnect explicitly disconnects the previous session before opening a new connection.
- `monitor_homeassistant_status`, `topic_subscribe`, and `topic_unsubscribe` are now
  async; callers must `await` them.
- Per-device `MQTTDevice.availability_topics` / `availability_mode` for discovery;
- `MQTTDevice`: device registry fields `hw_version`, `model_id`, `serial_number`; `connections` typed as `list[tuple[str, str]]`; `qos` as `int | None`.
  Multi-topic discovery omits `avty_mode` by default (Home Assistant default `latest`); set `availability_mode` to `"all"` or `"any"` to emit `avty_mode`.

## v0.1.1 (2025-06-21)

### :dolphin

- :dolphin: build
  ([`fa0a3a2`](https://github.com/kellerza/mqtt_entity/commit/fa0a3a2b18b7b22125dd9afb65dd86089f22ab61))

- :dolphin: build
  ([`ee982eb`](https://github.com/kellerza/mqtt_entity/commit/ee982eb515ed29b2362d64eb44ff9e891ed92e5c))

## v0.1.0 (2025-06-20)

### :rocket

- :rocket: event
  ([`fc21103`](https://github.com/kellerza/mqtt_entity/commit/fc211037b50eef355956b145e6d1b8dcbb35c1f1))

- :rocket: Upgrade paho-mqtt
  ([`7617dde`](https://github.com/kellerza/mqtt_entity/commit/7617ddea5b07182482d46427f569a830826b8c8f))

### Other

- 0.2.0
  ([`cd8f817`](https://github.com/kellerza/mqtt_entity/commit/cd8f81762cbc731726252ad52985ef27705758c6))

- Ci
  ([`b08d9a0`](https://github.com/kellerza/mqtt_entity/commit/b08d9a0bdacd63765d5c7cbd95b050426a8cea0e))

- Ci
  ([`d82a699`](https://github.com/kellerza/mqtt_entity/commit/d82a69927408356fba23baa286989af4934c6708))

- Deps
  ([`e84a5da`](https://github.com/kellerza/mqtt_entity/commit/e84a5da02203ece367143f6285774121c31a5d5b))

- Event
  ([`40760ac`](https://github.com/kellerza/mqtt_entity/commit/40760ac6ece959540c92e4b2bcc094977eb09037))

- Options
  ([`1895027`](https://github.com/kellerza/mqtt_entity/commit/1895027ca73b0d2f18a8557c92734a54c39ef4e3))

- Ruff_uv
  ([`d80ad23`](https://github.com/kellerza/mqtt_entity/commit/d80ad239ccd5730426358337f908b129186bd705))

- Update main.yml
  ([`40c99c1`](https://github.com/kellerza/mqtt_entity/commit/40c99c1c77c91288e843c47fc9d9d605946d3d65))

## v0.0.4 (2023-08-07)

### Other

- 0.0.4
  ([`95df0ef`](https://github.com/kellerza/mqtt_entity/commit/95df0ef1e2d6facad0386f09edfa247846579cad))

## v0.0.3 (2023-05-19)

### Other

- Attributesv1
  ([`b884699`](https://github.com/kellerza/mqtt_entity/commit/b884699787ba2bb8e9618cfb44ddf41d4c33c1f9))

- Attrs
  ([`759753e`](https://github.com/kellerza/mqtt_entity/commit/759753ed2074da576e76547154c0140a3046b4c0))

- Https://github.com/kellerza/hassio-sma-em/issues/20
  ([`92066bc`](https://github.com/kellerza/mqtt_entity/commit/92066bc7f4eca92db15502915e2dcdd7fc5634f2))

- Precommit
  ([`8ae5b6d`](https://github.com/kellerza/mqtt_entity/commit/8ae5b6d20ac32267d9440614a773549c1834f61d))

- Tests
  ([`1172113`](https://github.com/kellerza/mqtt_entity/commit/1172113468ac7d1131df0f62364280851fbd868f))

- Tests
  ([`8c8ca1a`](https://github.com/kellerza/mqtt_entity/commit/8c8ca1aba4ee5255ccf94ef36e30d35d1fc25c5d))

- Tostr
  ([`906812f`](https://github.com/kellerza/mqtt_entity/commit/906812ff44f013215632b74c965a2a2edb4294dd))

- Union
  ([`65e4c3d`](https://github.com/kellerza/mqtt_entity/commit/65e4c3dbf2d468ce0e66ad10adbde96861759528))

## v0.0.2 (2023-04-17)

### Other

- 0.0.2
  ([`ee5b670`](https://github.com/kellerza/mqtt_entity/commit/ee5b670bf31727557099141d0125f1879a8ef61c))

- Ci
  ([`4836456`](https://github.com/kellerza/mqtt_entity/commit/4836456123d828ce49ce6b80110bcd65fb820b1d))

- Ci
  ([`d52bddf`](https://github.com/kellerza/mqtt_entity/commit/d52bddf26daa4096d9350bb9219d6c5da6e5bba1))

- V0.0.1
  ([`2c311f0`](https://github.com/kellerza/mqtt_entity/commit/2c311f0d4e04908f8e8d9ab96c138c96744d8e3b))
