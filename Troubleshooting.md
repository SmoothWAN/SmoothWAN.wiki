## Common issues
### 1. Speedify did not detect internet/WAN not visible
An interface name that starts with "br-" prefix is ignored.

### 2. Speedify bypass (domain based) not working with PPPoE interfaces
Speedify seems to use the gateway of each WAN as the DNS resolve for bypass, this issue is common with PPPoE and providers offering alternate DNS servers   
No workarounds yet.

### 3. Speedify installer issues
- Wait around a minute on fresh start or after plugging in single WAN to synchronize date/time
- Use the best quality WAN during installation
- Reboot after first boot

### 4. Malfunctioning Speedify Web UI after upgrade.
Clear browser cache after upgrading Speedify. **No longer required in version 0.99.6 and higher**.  
Also needed if you are running an always-on display/tablet with Speedify UI.  
Not clearing/refreshing may disrupt Speedify operation whenever the Web UI is running.  

### 5. Raspberry Pi 4: Restarting on large downloads or livestream test
Indicates poor power supply, use the official RPi power supply or a 5.3V adapter and a USB-PD Type-C cable.

### 6. Raspberry Pi 4: Red LED flashing erratically
Indicates poor power supply.

### 7. Raspberry Pi 4: Unable to connect to "SmoothWAN Setup" SSID
Setup in close proximity to the Pi, signal is not an indicator to use.  
Cause: RPi's internal Wi-Fi "ACK-drop" rate is aggressive and not adjustable.

### 8. Slate AX Wi-Fi scan results empty
Disable existing AP/configurations before scanning.
