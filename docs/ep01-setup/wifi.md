# Connect To WiFi

WiFi pairing starts from the trusted USB connection.

1. Connect EP01 over USB in the configuration tool.
![Screenshot of the Enody configuration tool displaying an EP01 connection prompt](../assets/screenshots/configuration-tool_connect-ep01.png)
2. Navigate to the **Network Pairing** section of the tool.
![Screenshot of the Enody configuration tool displaying the network pairing section](../assets/screenshots/configuration-tool_network-pairing.png)
3. In the **Network Pairing** section, select **Scan Networks**.
![Screenshot of the Enody configuration tool displaying an in progress network scan](../assets/screenshots/configuration-tool_network-scanning.png)
4. Choose a network from the list. If your network is not listed, type the SSID manually in the feild below.
![Screenshot of the Enody configuration tool displaying network scan results](../assets/screenshots/configuration-tool_scan-results.png)
5. Enter the password if the network is secured.
6. Select **Join Network**.
![Screenshot of the Enody configuration tool displaying network SSID / password feilds](../assets/screenshots/configuration-tool_join-wifi.png)

After EP01 joins the network, it will become accesible to the Enody SDK. Future connections to EP01 over WiFi will require a physical interaction with the device to authenticate the connection.
