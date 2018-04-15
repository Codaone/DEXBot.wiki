# Ubuntu 16.04

## Installation
```
$ sudo apt install python3-pip python3-setuptools python3-dev python3-wheel libssl-dev
$ git clone https://github.com/codaone/dexbot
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
If git complains that it will overwrite app.py, command it to `git pull app.py` and try again

## Troubleshooting
Have a look at [common problems](https://github.com/Codaone/DEXBot/wiki/Common-problems).