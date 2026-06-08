# CLI reference

The Rust SDK provides the command-line tool named `enody`.

```bash
cargo install enody
enody --help
```

This page reflects the public CLI exposed by the Rust SDK 0.2.x line.

## Device inspection

```bash
enody list
```

Lists USB-attached Enody devices.

Example output:

```text
Device 00000000-0000-0000-0000-000000000000
    Version: 0.2.0
```

```bash
enody info
```

Displays USB and saved-token WiFi devices, including host identifier, firmware
version, fixtures, sources, and emitter counts.

Useful option:

```bash
enody info --wifi-timeout-ms 1200
```

```bash
enody monitor
```

Streams log output from attached USB runtimes.

## EP01 update

```bash
enody update
```

Discovers attached EP01 devices and updates the selected device to a selected
available public firmware version.

```bash
enody update -f firmware.bin
```

Flashes an explicitly provided local firmware image.

```bash
enody update --force
```

Allows update flow to continue when a device is visible for update but does not
respond to host identification. Use only when you have confirmed the intended
device is attached.

## WiFi

```bash
enody wifi-scan
```

Scans nearby WiFi networks through the first USB-attached device.

```bash
enody wifi-join "Studio WiFi"
```

Joins a WiFi network through the first USB-attached device.

Options:

```bash
enody wifi-join "Studio WiFi" --password "network password"
```

```bash
enody wifi-setup
```

Scans networks, joins WiFi, generates a USB-authenticated token, and saves it.

```bash
enody wifi-generate-token
```

Discovers EP01 devices over mDNS and generates a WiFi token after physical
approval.

```bash
enody wifi-generate-token --endpoint 192.168.1.50:8788 --no-save
```

Targets a known endpoint and verifies the generated token without saving it.

Useful options:

```bash
enody wifi-generate-token --timeout-ms 1200
enody wifi-generate-token --verify-attempts 10 --verify-retry-ms 750
enody wifi-generate-token --token-store ./tokens.json
```

## Spectral data export

```bash
enody download-spectral-data -o spectral-data.json
```

Downloads host, fixture, source, emitter, and spectral sample data to JSON.
The command refuses to overwrite an existing output file.
