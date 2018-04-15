# Installation problems



# Bot doesn't place orders
## Signature / key problems
* Try upgrading the Python cryptography package with: `pip3 install --upgrade cryptography` and running again
* If you see errors about several private keys for the same account, you need to empty the wallet from keys. First delete all workers. Then run `uptick wipewallet`. Now there should be no wallet and no keys. Start from zero.

# Crashes