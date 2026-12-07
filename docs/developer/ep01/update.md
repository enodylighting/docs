# Update firmware

EP01 firmware updates run over USB through the Rust CLI, the
[configuration tool](https://config.enody.lighting/), and the `UpdateTarget`
type in the Rust, Python, and JavaScript SDKs. Each reads the firmware versions
`api.enody.lighting` offers the selected EP01.

## Updating to v0.3.0

Firmware `v0.3.0` changes the protocol EP01 speaks, so update your tools first.

- Install `enody` 0.3.0 or later; see [Install and Prerequisites](../install.md).
  Earlier versions of `enody update` list `0.3.0` but stop before writing
  anything:

    ```text
    STOP: firmware 0.3.0 and later need a newer enody CLI.
    ```

- Once EP01 runs `v0.3.0`, SDKs and CLIs older than 0.3.0 cannot control it.
  Update every application and integration that talks to it.
- The 0.3.x SDKs and CLI refuse firmware older than `v0.3.0` for everything
  except updating it. The CLI says:

    ```text
    This device's firmware 0.2.5 is older than 0.3.0, which this tool needs. Update it over USB with `enody update`.
    ```

## CLI update

Connect EP01 over USB:

```bash
enody update
```

The command:

1. Lists attached EP01 devices and asks which one to update.
2. Fetches the firmware versions offered for that device.
3. Lists them newest first. The newest version is marked recommended when it
   is newer than the version the device runs, which is marked current. Press
   Enter to take the recommended version.
4. Downloads the firmware and checks it against the offer before writing
   anything.
5. Writes the firmware and waits for the device to come back running it.

Example session, updating from `0.2.5`:

```text
Available devices:
  1. 00000000-0000-0000-0000-000000000000 (version 0.2.5)
Select device: 1
Updating host 00000000-0000-0000-0000-000000000000 (current version 0.2.5).
Fetching the firmware offered to 00000000-0000-0000-0000-000000000000...
Available firmware versions:
  1. 0.3.0 (recommended)
Select version [default: 1]:
Downloading firmware version 0.3.0...
...
Flash complete. Verifying 0.3.0...
Verified hostInfo for 00000000-0000-0000-0000-000000000000 (version 0.3.0).
Update verified.
```

The exact versions shown are device-specific. Use the versions listed by the
CLI for the selected EP01. When nothing newer is offered, the CLI says
`Nothing newer than 0.3.0 is offered.`, and pressing Enter writes nothing.

### Through v0.3.0

`v0.3.0` moves the settings earlier firmware stored into a new layout. A device
on firmware older than `v0.3.0` that you update to a later version takes
`v0.3.0` first, then the version you chose. The CLI downloads and checks both
before writing either, and says so:

```text
Firmware 0.2.5 goes through 0.3.0 first, which moves its settings.
```

## Offline image

If Enody support has given you a local firmware image:

```bash
enody update -f firmware.bin
```

Only use firmware images from Enody. The docs do not describe private firmware
image layout or flashing offsets; use the SDK entry point.

## Rust API

```rust
use enody::{message::Version, update::UpdateTarget};

#[tokio::main]
async fn main() -> Result<(), enody::Error> {
    let targets = UpdateTarget::attached().await;
    let target = targets.first().ok_or(enody::Error::InsufficientData)?;

    println!("{} {}", target.info().identifier, target.info().version);

    if target.update_available().await? {
        let versions = target.available_firmware().await?;
        let newest = versions
            .iter()
            .max_by_key(|offered| offered.version().parse::<Version>().ok())
            .ok_or(enody::Error::InsufficientData)?;
        target.update_device(newest.version()).await?;
    }

    Ok(())
}
```

`available_firmware()` returns the versions in the order the API offers them.
`update_device()` takes a device below `v0.3.0` through `v0.3.0` the same way
the CLI does.

Rust tools that need local image support should use the same update target
surface used by the CLI.

The Python and JavaScript SDKs offer the same flow through their own
`UpdateTarget`; see [Python](../sdk/python.md) and
[JavaScript](../sdk/javascript.md).

## Safety checklist

- Use a reliable USB cable.
- Keep EP01 powered during the update.
- Disconnect unrelated development boards if you are unsure which device is
  selected.
- When the CLI warns that a device did not respond to host identification,
  confirm that only the intended EP01 is attached before using `--force`.
- Do not unplug EP01 while the update command is writing or verifying.

## Recovery and rollback

There is no separate public rollback command. If the device appears in
`enody update`, select any available version listed for that device. If EP01 no
longer appears in `enody list`, `enody info`, or `enody update`, contact support.

## Troubleshooting

If no device is found, run:

```bash
enody list
enody info
```

If USB permissions fail on Linux, follow [USB Setup](usb.md).
