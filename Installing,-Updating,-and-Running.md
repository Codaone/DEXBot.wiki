# Ubuntu 16.04

## Installation
```
$ sudo apt install python3-pip
$ git clone https://github.com/codaone/dexbot
$ cd dexbot    
$ make install-user
```
## Running
```
$ python3 app.py
```

## Updating
Assuming you are on master branch:
```
$ git pull
$ make install-user
```
If git complains that it will overwrite app.py, command it to `git pull app.py` and try again