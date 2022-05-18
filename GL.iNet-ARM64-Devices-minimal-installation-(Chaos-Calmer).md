### Notes
* Existing installation setup is preferred over flashing official OpenWRT due to the better performing proprietary Wi-Fi drivers in Gi.Net firmware.
* Install LuCI from administration page before proceeding.
### Tested devices
* Beryl-W (in-progress)
* Flint (in-progress)
### Brief instructions:
1. Plug a USB flash drive with at least 1GB capacity.
2. SSH to device, run `wget https://github.com/TalalMash/SmoothWAN/releases/download/script/extroot.sh` and `sh extroot.sh`
3. Follow instructions, device will reboot on finish.
4. SSH to device, run `wget https://github.com/TalalMash/SmoothWAN/releases/download/script/swarm-chaos.sh` and `sh swarm-chaos.sh`
5. Follow instructions, device will reboot on finish.
6. Set Speedify to RED zone:  
![image](https://user-images.githubusercontent.com/96490382/169047367-db9005fa-686e-4715-89c7-c283cddbba39.png)
7. Install Speedify by issuing: `sh /usr/lib/speedifyconf/run.sh update`
8. Ignore "not found" errors and run `reboot`
9. Add more WANs: use Network->Switch, and set different tags per each port for each WAN.
10. "Add new interface" in Network->Interfaces, and choose the new tagged interfaces.
11. Done.
