# Troubleshooting

## Touch sensing

The [Enody configuration tool](https://config.enody.lighting) can be used to troubleshoot touch sensing. The **Touch Sensor
Data** section shows live readings from the EP01 touch sensor and can help
confirm whether the sensor is functioning as intended.

1. Open the [Enody configuration tool](https://config.enody.lighting) and connect your EP01 over via the USB-C port. The configuration tool must be opened in a WebSerial supporting browser, such as Mozilla Firefox or Google Chrome.
![Screenshot of the Enody configuration tool displaying an EP01 connection prompt](../assets/screenshots/configuration-tool_connect-ep01.png)
2. If the firmware on your EP01 is not the most recent version, a prompt will display allowing you to update to the most recent firmware. Your EP01 must be running firmware `v0.2.2` or newer to troubleshoot touch sensing.
![Screenshot of the Enody configuration tool displaying a firmware update prompt](../assets/screenshots/configuration-tool_firmware-update.png)
3. Scroll down to the **Touch Sensor Data** section of the configuration tool.
![Screenshot of the Enody configuration tool displaying the touch sensor data section](../assets/screenshots/configuration-tool_touch-sensor-data.png)
4. Select **Enable Stream**.
5. Watch the **Current** and **Max** readouts update as sensor data arrives.
6. Touch the sensor and confirm the value rises above `100`.
7. Release the sensor and confirm the value settles around `60` at steady state.
![Screenshot of the Enody configuration tool displaying the touch sensor data section with values](../assets/screenshots/configuration-tool_touch-sensor-data-values.png)
8. Select **Disable Stream** when finished.

If readings do not appear, confirm the firmware version shown in the system information section and try disconnecting and reconnecting EP01.