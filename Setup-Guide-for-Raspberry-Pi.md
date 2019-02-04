# Installation
## GUI version
Tested on Pi 3 B+ with Raspbian Stretch 7.0 by @thehapax

This is the version of RaspianStretch June 2018 that works with the following instructions: 

RASPBIAN STRETCH WITH DESKTOP
Image with desktop based on Debian Stretch
Version:June 2018
Release date:2018-06-27
Kernel version:4.14

You can download the Raspian Stretch Desktop from here: https://www.raspberrypi.org/downloads/raspbian/

```
$ sudo apt-get update
$ sudo apt-get upgrade
$ sudo apt-get install gcc make libssl-dev python3-pip python3-dev git
$ git clone https://github.com/Codaone/DEXBot.git dexbot  (or get latest release source)
$ cd dexbot   
$ nano requirements.txt
```
Comment out the pyqt5==5.10 line by adding a hash to the beginning: `#pyqt5==5.10`
Save and exit with ctrl+x and enter.

Install PyQt5 from the command line:

```
$ sudo apt-get update
$ sudo apt-get install qt5-default pyqt5-dev pyqt5-dev-tools

```
 Then I run make check to see if the dependencies are all ok, followed by install-user
```
$ make check 
$ make install-user
```
In case you want dexbot system-wide, use `sudo make install` instead.

## CLI only
```
$ sudo apt-get update
$ sudo apt-get upgrade
$ sudo apt-get install gcc make libssl-dev python3-pip python3-dev git
$ git clone https://github.com/Codaone/DEXBot.git dexbot
$ cd dexbot
$ pip3 install --user -e . # include the dot
# or for system-wide:
$ sudo pip3 install -e . # include the dot
```
# Running
## CLI version

to run the CLI version: 
```
$ python3 cli.py configure 
```
or locate the dexbot-cli in your home dir. After configuration you can run it with:
```
$ dexbot-cli run
```

## GUI version

Launch dexbot-gui with the launcher (alt + F2) or from a terminal
The binaries may end up in your home dir. If you can't find them, try 
```
$ python3 gui.py 
```

# Arch Linux for ARM
You need *base-devel*, *python3-pip*, and *git* installed. If you want gui, install *pyqt5* using pacman. Then proceed with the instructions above.