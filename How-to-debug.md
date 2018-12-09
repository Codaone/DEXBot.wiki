# Dexbot logging

By default, dexbot uses `info` level logging. You can look at `dexbot.log` file, see [File locations](Common-problems#file-locations).

# How to debug dexbot

When you have an errors during dexbot execution it's often desirable to provide a debug log in the bugreport. To provide a base-level debug you need to run dexbot in cli mode using the following command:

`dexbot-cli -v4 run`

`-v4` switch raises the loglevel to `debug`.

# Debug levels

* 1-4: dexbot only
* 5-8: debug grapheneapi (python-graphenelib library)
* 9-13: debug graphenebase (python-graphenelib library)