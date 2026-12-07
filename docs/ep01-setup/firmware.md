# Update Firmware

The configuration tool checks which firmware is offered for EP01 when it connects. If a newer version is offered, the tool asks you to update before you can configure EP01: select **Update Now**, or **Disconnect** to leave EP01 as it is. The configuration tool works with firmware `v0.3.0` and later.

![Screenshot of the Enody configuration tool displaying a firmware update prompt](../assets/screenshots/configuration-tool_firmware-update.png)
/// caption
Firmware Update Dialog
///

1. Leave EP01 plugged in.
2. Select **Update Now**.
3. Wait while the tool downloads, writes, and verifies the firmware. Do not unplug EP01, leave the page, or refresh your web browser.
![Screenshot of the Enody configuration tool displaying a firmware update progress bar](../assets/screenshots/configuration-tool_firmware-update-progress.png)
4. If the tool asks you to reconnect the lamp, unplug and reconnect EP01, then
   choose the same **USB/JTAG serial debug unit** again.

## If the update does not finish

- **Firmware Update Interrupted**: reconnect EP01, then select **Retry Update**.
- **Firmware Update Failed**: select **Retry Update** to try again. **Email
  Support** opens an email to Enody support with the report the tool prepared,
  and **Copy Report** copies it.
- If EP01 no longer identifies itself after an interrupted update, connect it
  again from the same browser. The tool offers **Resume Firmware Update**.
- If the tool says no update is offered for your EP01, contact Enody support.

## After updating to v0.3.0

Firmware `v0.3.0` changes how EP01 talks to software. Scripts and integrations
that control EP01 need the 0.3.0 Enody SDKs or later; see
[Firmware Versions](../developer/ep01/firmware.md).
