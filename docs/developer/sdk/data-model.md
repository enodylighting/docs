# Data model

The Enody SDKs use the same device hierarchy across Rust, Python, and
JavaScript. Rust is the core SDK and the reference model for host-side
applications:

```text
Environment -> Runtime -> Host -> Fixture -> Source -> Emitter
```

## Environment

An environment is a discovery surface.

- `UsbEnvironment` discovers USB-attached devices.
- `WifiEnvironment` discovers saved-token WiFi devices.

Discovery environments can also emit arrival and departure events through
`start_discovery()`, `stop_discovery()`, and `next_runtime_event()`. Rust and
JavaScript device-backed methods are asynchronous because they may issue serial
or network commands.

## Runtime

A runtime is the message-passing entry point for a connected device. In host
applications, runtimes are remote handles that carry a shared connection. A
runtime exposes exactly one host.

Common methods:

- `host()`
- `connect()`
- `disconnect()`
- `is_connected()`
- `enable_logging()`
- `generate_token()`
- `subscribe(filter)`
- `unsubscribe(filter)`
- `unsubscribe_all()`
- `subscriptions()`

## Host

A host is a physical Enody device. EP01 is represented as a host.

Common methods:

- `identifier()`
- `version()`
- `fixtures()`
- `wifi_scan()`
- `wifi_join(ssid, password)`

`version()` is the firmware version the host reports. The 0.3.0 SDKs talk to
firmware 0.3.0 and later. Against older firmware, `host()` still answers so you
can read `version()`, and every other command fails as outdated.

## Fixture

A fixture is an addressable light output unit.

Common methods:

- `identifier()`
- `sources()`
- `display(configuration, flux)`
- `state()` in Rust and JavaScript
- `transition(transition)`

## Source

A source is an independently controllable region within a fixture.

Common methods:

- `identifier()`
- `emitters()`
- `display(configuration, flux)`
- `state()` in Rust and JavaScript
- `transition(transition)`
- `tensor()` in Python
- `tensor()` in JavaScript
- `plot_emitter_spectral_distributions()` in Python
- `plot_emitter_chromaticity_diagram()` in Python

## Emitter

An emitter is a single LED channel with measured spectral data.

Common methods:

- `identifier()`
- `spectral_data()`
- `spectralData()` in JavaScript
- `set_flux(flux)`
- `setFlux(flux)` in JavaScript
- `tensor()` in Python
- `tensor()` in JavaScript

## Configuration and flux

Display commands pair a configuration with a flux target.

```rust
use enody::message::{Configuration, Flux};

let configuration = Configuration::Blackbody(2700.0);
let flux = Flux::Relative(0.8);
```

A transition pairs a target state (a configuration and a flux) with an
interpolation method. The device runs it on its own from a single command.
Linear is the only method:

```rust
use enody::message::{Configuration, FixtureState, Flux, Transition, TransitionMethod};
use std::time::Duration;

let transition = Transition {
    target: FixtureState::new(Configuration::Blackbody(2700.0), Flux::Relative(0.4)),
    method: TransitionMethod::Linear(Duration::from_secs(2)),
};
```

## Events and subjects

Every event has a dot-separated subject under `dev.enody.event`. A runtime
subscribes with NATS-style patterns, in which `*` matches one token and a final
`>` matches the rest. EP01 pushes the state each fixture shows
(`dev.enody.event.fixture.state`) and touch gestures
(`dev.enody.event.runtime.gesture.tap`, `.hold` and `.hold-end`) to a connection
that subscribes to them; tap and hold events carry the number of taps. Pushed
events arrive through `next_message()` in Rust, `next_event()` in Python, and
`onEvent()` in JavaScript.
