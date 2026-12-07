# CLI reference

The Rust SDK provides the command-line tool named `enody`.

```bash
cargo install enody
enody --help
```

This page reflects the public CLI exposed by the Rust SDK 0.3.0. The Python
package installs a separate `enody` command with fewer commands and different
options; this page documents the Rust CLI.

The CLI works with EP01 firmware 0.3.0 and newer. It names any device running
older firmware and asks you to update it over USB with `enody update`. See
[Update Firmware](../ep01/update.md).

Most commands find USB devices first, then devices reachable over WiFi with a
saved token, skipping hosts already found over USB. Set `ENODY_DISABLE_USB=1`
to skip USB.

## Device inspection

```bash
enody list
```

Lists Enody devices found over USB, and over WiFi with a saved token.

Example output:

```text
Device 00000000-0000-0000-0000-000000000000
    Version: 0.3.0
```

```bash
enody info
```

Displays USB and saved-token WiFi devices, including host identifier, firmware
version, fixtures, sources, and emitter counts.

```bash
enody state
```

Prints the current state of every source on the discovered devices as JSON.

```bash
enody monitor
```

Streams log output from attached USB runtimes. Device log lines pass through
`RUST_LOG`, which shows only errors by default; run
`RUST_LOG=info enody monitor` to see more.

```bash
enody hotplug
```

Prints devices as they arrive and leave, over USB and over WiFi with a saved
token, until you press `Ctrl+C`.

## Events

```bash
enody subscribe
```

Prints the events a device pushes for the given subject patterns until you
press `Ctrl+C`. With no pattern, it subscribes to fixture state,
`dev.enody.event.fixture.state`. Patterns follow NATS rules: `*` matches any
one token and a final `>` matches the rest. Quote patterns that use them.

Example output:

```text
00000000-0000-0000-0000-000000000000 subscribed dev.enody.event.fixture.state
dev.enody.event.fixture.state Fixture(State(FixtureState { configuration: Blackbody(2700.0), flux: Relative(0.5) }))
```

EP01 firmware 0.3.0 pushes fixture state, at once for each new state and
periodically while it changes, and touch gestures: `tap`, `hold`, and
`hold-end` under `dev.enody.event.runtime.gesture`. To follow both:

```bash
enody subscribe dev.enody.event.fixture.state 'dev.enody.event.runtime.gesture.>'
```

Options:

```bash
enody subscribe --host 00000000
enody subscribe --address 192.168.1.50:8788
```

`--host` picks one device by the start of its host identifier when several are
found. `--address` connects to that WiFi endpoint with a saved token instead of
discovering devices; add `--host` if you have saved tokens for several devices.

The command exits if the device pushes nothing matching a pattern or has no
room for another subscription. Over USB, subscriptions last until they are
removed or the device restarts, so the command clears the USB link's
subscriptions when it starts and when you press `Ctrl+C`.

## Light control

```bash
enody set-blackbody 2700 --flux 0.8
enody set-chromaticity 0.3127 0.3290 --flux 0.5
```

Sets every discovered fixture to a blackbody color temperature in kelvin, or to
a CIE 1931 xy chromaticity. `--flux` is a relative flux from 0.0 to 1.0 and
defaults to 0.5.

```bash
enody fade --from-cct 6500 --to-cct 2700 --duration 5
```

Shows the starting blackbody state on every fixture, then sends each fixture one
transition that the device runs on its own. `--from-cct` and `--to-cct` default
to 3200 K and 1000 K, `--from-flux` and `--to-flux` to 0.5, and `--duration` to
1 second.

```bash
enody scan
```

Lights each emitter in turn and prints its identifier. Each emitter is held at
relative flux 0.5 for 200 ms by default; set these with `--flux` and
`--duration` in milliseconds.

`set-blackbody`, `set-chromaticity`, and `fade` print nothing unless you add
`-v`.

## EP01 update

```bash
enody update
```

Discovers attached EP01 devices and updates the selected device to a firmware
version you pick from those offered for it. See
[Update Firmware](../ep01/update.md).

```bash
enody update -f firmware.bin
```

Flashes an explicitly provided local firmware image.

```bash
enody update --force
```

Skips the warning and confirmation prompt shown when a device is visible for
update but does not respond to host identification. Use only when you have
confirmed the intended device is attached.

## WiFi

```bash
enody wifi-setup
```

Scans networks through the first USB-attached device, joins WiFi, generates a
USB-authenticated token, and saves it.

```bash
enody wifi-generate-token
```

Discovers EP01 devices over mDNS, generates a WiFi token after physical
approval, verifies it, and saves it.

Useful option:

```bash
enody wifi-generate-token --timeout-ms 5000
```

Sets the mDNS discovery timeout in milliseconds. The default is 2000.

When the device already holds as many tokens as it can, both commands stop
with:

```text
This device's WiFi token slots are all taken; revoke some over USB.
```

See [Security and Tokens](../reference/security.md).

## Spectral data export

```bash
enody download-spectral-data -o spectral-data.json
```

Downloads host, fixture, source, emitter, and spectral sample data from the
first device found to JSON. The command refuses to overwrite an existing
output file.
