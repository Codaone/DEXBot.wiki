# GUI version
Tested on Pi 3 B+ with Raspbian Stretch 7.0 by @octomatic on Telegram

```
$ sudo apt-get install gcc make libssl-dev python3-pip python3-dev git
$ git clone https://github.com/Codaone/DEXBot.git dexbot
$ cd dexbot   
$ nano requirements.txt
```
Comment out the pyqt5==5.10 line by adding a hash to the beginning: `#pyqt5==5.10`
Save and exit with ctrl+x and enter. Then:
```
$ make install-user
```
In case you want dexbot system-wide, use `make install` instead.

# CLI version
to run the CLI version: 