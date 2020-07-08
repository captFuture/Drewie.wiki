## 2.) Add autostart to raspbian Buster

```posh
mkdir /home/pi/.config/lxsession
mkdir /home/pi/.config/lxsession/LXDE-pi
sudo cp /etc/xdg/lxsession/LXDE-pi/autostart /home/pi/.config/lxsession/LXDE-pi/
sudo nano /home/pi/.config/lxsession/LXDE-pi/autostart
```
and paste the following text:

```posh
@lxpanel --profile LXDE-pi
@pcmanfm --desktop --profile LXDE-pi
@xscreensaver -no-splash
@point-rpi
@lxterminal -e bash /home/pi/Drewie/start.sh

@chromium-browser --incognito --noerrdialogs --disable-infobars --kiosk http://localhost:3000
```

Clone repository on Drawbot Pi via vnc in a terminal

```posh
git clone https://github.com/captFuture/Drewie.git
```
Install Drewie and dependencies
```posh
cd Drewie
sudo chmod +x start.sh
npm install
sudo reboot
```
Drewie should now launch when the OS is started

## 3.) Use Manually (Execute this only via VNC connection otherwise the kiosk will not launch)
```posh
sudo npm run
```
Move the gondola to the zero position by touching the arrows on the display 
(zero position is ....)

## Configuration
* **Enter value for `D`:** measure distance between string starting points (in millimeters).
* **Enter value for `X`:** measure distance to the right from top of left string starting point to the middle of the pen (in millimeters).
* **Enter starting `Y` value:** measure distance from top of left string starting point to the middle of the pen.
* **Enter drawing scale `S` value:** 


* Note: Values will be stored in the `config.json` file.