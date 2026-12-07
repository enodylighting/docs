# Rust SDK

The Rust crate is named `enody`. It provides the core message model, host-side
remote runtime implementation, and CLI used by Enody developer workflows.
Language bindings build around the same model for Python and JavaScript users.

## Install

```toml
[dependencies]
enody = "0.3"
tokio = { version = "1", features = ["full"] }
```

Default features include `remote` and `cli`. To use only message and trait
definitions in a `no_std` context:

```toml
[dependencies]
enody = { version = "0.3", default-features = false }
```

## Firmware versions

`enody` 0.3 talks to EP01 firmware 0.3.0 and later
(`enody::message::FIRMWARE_VERSION_MIN`). Older firmware numbers its commands
differently, so the SDK sends it only the host info request: `runtime.host()`
still returns a host whose `version()` you can read, and every other command
fails with `enody::Error::Outdated(version)`. WiFi token generation refuses a
discovered device that advertises older firmware the same way. Update such a
device over USB with `enody update`.

## Discover USB devices

```rust
use enody::environment::Environment;
use enody::usb::UsbEnvironment;

#[tokio::main]
async fn main() -> Result<(), enody::Error> {
    let env = UsbEnvironment::new();

    for runtime in env.runtimes() {
        let host = runtime.host().await?;
        println!("Host {} v{}", host.identifier(), host.version());
    }

    Ok(())
}
```

## Traverse resources

```rust
use enody::environment::Environment;
use enody::usb::UsbEnvironment;

#[tokio::main]
async fn main() -> Result<(), enody::Error> {
    let env = UsbEnvironment::new();

    for runtime in env.runtimes() {
        let host = runtime.host().await?;
        for fixture in host.fixtures().await? {
            for source in fixture.sources().await? {
                let emitters = source.emitters().await?;
                println!("source {} has {} emitters", source.identifier(), emitters.len());
            }
        }
    }

    Ok(())
}
```

## Display a blackbody target

```rust
use enody::environment::Environment;
use enody::message::{Configuration, Flux};
use enody::usb::UsbEnvironment;

#[tokio::main]
async fn main() -> Result<(), enody::Error> {
    let env = UsbEnvironment::new();
    let runtime = env.runtimes().into_iter().next().ok_or(enody::Error::InsufficientData)?;
    let host = runtime.host().await?;
    let fixture = host.fixtures().await?.into_iter().next().ok_or(enody::Error::InsufficientData)?;

    fixture
        .display(Configuration::Blackbody(4000.0), Flux::Relative(0.8))
        .await?;

    Ok(())
}
```

## Run a timed transition

A transition is a single command: the device samples the state it shows, then
interpolates to the target on its own. `transition` waits for the device to
report the end and returns the state the fixture or source ended in. That is
the target unless a newer transition to the same receiver interrupted it.

```rust
use enody::message::{
    Configuration, FixtureState, Flux, SourceState, Transition, TransitionMethod,
};
use std::time::Duration;

let fixture_state = fixture
    .transition(Transition {
        target: FixtureState::new(Configuration::Blackbody(2700.0), Flux::Relative(0.4)),
        method: TransitionMethod::Linear(Duration::from_secs(2)),
    })
    .await?;

let source_state = source
    .transition(Transition {
        target: SourceState::new(Configuration::Flux, Flux::Relative(0.0)),
        method: TransitionMethod::Linear(Duration::from_millis(750)),
    })
    .await?;
```

`Configuration::Flux` changes flux without a new color target. `state()` on a
fixture or source reads its current target state.

## Subscribe to events

EP01 pushes events to a connection that subscribes to them: the state each
fixture shows, and touch gestures. Every event has a dot-separated subject such
as `dev.enody.event.fixture.state`, and a subscription is a NATS-style pattern
in which `*` matches one token and a final `>` matches the rest. Pushed events
arrive through `next_message()`.

