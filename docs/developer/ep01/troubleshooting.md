# Troubleshooting

## No USB devices found

Run:

```bash
enody list
```

If the device is attached but not listed:

- Try a known data-capable USB cable.
- Try another USB port.
- On Linux, install the udev rule in [USB Setup](usb.md).
- Close other tools that may have the serial or USB interface open.

## Permission errors on Linux

Verify the rule exists:

```bash
ls /etc/udev/rules.d/99-enody-esp32.rules
```

Then reload udev and reconnect EP01:

```bash
sudo udevadm control --reload-rules
sudo udevadm trigger
```

## WiFi setup fails

Start from USB:

```bash
enody wifi-setup
```

The command lists the networks the device can see before it asks which one to
join.

If network joining succeeds but WiFi discovery fails:

- Confirm the computer and EP01 are on the same local network.
- Confirm the network allows mDNS / local discovery.
- Re-run `enody wifi-generate-token` to refresh the saved token.

## Token verification fails

Generate a new token:

```bash
enody wifi-generate-token
```

If multiple EP01 devices are visible, select the intended device by endpoint and
host identifier.

## WiFi token slots are full

EP01 holds up to 16 WiFi tokens. When every slot is taken, `enody wifi-setup`
and `enody wifi-generate-token` stop with:

```text
This device's WiFi token slots are all taken; revoke some over USB.
```

Generating a new token for the same computer does not free the old one's slot.
Revoke tokens over USB as described in
[Security and Tokens](../reference/security.md), then generate a token again.

## Firmware older than 0.3.0

The 0.3.0 CLI and SDKs work with EP01 firmware 0.3.0 and newer. When the CLI
finds a device on older firmware, it prints:

```text
Device 00000000-0000-0000-0000-000000000000: firmware 0.2.2 is older than 0.3.0, which this tool needs. Update it over USB with `enody update`.
```

Commands such as `enody wifi-setup` stop with:

```text
This device's firmware 0.2.2 is older than 0.3.0, which this tool needs. Update it over USB with `enody update`.
```

Run `enody update` with EP01 attached over USB. See
[Update Firmware](update.md).

## Update target does not identify itself

The update command may warn when an attached device can be seen at the USB
update layer but does not respond to host identification. Before using
`enody update --force`, disconnect unrelated USB development boards and confirm
the only matching device attached is the EP01 you intend to update. Without an
identifier, no firmware can be fetched for the device, so it can only take a
local image given with `-f`. See [Update Firmware](update.md).

## More diagnostics

Use Rust log output through the CLI:

```bash
RUST_LOG=debug enody info
```
