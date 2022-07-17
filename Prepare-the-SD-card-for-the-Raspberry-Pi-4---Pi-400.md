### _**Linux-based distro (Advanced)**_
1. Download the file "SmoothWAN-_**{LatestVersion}**_-RaspberryPi4-SDcard.img.gz" from [Releases](https://github.com/TalalMash/SmoothWAN/releases). <br>
2. `lsblk` to identify the SD-card/reader **DISKNAME**
3. `gunzip -c SmoothWAN-_**{LatestVersion}**_-RaspberryPi4-SDcard.img.gz | dd iflag=fullblock bs=4M | sudo dd of=/dev/DISKNAME bs=4M status=progress iflag=fullblock oflag=direct conv=fsync` replace `DISKNAME` with the previous result root branch name e.g sda/mmcblk0 instead of sda1/mmcblk0p1.
4. `sync` then remove the card.
5. Continue the basic tutorial found in project's main page.
### **_Windows/MacOS/Linux_**
1. Download the file "SmoothWAN-_**{LatestVersion}**_-RaspberryPi4-SDcard.img.gz" from [Releases](https://github.com/TalalMash/SmoothWAN/releases). <br>
2. Download and install balenaEtcher from <a target="_blank" rel="noopener noreferrer" href="https://www.balena.io/etcher/">balena.io</a> <br>
3. Insert the microSD card using a reader to your computer. <br>
4. After installation, balenaEtcher will automatically open, click "Flash from file:" <br>
<img src="https://github.com/TalalMash/SmoothWAN-web/raw/main/Basic%20Setup%20Guide%20assets/1d.png" width="300"/> <br>
5. Select `SmoothWAN-_**{LatestVersion}**_-RaspberryPi4-SDcard.img.gz` <br>
<img src="https://github.com/TalalMash/SmoothWAN-web/raw/main/Basic%20Setup%20Guide%20assets/2d.png" width="300"/> <br>
6. Click Select Target: <br>
<img src="https://github.com/TalalMash/SmoothWAN-web/raw/main/Basic%20Setup%20Guide%20assets/3d.png" width="300"/> <br>
7. Check "SDHC" cards matching your SD size: <br>
<img src="https://github.com/TalalMash/SmoothWAN-web/raw/main/Basic%20Setup%20Guide%20assets/4d.png" width="300"/> <br>
8. Click Flash! <br>
<img src="https://github.com/TalalMash/SmoothWAN-web/raw/main/Basic%20Setup%20Guide%20assets/5d.png" width="300"/> <br>
9. After finish, remove the SD card from the reader and insert it to your Raspberry Pi. <br>
10. Continue the basic tutorial found in project's main page.