```rust
use enody::environment::Environment;
use enody::message::{Event, FixtureEvent, Message, RuntimeEvent};
use enody::subject::Filter;
use enody::usb::UsbEnvironment;

#[tokio::main]
async fn main() -> Result<(), enody::Error> {
    let env = UsbEnvironment::new();
    let runtime = env.runtimes().into_iter().next().ok_or(enody::Error::InsufficientData)?;

    runtime.unsubscribe_all().await?;
    for pattern in ["dev.enody.event.fixture.state", "dev.enody.event.runtime.gesture.>"] {
        let filter = pattern.try_into().map(Filter::Subject);
        runtime.subscribe(filter.map_err(|_| enody::Error::Argument)?).await?;
    }

    loop {
        if let Message::Event(message) = runtime.next_message().await? {
            match message.event {
                Event::Fixture(FixtureEvent::State(state)) => println!("state {state:?}"),
                Event::Runtime(RuntimeEvent::Gesture(gesture)) => println!("gesture {gesture:?}"),
                _ => {}
            }
        }
    }
}
```

The first filter to match fixture state brings the current state, then each new
state arrives at once and periodically while it changes. Gestures arrive as
`GestureEvent::Tap(n)` for `n` taps in a row, `Hold(n)` when the last of `n`
taps is held, and `HoldEnd` when the hold ends.

Over WiFi a subscription ends with the connection. Over USB it lasts until it
is removed or the fixture restarts, so a USB client starts with
`unsubscribe_all()`. `subscribe` fails with `enody::Error::Unsupported` for a
pattern that matches nothing the device pushes, and with `enody::Error::Busy`
when the connection has no room for another.

## WiFi helpers

The public Rust WiFi module exposes:

- `WifiEnvironment` for saved-token discovery.
- `WifiConnection` for endpoint and discovered-device runtime creation.
- `WifiDiscoveredDevice` metadata for mDNS-discovered EP01 devices.

For most applications, use the Rust CLI once to perform initial USB setup and
save a token, then load that token from your host application.

### Discover with saved tokens

```rust
use enody::environment::Environment;
use enody::token_store::TokenStore;
use enody::wifi::WifiEnvironment;

#[tokio::main]
async fn main() -> Result<(), enody::Error> {
    let store = TokenStore::load()?;
    let env = WifiEnvironment::new(store.tokens().iter().cloned()).await?;

    for runtime in env.runtimes() {
        let host = runtime.host().await?;
        println!("WiFi host {} v{}", host.identifier(), host.version());
    }

    Ok(())
}
```

### Generate and save a WiFi token

```rust
use enody::token_store::TokenStore;
use enody::wifi::WifiConnection;
use std::time::Duration;

#[tokio::main]
async fn main() -> Result<(), enody::Error> {
    let devices = WifiConnection::discover_token_generation_devices(
        Duration::from_millis(800),
    )
    .await?;

    let device = devices.first().ok_or(enody::Error::InsufficientData)?;
    let token = WifiConnection::generate_token_from_discovered_device_with_approval(
        device,
        |instruction| println!("Approval required: {instruction}"),
    )
    .await?;

    let path = TokenStore::save_token(&token)?;
    println!("saved token to {}", path.display());

    Ok(())
}
```

## Firmware updates

The public Rust update module exposes `UpdateTarget` for discovering attached
EP01 devices, checking available firmware, updating to a selected version, and
flashing a local image. Higher-level users should prefer the Rust CLI:

```bash
enody update
```

Rust applications that need update support can call the same public type
directly.

```rust
use enody::update::UpdateTarget;

#[tokio::main]
async fn main() -> Result<(), enody::Error> {
    let targets = UpdateTarget::attached().await;
    let target = targets.first().ok_or(enody::Error::InsufficientData)?;

    println!("{} {}", target.info().identifier, target.info().version);

    if target.update_available().await? {
        let versions = target.available_firmware().await?;
        let selected = versions.first().ok_or(enody::Error::InsufficientData)?;
        target.update_device(selected.version()).await?;
    }

    Ok(())
}
```

Asked for a version later than 0.3.0 for a device on older firmware,
`update_device` writes 0.3.0 first and waits for the device to come back
running it, then writes the version you asked for.

## Feature flags

| Feature | Purpose |
| --- | --- |
| `remote` | Host-side USB, WiFi, serial, update, and async runtime support. |
| `cli` | Command-line binary support and `TokenStore` token persistence. |
| `std` | Standard library support for host-side applications. |

With default features disabled, message types and core traits remain available
for embedded and firmware-facing use.
