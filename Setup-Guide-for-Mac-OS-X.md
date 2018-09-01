Please contribute

# Tested on MacOS Sierra 10.12.6
(Sierra with python version 3.6.3 with openssl 0.9.8zh 14 Jan 2016)

*** IMPORTANT: Does not work on MacOS High Sierra 10.13.6 yet. (fails on default openssl 2.2.7) ***


## Installation
Bring up a terminal

First, make sure you have the python3 version installed from https://python.org. This install will not work with default python  version 2

Copy and paste the following commands into the terminal one line at a time and press Enter. Don't copy the $-sign, as it just signifies that you run the command as a normal user - not superuser.
```
$ make check 
$ pip install --upgrade pip (if needed) 
$ git clone https://github.com/Codaone/DEXBot.git dexbot
$ cd dexbot   
$ make install-user
```
If you just want the CLI version without graphics (which will work on more systems), instead of `make install-user` do `pip3 install --user -e .` (the dot included)