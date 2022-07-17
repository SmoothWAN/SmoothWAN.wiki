### _**Linux-based Advanced**_
1. `lsblk` to identify the SD-card/reader **DISKNAME**
2. `gunzip SmoothWAN-_**{LatestVersion}**_-RaspberryPi4-SDcard.img.gz && dd if=smoothwan-*-bcm27xx-bcm2711-rpi-4-ext4-factory.img of=/dev/DISKNAME bs=1M` replace `DISKNAME` with the previous result.
3. `sync` then remove the card.
4. Continue the basic tutorial in project's main page.
### **_Windows/MacOS_**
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
10. Continue the basic tutorial in project's main page.

