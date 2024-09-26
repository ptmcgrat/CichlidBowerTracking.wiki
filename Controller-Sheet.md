## Cd  -Instructions to reboot

In google sheet, identity machine with problem

1. Log in to the Georgia Tech VPN using Global Protect.
2. In bash terminal,
```
ssh [pi@130.XXX]
[enter password]
screen -r
```
3. In slack, take screenshot and send to the mc-multi channel. Send tank number and error type to mc-multi (error types: Red stop, missed ping, duplicated data)
4. In terminal, 
```
Ctrl-A , Ctrl-D  [to leave the screen]
sudo reboot -h now
```
5.Wait 1-2 minutes
6. In terminal
```
ssh [pi@100.XXX](mailto:pi@100.XXX).X.X
[enter password]
screen -S master
cd CichlidBowerTracking/cichlid_bower_tracking 
python3 collectData.py
Ctrl-A, Ctrl-D (leave the screen)
Ctrl-D (exit the pi)
```
7. In the Google Sheet, wait until the Status for the Pi says "Awaiting Command." Then, select "Restart" from the drop-down under "Command." Wait until the Status returns to running (should not take longer than 5 minutes, usually much less).

8. Record error in error list [YH Pi Error Chart](https://docs.google.com/spreadsheets/d/1a-HIal4Qe3AJ8izVl47Jm03j72nFdIBqW0nu-lUsV9I/edit?usp=sharing)


## Command glossary

* cd: linux command to change directory
* sudo: perform action as superuser
* sudo reboot -h now: reboot device now as superuser
* screen: screen is a linux command that allows us to open several terminal instances within a single terminal window manager. Processes running on screen continue to run even if you end the ssh.
* screen -r: reattach to the screen
* screen -S master: create a new session screen named master
* Ctrl-A: send command to screen
* Ctrl-A  D: send command to screen to detach. Per the documentation for screen, Ctrl-A  Ctrl-D also works.


## More information about screen:
* https://www.gnu.org/software/screen/manual/screen.html
* https://www.tecmint.com/screen-command-examples-to-manage-linux-terminals/
* https://raspi.tv/2012/using-screen-with-raspberry-pi-to-avoid-leaving-ssh-sessions-open