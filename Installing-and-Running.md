# Ubuntu 16.04

## Installation
```
$ sudo apt-get install build-essential autoconf libtool pkg-config python-opengl python-imaging python-pyrex python-pyside.qtopengl idle-python2.7 qt4-dev-tools qt4-designer libqtgui4 libqtcore4 libqt4-xml libqt4-test libqt4-script libqt4-network libqt4-dbus python-qt4 python-qt4-gl libgle3 python-dev libssl-dev
$ git clone https://github.com/Codaone/DEXBot.git
$ cd dexbot   
$ make install-user
```
## Running
`$ dexbot-gui`

The bot writes a log file in the same working directory. You can watch it's output with: `tail -f dexbot.log`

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