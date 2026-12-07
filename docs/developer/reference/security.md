# Security and tokens

WiFi access is token-based. A token authorizes a host application to connect to
a specific Enody host over the local network.

## Pairing model

There are two common paths:

- USB-authenticated setup with `enody wifi-setup`.
- WiFi token generation with physical device approval using
  `enody wifi-generate-token` or the Rust `WifiConnection` pairing helpers.

The public SDK verifies generated tokens by reconnecting and checking that the
host identifier matches the token host.

## Store tokens carefully

The CLI writes saved tokens to the local Enody token store. Rust applications
load the same store through `TokenStore`:

```rust
let store = TokenStore::load()?;
let tokens = store.tokens();
```

The token store file still contains authorization data. Treat it as a local
credential. On macOS and Linux, the CLI creates it readable and writable only
by your user.

## Use one token per host

`TokenStore.upsert()` replaces an existing token for the same host identifier.
This keeps saved-token discovery unambiguous when a device is re-paired. The
replaced token stays valid on the device, and keeps its slot, until it is
revoked.

## Token slots and revocation

EP01 holds up to 16 WiFi tokens. When every slot is taken, generating another
fails with `Error::TokenLimit`; over WiFi the device refuses before it asks for
approval. The CLI reports:

```text
This device's WiFi token slots are all taken; revoke some over USB.
```

Revoking frees slots and needs a trusted connection such as USB. The 0.3.0 CLI
has no revoke command. A Rust application sends
`TokenCommand::Revoke(key_id)` to revoke one token, or
`TokenCommand::RevokeAll` to revoke every token, through a runtime from
`UsbEnvironment`:

```rust
use enody::message::{Command, CommandMessage, RuntimeCommand, TokenCommand};
use std::time::Duration;

let revoke_all = Command::Runtime(RuntimeCommand::Token(TokenCommand::RevokeAll));
runtime
    .execute_command_with_timeout(CommandMessage::root(revoke_all, None), Duration::from_secs(5))
    .await?;
```

A saved token's `key_id` is the value `TokenCommand::Revoke` takes. In the
JavaScript SDK, `runtime.revokeToken(keyId)` revokes one token over USB.
Revoking does not close a WiFi session the token already opened; that session
runs until it ends. After revoking every token, pair your own computers again.

## Public protocol details

Public SDK APIs expose the token and WiFi connection workflows needed by host
applications. Private firmware implementation details are intentionally outside
these docs.
