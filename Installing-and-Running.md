You can either download a [package](https://github.com/Codaone/DEXBot/releases) or install from the command line. If you want updates more often and quicky, take the command line route. If you just want it as easily as possible take the package. For Windows users I always suggest downloading the package.

# Windows
## Installing and upgrading
1. Download the latest release zip file
2. Extract the file into your folder of choice

## Running the bot
1. Double click either dexbot-cli.exe or dexbot-gui.exe


# Linux
Tested on Ubuntu 16.04 LTS, but should work on other debian based distros also
## Installation
Copy paste the following commands into the terminal and press enter, one line at a time. Don't copy the $-sign, as it just signifies that you run the command as a normal user - not superuser.
```
$ sudo apt-get install build-essential autoconf libtool pkg-config python-opengl python-imaging python-pyrex python-pyside.qtopengl idle-python2.7 qt4-dev-tools qt4-designer libqtgui4 libqtcore4 libqt4-xml libqt4-test libqt4-script libqt4-network libqt4-dbus python-qt4 python-qt4-gl libgle3 python-dev libssl-dev
$ git clone https://github.com/Codaone/DEXBot.git dexbot
$ cd dexbot   
$ make install-user
```
## Running
Type the following command (without the $-sign) and press enter.
`$ dexbot-gui` for GUI or `dexbot-cli run` for CLI

The bot writes a log file in the same working directory. If you are running the gui you can watch the output with: `tail -f dexbot.log` (write in a separate cli and press enter)

A local API node can be configured in `~/.config/dexbot/config.yml`.

You can run the gui.py file in the /DEXBot folder. Install lubuntu for a GUI.

Use your "private key" not your web password for Crypto-Bridge for the worker privkey. You can find it in the public/private key viewer.


## Updating
Assuming you are on master branch:
```
$ git pull
$ make install-user
```

## Troubleshooting
Have a look at [common problems](https://github.com/Codaone/DEXBot/wiki/Common-problems).