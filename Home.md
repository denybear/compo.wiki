Welcome to the compo wiki!

setup jack and qsynth as you wish   
Install:

`sudo apt install libncurses5-dev libncursesw5-dev`


Installer aussi cJSON library



https://forums.raspberrypi.com/viewtopic.php?t=294014

`sudo nano /etc/xdg/lxsession/LXDE-pi/autostart`   
should have :   
```
@lxpanel --profile LXDE-pi
@pcmanfm --desktop --profile LXDE-pi
@xscreensaver -no-splash
@bash /home/pi/compo.sh
```


