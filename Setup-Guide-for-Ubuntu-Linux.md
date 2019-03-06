# Linux

Tested on Ubuntu 16.04 LTS, but should work on other Debian based distribution of similar age. Ubuntu 14.04 is not supported.

Supported Ubuntu versions: 16.04 LTS and newer (for now only tested on Ubuntu 16.04 LTS)

**NOTE: when you run dexbot on a linux vps with a non root user you must run the setup from a virtual env. You cannot run the setup otherwise because you won't have write access to dist-packages**

## Installation
Bring up a terminal with CTRL + Alt + T.

Copy and paste the following commands into the terminal one line at a time and press Enter. Don't copy the $-sign, as it just signifies that you run the command as a normal user - not superuser.
```
$ sudo apt-get install gcc make libssl-dev python3-pip python3-dev git
$ git clone https://github.com/Codaone/DEXBot.git dexbot
$ cd dexbot   
$ make install-user
```
If you just want the CLI version without graphics (which will work on more systems), instead of `make install-user` do `pip3 install --user -e .` (the dot included)

### Missing packages
On some Ubuntu systems, it will complain about missing packages; you first need to make sure you have the universe repository:
```
$ sudo apt-get install -y software-properties-common
$ sudo add-apt-repository universe
```
NOTE: You don’t need to upgrade the system; the issue here is about the _range_ of packages available, not how new/old the packages are.

## Running
Type the following command (without the $-sign) and press enter.
```
$ dexbot-gui
```
The bot writes a log file in the same working directory. If you are running the GUI you can watch the output with: `tail -f ~/.local/share/dexbot/dexbot.log` (write in a separate command-line and press Enter)

A local API node can be configured in `~/.config/dexbot/config.yml`.

You can run the gui.py file in the /DEXBot folder. Install lubuntu for a GUI.

Use your "private key" not your web password for Crypto-Bridge for the worker privkey. You can find it in the public/private key viewer.

## Updating
Assuming you are on master branch:
```
$ cd ~/dexbot
$ git pull
$ make install-user
```
# Using package

## Installation
1. Download the latest release tar.gz file 
2. Extract the file into your folder of choice

## Running
1. Double click either dexbot-cli or dexbot-gui executable

## Updating
1. Remove the old version (no need to delete config and database files)
2. Repeat installation process

## Troubleshooting
Have a look at [common problems](https://github.com/Codaone/DEXBot/wiki/Common-problems).