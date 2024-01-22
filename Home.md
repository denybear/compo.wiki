Welcome to the compo wiki!

setup jack and qsynth as you wish   
Install:

`sudo apt install libncurses5-dev libncursesw5-dev`


Also install cJSON library:   

`sudo apt install libcjson1 libcjson-dev`




https://forums.raspberrypi.com/viewtopic.php?t=294014

`sudo nano /etc/xdg/lxsession/LXDE-pi/autostart`   
should have :   
```
@lxpanel --profile LXDE-pi
@pcmanfm --desktop --profile LXDE-pi
@xscreensaver -no-splash
@bash /home/pi/compo.sh
```


