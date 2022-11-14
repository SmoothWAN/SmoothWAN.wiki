### 1. Fair and equal bandwidth distribution to connected clients
1. Visit _Network -> SQM QoS_
1. Set the `Download Speed` and `Upload Speed` to your expected total aggregation speed and **add 20%**
1. Choose `connectify0` in `Interface name` and toggle enable
1. Select `Queue Discipline` tab and set discipline/script to `cake/piece-of-cake`
1. Toggle the two `Show and Use Advanced Configuration.` to reveal `Advanced option string to pass to the ingress queueing` & `...egress queueing`
1. In ingress textbox add `diffserv4 nat dual-dsthost ingress` & in egress: `diffserv4 nat dual-srchost ack-filter`
1. _Save & Apply_, changes are effective immediately.

### 2. VLAN setup
Assuming ISP modem is plugged at trunk #1 on the managed switch:  
Network -> Interfaces -> Devices -> Add device configuration (change _Device Name_ for friendly name in Speedify UI) 
<img src="https://user-images.githubusercontent.com/96490382/166711545-70232fd3-dc40-4f06-9a05-4d6fb6697d89.png" width=500 />  
Network -> Interfaces -> Add new interface   
<img src="https://user-images.githubusercontent.com/96490382/166711876-88b897a8-4439-4c77-b3eb-0b333be3a869.png" width=500 />  
Set Firewall zone to RED, and gateway metric to 10 or more.
### 3. Reduce bufferbloat - Gaming (less bandwidth gain)
* Set one WAN as "Primary", preferably the landline or the lowest latency, others as "Secondary".    
* Set transport mode to UDP, and rate limit each to 70% of max speed.  
Ping (ICMP) is not a good measure, in "Streaming mode" detected flows are optimized and use a different path (redundant - low buffer).  
### 4. Hide interface from Speedify
Rename interface to start with "br-"
### 5. Check downloaded image integrity
You can use https://emn178.github.io/online-tools/sha256_checksum.html to check the file for errors, the calculated sum is in `sha256.*` file in the Releases section.  
### 6. Persistent statistics (graphs) on power cycles
Visit _Statistics->Setup_ and in _RRDtool output plugin_ set _Storage Directory_ to `/etc/rrd`  
High endurance or MLC SD card is recommended but not required
### 7. Wiregurad over Speedify
See discussion [#79](https://github.com/TalalMash/SmoothWAN/discussions/79#discussioncomment-4131043).