**Access to devices connected to your home network remotely (e.g old security system, automation, NAS)**
## Setup after installing Speedify or setting up a WAN
<img src="https://user-images.githubusercontent.com/96490382/156564496-6b859d94-f0df-4bdc-82cf-d71b7c460720.png"/>  

Log result should be similiar to:  
<img src="https://user-images.githubusercontent.com/96490382/156564555-812292a4-2932-47f4-b2bb-10f652cd2e01.png"/>  
Visit: http://192.168.3.1:8088/ to login/signup to Tailscale.  
  
After a succesful login, visit: https://login.tailscale.com/admin/machines and toggle settings as the following:
<img src="https://user-images.githubusercontent.com/96490382/156564574-da7ff869-f86c-4500-9e8e-38507b396a56.png" width="600"/>  
<img src="https://user-images.githubusercontent.com/96490382/156564650-4879409e-7f1f-426f-9ca7-1ef51451f0b1.png"/>  
<img src="https://user-images.githubusercontent.com/96490382/156564665-81ce79c3-16ef-450c-b10b-c711905d71e9.png" width="600"/>  

***

### After installation
* You will be able to access your local (LAN) devices from range 192.168.3.0 to 192.168.3.255 remotely on any device that has Tailscale running and connected to the same account.