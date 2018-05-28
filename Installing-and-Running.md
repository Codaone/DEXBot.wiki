You can either download a [package](https://github.com/Codaone/DEXBot/releases) or install from the command line. If you want updates more often and quicky, take the command line route. If you just want it as easily as possible take the package. For Windows users I always suggest downloading the package.

# Windows
## Installing and upgrading
1. Download the latest release zip file
2. Extract the file into your folder of choice

## Running the bot
1. Double click either dexbot-cli.exe or dexbot-gui.exe


# Linux
Tested on Ubuntu 16.04 LTS, but should work on other debian based distros of similar age .Ubuntu 14.04 is too old.

## Installation

Bring up a terminal with Control-Alt-T.

Copy paste the following commands into the terminal and press enter, one line at a time. Don't copy the $-sign, as it just signifies that you run the command as a normal user - not superuser.
```
$ sudo apt-get install gcc make libssl-dev python3-pip python3-dev git
$ git clone https://github.com/Codaone/DEXBot.git dexbot
$ cd dexbot   
$ make install-user
```

If you just want the CLI version without graphics (which will work on more systems), instead of `make install-user` do `pip3 install --user -e .` (that includes the dot)

### Missing packages

On some Ubuntu systems, it will complain about missing packages: you first need to make sure you have the universe repository:

```
$ sudo apt-get install -y software-properties-common
$ sudo add-apt-repository universe
```

NOTE: you don’t need to upgrade the system: the issue here is about the _range_ of packages available, not how new/old they are.

## Running

Type the following command (without the $-sign) and press enter.
```
$ dexbot-gui
```

The bot writes a log file in the same working directory. If you are running the gui you can watch the output with: `tail -f dexbot.log` (write in a separate cli and press enter)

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

## Troubleshooting
Have a look at [common problems](https://github.com/Codaone/DEXBot/wiki/Common-problems).