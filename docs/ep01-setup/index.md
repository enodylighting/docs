# Device Configuration

Use these guides to set up and adjust an EP01 with the browser-based
[EP01 configuration tool](https://config.enody.lighting/). This path is for
normal device setup: connecting over USB, updating firmware, saving appearance
presets, joining WiFi, and troubleshooting touch sensing without writing code.

Start here before the developer documentation. Once the device works in the
configuration tool, use the [Quickstart](../developer/quickstart.md),
[Install and Prerequisites](../developer/install.md), or SDK docs for command line access,
scripting, and application integration.

## Configuration flow

1. [Check what you need](requirements.md).
2. [Connect EP01 over USB](connect.md).
3. [Update firmware](firmware.md), if the tool prompts you to update.
4. [Select color presets](presets.md).
5. [Connect EP01 to WiFi](wifi.md).
6. [Troubleshoot touch sensing](troubleshooting.md), if needed.

The configuration tool is available at
[config.enody.lighting](https://config.enody.lighting/).

## Developer follow-up

For automation and integration after device setup:

- [Quickstart](../developer/quickstart.md) covers the Rust CLI and first SDK control
  command.
- [JavaScript SDK](../developer/sdk/javascript.md) covers WebSerial browser applications.
- [Rust SDK](../developer/sdk/rust.md) covers core local tools and host integrations.
- [Python SDK](../developer/sdk/python.md) covers Python bindings, plotting, and
  optimization helpers.
