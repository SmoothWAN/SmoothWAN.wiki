## Supported models
- AR9271
  - ALFA AWUS036NHA (beware of counterfeits)
  - All generics
  
Realtek, new Qualcomm Atheros (not to be confused with old Atheros), and Ralink are not reliable on Linux without custom drivers.  
Only Atheros `ath9k`,`ath9k_htc`,`ath10k` based AHB/PCI-e/USB are supported.  
Relevant details on this topic:
https://wireless.wiki.kernel.org/en/users/wi-fi-alliance-certification  
Wireless repeaters with ethernet sockets work in bridge mode (3-ADDR ARP spoofing), disable/hide repeater SSID and use as a client as a decent alternative for AC/AX requirments/speeds and better range.

## Setup
- Plug in the dongle to a USB port that will remian fixed, changing ports requires reconfiguration
- Restart/Reboot SmoothWAN
- Configure in Network -> Wireless 
- Hit `Scan` and follow through, tick `Replace existing configuration` and set firewall to RED zone
- Done!

_(Visual guide WIP)_