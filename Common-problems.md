# Installation problems
Nothing here yet


# Bot doesn't place orders
## Signature / key problems
* Try upgrading the Python cryptography package with: `pip3 install --upgrade cryptography` and running again
* If you see errors about several private keys for the same account, you need to empty the wallet from keys. First delete all workers. Then run `uptick wipewallet`. Now there should be no wallet and no keys. Start from zero.

# Crashes
## DEXBot GUI freezes and no orders are created
This often happens when an order is filled at the same time as the bot tries to cancel it, and "Object not found". The solution is to close the window by force and if necessary use the key combo CTRL + c in the command line where you started the bot. Then you can simply start it again and put it to work.

In BTS:MPA (Market Pegged Assets such as BitUSD and BitCNY) markets, if a force settlement fills your order, the bot doesn't yet recognize it and consequently disables itself because it isn't sure what happened. This will be fixed eventually but for time being just pause->play or restart the whole DEXBot-gui.