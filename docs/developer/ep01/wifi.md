# WiFi setup and pairing

WiFi access uses token-based authorization. A token identifies a host and lets
the SDK establish an authenticated runtime connection to that host over the
local network.

## Network requirements

- EP01 and the host computer must be on the same local network.
- The network must allow mDNS / local discovery.
- Client isolation should be disabled for the devices that need to communicate.
- The host must be able to reach the endpoint advertised by the device.

## USB-authenticated setup

The simplest flow starts with EP01 attached over USB:

```bash
enody wifi-setup
```

The command scans networks, joins the selected SSID, generates a token through
the USB-authenticated runtime, and saves that token in the standard Enody token
store.

Example prompt shape:

```text
Scanning for WiFi networks...
WiFi networks:
 1. Studio WiFi                      rssi= -42 channel=6  auth=secured
Pick a network number (Enter to type SSID): 1
Password: [hidden]
Joining WiFi network "Studio WiFi"...
Joined WiFi network "Studio WiFi".
Generating authentication token...
Saved token to /home/user/.enody/tokens.json
```

To join a network the scan did not list, such as a hidden one, press Enter at
the network prompt and type its SSID. Leave the password empty for an open
network.

## WiFi token generation

For integrations that pair over WiFi, discover EP01 devices over mDNS and
generate a token after physical approval on the device:

```bash
enody wifi-generate-token
```

To wait longer for mDNS discovery (the default is 2000 ms):

```bash
enody wifi-generate-token --timeout-ms 5000
```

Example prompt shape:

```text
Searching for EP01s over mDNS...
Found EP01 00000000-0000-0000-0000-000000000000 at 192.168.1.50:8788.
Generating WiFi token from 192.168.1.50:8788.
When EP01 starts pulsing, approve or cancel the request on the device.
Approval required: Triple tap EP01 to approve, single tap to cancel
Token generated. Verifying authenticated WiFi connection...
Verified WiFi token for device 00000000-0000-0000-0000-000000000000.
Saved token to /home/user/.enody/tokens.json
```

When it finds several EP01s, the command lists each one's host identifier,
endpoint, and firmware version and asks you to pick one.

EP01 holds up to 16 WiFi tokens. When every slot is taken, token generation
fails, over WiFi before the device asks for approval, and both
`enody wifi-setup` and `enody wifi-generate-token` stop with:

```text
This device's WiFi token slots are all taken; revoke some over USB.
```

See [Rotation and removal](#rotation-and-removal).

## Rust pairing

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

Generation fails with `Error::TokenLimit` when every token slot on the device
is taken, and with `Error::Outdated` when the device advertises firmware older
than 0.3.0.

## Use saved tokens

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
        println!("{} {}", host.identifier(), host.version());
    }

    Ok(())
}
```

## Token storage

By default, the token store is saved in the Enody config directory:
`tokens.json` in the first of `$XDG_CONFIG_HOME/enody`, `$HOME/.enody`,
`%USERPROFILE%\.enody`, and `%APPDATA%\enody` whose variable is set.
`TokenStore::path()` returns the path in use.

Tokens are secrets. The token store file authorizes access to the paired device.
Treat it like other local credentials.

## Rotation and removal

To rotate a local token, generate a new token and save it. `TokenStore.upsert()`
replaces the saved token for the same host identifier. The old token stays
valid on the device, and keeps its slot, until it is revoked.

To remove local WiFi access from a computer, delete the saved token file or
remove the token entry from it. This does not revoke the token on the device.
Revoking needs a trusted connection such as USB; see
[Security and Tokens](../reference/security.md). If you believe a token has
been copied from a machine you do not control, revoke every token over USB and
pair your own computers again.
