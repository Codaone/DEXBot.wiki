# Ubuntu 16.04

## Installation
```
$ sudo apt install python3-pip python3-setuptools python3-dev python3-wheel libssl-dev pyqt5-dev-tools
$ git clone https://github.com/Codaone/DEXBot.git
$ cd dexbot   
$ make install-user
```
## Running
`$ dexbot-gui`

The bot writes a log file in the same working directory. You can watch it's output with: `tail -f dexbot.log`

A local API node can be configured in `~/.config/dexbot/config.yml`.


## Updating
Assuming you are on master branch:
```
$ git pull
$ make install-user
```

## Troubleshooting
Have a look at [common problems](https://github.com/Codaone/DEXBot/wiki/Common-problems).