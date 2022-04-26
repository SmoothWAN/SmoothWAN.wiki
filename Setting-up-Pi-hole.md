## Setup after installing Speedify or setting up a WAN  
Navigate to Services->Pi-hole, set a WebUI password, click 'Trigger Install/Update' and then 'View log' tab:  
    
<img src="https://github.com/TalalMash/smoothwan-feeds/raw/main/luci-app-piholeconf/root/www/luci-static/resources/view/piholeconf/1.png" width="800"/>  
  
Installation takes approximately ~3-5 minutes, manually refresh the page to update log contents.  
Bottom of the log output after succesful installation should show installation status of the individual components:  
  
<img src="https://user-images.githubusercontent.com/96490382/156562378-88ac9b9b-afe0-4cc2-b1a2-549e8051f3d9.png" width="500"/>  

You can now visit Pi-hole admin page by the following address: http://172.17.17.3/admin  

***

### After installation  
* SmoothWAN DHCP settings are automatically configured after installation.  
* Reconnect every device on the network that is connected to SmoothWAN to update the DNS settings.  
* Updating Pi-hole is done by simply clicking "Trigger Install/Update", no further actions are needed.  
* Ad-blocking is automatically enabled, you can skip configuring Pi-hole or visitng the admin page.
* More [tips](https://github.com/TalalMash/SmoothWAN/wiki/Tips)