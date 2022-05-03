### 1. Reduce bufferbloat
Only have one "Primary" connection set, preferably for landline or lowest latency, others as "Secondary".    
Ping (ICMP) is not a good measure, in "Streaming mode" detected flows are optimized and use a different path (redundant - low buffer).  
### 2. Pi-hole local DNS name resolution
To use DNS names such as Laptop.lan on LAN network, go to Settings -> DNS -> Tick Use conditional forwarding:
![image](https://user-images.githubusercontent.com/96490382/165377711-97d13549-2cb5-4e9e-879a-54bd614f8ecd.png)
