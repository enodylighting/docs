# Python SDK

The Python package is named `enody`. It wraps the Rust core with native PyO3
bindings and adds Python-friendly helpers for discovery, WiFi pairing, token
storage, firmware updates, JSON data, plotting, and tinygrad optimization. For
new host applications and CLI workflows, start with the [Rust SDK](rust.md).

## Install

```bash
pip install enody
```

The base install has no Python dependencies. Spectral conversion, plotting, and
tinygrad optimization (`tensor()`, the `plot_*` helpers, and `enody.optimize`)
need the `science` extra:

```bash
pip install "enody[science]"
```

## Discover a USB device

```python
import enody

env = enody.UsbEnvironment()
runtimes = env.runtimes()

if not runtimes:
    raise SystemExit("No Enody devices found.")

runtime = runtimes[0]
host = runtime.host()

print(f"Host {host.identifier()} (v{host.version()})")
```

## Firmware versions

`enody` 0.3.0 speaks to EP01 firmware 0.3.0 and later. `runtime.host()` still
works with older firmware, so `host.version()` shows what a device runs, but every
other command to it raises a `RuntimeError` whose message starts with `Outdated`.
Update such a device over USB first; see [Update EP01](#update-ep01).

## Traverse fixtures, sources, and emitters

```python
for fixture in host.fixtures():
    print("fixture", fixture.identifier())
    for source in fixture.sources():
        print("  source", source.identifier())
        for emitter in source.emitters():
            data = emitter.spectral_data()
            print("    emitter", emitter.identifier(), data.sample_count())
```

## Display built-in modes

```python
from enody import Configuration, Flux

fixture = host.fixtures()[0]

fixture.display(Configuration.blackbody(4000), Flux.relative(0.8))
fixture.display(Configuration.chromatic(0.3127, 0.3290), Flux.relative(0.5))
```

## Timed transitions

```python
from enody import Configuration, Flux, Transition

configuration, flux = fixture.transition(
    Transition.linear(Configuration.blackbody(2700), Flux.relative(0.4), 2.0)
)
```

`Transition.linear()` takes its duration in seconds. `transition()` runs on
fixtures and sources, waits for the transition to end, and returns the
`(Configuration, Flux)` it ended in.

## Manual emitter control

```python
from enody import Configuration, Flux

source = fixture.sources()[0]

for emitter in source.emitters():
    emitter.set_flux(Flux.relative(0.25))

fixture.display(Configuration.manual(), Flux.relative(1.0))
```

## Subscribe to events

```python
runtime.unsubscribe_all()
runtime.subscribe("dev.enody.event.fixture.state")
runtime.subscribe("dev.enody.event.runtime.gesture.>")

event = runtime.next_event(timeout=30.0)
while event is not None:
    print(event.subject, event.state, event.tap_count)
    event = runtime.next_event(timeout=30.0)
```

Subscriptions take NATS-style subject patterns: `*` matches one token and a
final `>` the rest. `next_event()` returns `None` once `timeout` seconds pass
without an event. On a `dev.enody.event.fixture.state` event, `state` is the
fixture's `(Configuration, Flux)`. For touch gestures, `tap_count` is the number
of taps in a row on `...gesture.tap` and `...gesture.hold` events, the last one
held for a hold, and a `...gesture.hold-end` event ends the hold. Over USB a
subscription lasts until it is removed or the fixture restarts, so start with
`unsubscribe_all()`; over WiFi it ends with the connection.

## Work with sample data

```python
import enody.data

fixture = enody.data.sample_fixture()
source = enody.data.sample_source()
emitter = enody.data.sample_emitter()

print(fixture.identifier())
print(source.tensor().shape)
print(emitter.tensor().shape)
```

Sample data is device-shaped JSON loaded into the same `Fixture`, `Source`, and
`Emitter` classes used for connected devices. That makes offline experiments
look like hardware experiments.

## Plot spectral data

```python
import enody.data

source = enody.data.sample_source()
source.plot_emitter_spectral_distributions(output="emitters.png", display=False)
source.plot_emitter_chromaticity_diagram(output="chromaticity.png", display=False)
```

## WiFi discovery

```python
import enody

tokens = enody.TokenStore.load().tokens()
wifi = enody.WifiEnvironment(tokens)

for runtime in wifi.runtimes():
    host = runtime.host()
    print(host.identifier(), host.version())
```

## Set up WiFi over USB

```python
import enody

runtime = enody.UsbEnvironment().runtimes()[0]
host = runtime.host()

for network in host.wifi_scan():
    print(network.ssid(), network.rssi(), network.auth())

host.wifi_join("Studio WiFi", "network-password")
token = runtime.generate_token()
enody.TokenStore.save_token(token)
```

Omit the password for an open network.

## Generate a WiFi token

```python
import enody

token = enody.generate_wifi_token(
    on_approval=lambda instruction: print(instruction),
    save=True,
)
```

The helper discovers a token-generation candidate, requests device approval,
verifies the token by reconnecting, and optionally saves it.

This pairing flow is the current integration primitive for saved-token clients.
The exact Home Assistant integration surface is still TBD.

## Update EP01

```python
import enody

for target in enody.UpdateTarget.discover():
    print(target.identifier(), target.version())
```

```python
target = enody.UpdateTarget.discover()[0]
versions = target.available_firmware()
target.update_device(versions[0])
```

`available_firmware()` lists the versions `https://api.enody.lighting` offers the
host, and `update_available()` says whether one is newer than it runs.
`update_device(version)` downloads that version, checks each region's length and
SHA-256 against the offer, writes it over USB, and waits for the host to come
back running it. A host older than 0.3.0 asked for a later version is taken
through 0.3.0 first.

## Dependencies

The base package has no required Python dependencies. The `science` extra adds:

- `colour-science` for color science computations and plotting support.
- `matplotlib` for generated spectral plots.
- `tinygrad` for tensor operations and optimization workflows.
