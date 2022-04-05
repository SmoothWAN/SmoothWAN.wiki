## Reference Diagram
<img src="https://user-images.githubusercontent.com/96490382/159758215-0ab75c25-10ed-4628-b1fa-7341327f053f.png" height=400><br>
Note that Speedify pauses stats on no network activity to save data.
Display output is enabled after Speedify is running.
## Recommended hardware
![oled1](https://user-images.githubusercontent.com/96490382/159758422-d94381b5-4d25-40ea-a96c-b74e941d89db.PNG)<br>
Pluggable I2C 128x64 pixel OLED module<br>
![image](https://user-images.githubusercontent.com/96490382/159759242-21c7cd0a-b613-4b92-b494-14c02174ff82.png)<br>
Plug to the first left side of the pins as the picture above.<br>
![image](https://user-images.githubusercontent.com/96490382/159758512-f56e7bcc-47de-44a9-9e95-ad58ebd5887a.png)<br>
Transparent case<br>
## Notes
Stats are displayed only when Speedify is installed and running.<br>
Preview after installation and power up:<br>
<img src="https://user-images.githubusercontent.com/96490382/159760745-5ab94ec4-1ae8-4f66-bc5c-938e9d871dc6.gif" height=400><br>
## Advanced
You can customize the display and modify battery parameters at /etc/ssd/config.json<br>
Refer to https://github.com/talalmash/SSD1306_OLED_json/<br>
For PC/x86, and other boards, use the second I2C port and use wires (non-pluggable), you can change the i2c port and address in config.json if only one port is available.

