## Checklist
- [ ] Did you use active private key, not wallet password, when creating Worker
- [ ] Did you use a separate account for each Worker
- [ ] Did you write the whole asset name with prefix (BRIDGE.LTC, OPEN.ETH, BTS, USD, STEALTH, etc)
- [ ] Did you make sure the account holds both the assets to be traded
- [ ] Does the account have some BTS for fee's
- [ ] Did you press the green play button to make the Worker actually work

## Installation problems
Nothing here yet


## Bot doesn't place orders
### Signature / key problems
* Try upgrading the Python cryptography package with: `pip3 install --upgrade cryptography` and running again
* If you see errors about several private keys for the same account, you need to empty the wallet from keys. First delete all workers. Then run `uptick wipewallet`. Now there should be no wallet and no keys. Start from zero.

### Missing config.yml
If the last line of the error message in the terminal is this:
```
TypeError: 'NoneType' object is not subscriptable
```
The `~/.config/dexbot/config.yml` might be empty or missing. If it's missing create it and paste the following into it:
```
node: wss://bitshares.openledger.info/ws
workers: {}
```

## Crashes
### DEXBot GUI freezes and no orders are created

#### Unknown order type
In BTS:MPA (Market Pegged Assets such as BitUSD and BitCNY) markets, if a force settlement fills your order, the bot doesn't yet recognize it and consequently disables itself because it isn't sure what happened. This will be fixed eventually but for time being just pause->play or restart the whole DEXBot-gui.

## File locations
Sometimes you can solve problems by starting fresh, that is, by removing the files that hold the keys and configuration.

#### Windows

- **Wallet:** `C:\Users<user>\AppData\Local\Fabian Schuh\bitshares\bitshares.sqlite`
- **DEXBot storage:** `C:\Users<user>\AppData\Local\Codaone\dexbot\dexbot.sqlite` (I must verify this)
- **DEXBot config:** ``

#### Linux

- **Wallet:** `.local/share/bitshares/bitshares.sqlite`
- **DEXBot storage:** `.local/share/dexbot/dexbot.sqlite`
- **DEXBot config:** `.config/dexbot/config.yml`

#### OSX
Yet to be discovered. Please report if you locate them