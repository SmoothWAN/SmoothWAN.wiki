## Common issues
### 1. Speedify did not detect internet/WAN not visible
An interface name that starts with "br-" prefix is ignored.

### 2. Speedify bypass (domain based) not working with PPPoE interfaces
Speedify seems to use the gateway of each WAN as the DNS resolve for bypass, this issue is common with PPPoE and providers offering alternate DNS servers   
No workarounds yet.  
Use VPN Policy Based Routing in the meantime.

### 3. Speedify installer issues
Possible remedies:
- Wait around a minute on fresh start or after plugging in single WAN to synchronize date/time
- Use the best quality WAN during installation
- Reboot after first boot
- Submit an issue.

### 4. Raspberry Pi 4: Restarting on large downloads or livestream test
Indicates poor power supply, use the official RPi power supply or a 5.3V adapter and a USB-PD Type-C cable.*

### 5. Raspberry Pi 4: Red LED flashing erratically
Indicates poor power supply.*
* You can reduce power consumption as well as performance (80-100Mbit) by editing `config.txt` in SD and adding `arm_freq=1000` at the end of the file.

### 6. Raspberry Pi 4: Unable to connect to "SmoothWAN Setup" SSID
Setup in close proximity to the Pi, signal is not an indicator to use.  
Cause: RPi's internal Wi-Fi "ACK-drop" interval is very short and not adjustable.

### 7. Slate AX Wi-Fi scan results empty
Disable existing AP/configurations (click `Disable` buttons) before scanning.

### 8. Internet connectivity issue on PC/x86 build
Depending on the hardware and how interfaces are brought up, OpenWRT may create a default WAN interface on first boot as `WAN` and `WAN_6`.
Delete these interfaces in _Network -> Interfaces_ and restart. (Fixed in next release)

### 9. SQM QoS affecting performance
Unequal link bonding adds artificial latency and buffer, it's recommended to disable SQM or add 20% of total aggregated speed in shaper for QoS related functions only such as per-host distribution, diffserv, and etc.
