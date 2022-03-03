## Setup after installing Speedify or setting up a WAN  
Navigate to Services->Pi-hole, set WebUI password, click Install then view log tab:  
    
<img src="https://user-images.githubusercontent.com/96490382/156563433-652a8511-90eb-4551-81c2-a258e7168d63.png" width="800"/>  
  
Installation takes approximatiely ~3 minutes, manually refresh the page to update log contents.  
Bottom of the log output after succesful installation should be similiar to:  
  
<img src="https://user-images.githubusercontent.com/96490382/156562378-88ac9b9b-afe0-4cc2-b1a2-549e8051f3d9.png" width="500"/>  

You can now visit Pi-hole admin page by the following address: http://192.168.3.3/admin  

***

### After installation  
* SmoothWAN DHCP settings are automatically configured after installation.  
* Reconnect every device on the network that is connected to SmoothWAN to update the DNS settings.  
* Updating Pi-hole is done by simply clicking "Trigger Install/Update", no further actions are needed.  
* Ad-blocking is automatically enabled, you can skip configuring Pi-hole.