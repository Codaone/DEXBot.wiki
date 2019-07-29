# Windows

DEXBot for Windows now has an Install Wizard. See the .exe file here: https://github.com/Codaone/DEXBot/releases/tag/0.13.3

For the most up-to-date version of the Installer, please view https://github.com/Codaone/DEXBot and scroll down the page to see the "Download the latest release for Windows, OSX and Linux from:...." link.

Atlernatively; you can either download a [package](https://github.com/Codaone/DEXBot/releases) or install from the command-line. If you want updates more often and quickly, take the command-line route. If you just want it as easily as possible download the package, which is recommended for the Windows users.

Supported Windows versions: 7, 8.1 and 10

# Using package

## Installation
1. Download the latest release zip file 
2. Extract the file into your folder of choice 

## Running
1. Double click either dexbot-cli.exe or dexbot-gui.exe

## Updating
1. Remove the old version (no need to delete config and database files)
2. Repeat installation process

# Using Git 

## Installation
This method of installation is for advanced users only and requires external tools to be installed.
- [Git](https://git-scm.com/downloads)
- [Python 3.5.2](https://www.python.org/downloads/release/python-352/) or newer
- [Visual Studio Build Tools](https://visualstudio.microsoft.com/downloads/#build-tools-for-visual-studio-2017). Make sure to check the "build tools" checkbox

Open run with WIN + R. Type cmd and press Enter to open Windows terminal.

1. Copy and paste the following commands one line at a time into the terminal and press Enter. 
```
git clone https://github.com/Codaone/DEXBot.git dexbot
cd dexbot
```
2. Create virtualenv. (Try this if the 3rd step fails)
```
pip install virtualenv
virtualenv venv
venv\Scripts\activate
```
3. Install requirements and build the project.
```
pip install -r requirements.txt
python setup.py build
python setup.py install
```
In case you have 'make' installed you can skip step 2 and 3, and instead: 

```
make install-user
```
NOTE: If installation gives an error when using make, try doing it with first method. (Same with updating.)
## Running
Run GUI with command `dexbot-gui.exe` or `python gui.py`

OR

Run CLI with command `dexbot-cli.exe` or `python cli.py run`

NOTE: If you completed step 2, remember to activate virtualenv each time before running the bot.

## Updating
Assuming you are on master branch and inside the dexbot folder:
```
git pull
python setup.py build
python setup.py install
```

In case you have 'make' installed updating can be done inside the dexbot folder

```
git pull
make install-user
```

## Troubleshooting

Have a look at [common problems](https://github.com/Codaone/DEXBot/wiki/Common-problems).