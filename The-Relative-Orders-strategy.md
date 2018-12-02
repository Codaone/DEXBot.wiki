This strategy places a buy order below the center price and a sell order above the center price. When both orders fill, the account will have a little more of both assets, as it will have sold for more than it bought. The strategy adds liquidity close to the current price, and so serves traders wanting to buy or sell right now with as little slippage as possible.

This strategy practically requires the bot to be online constantly. If you run the bot on a laptop, consider the 
[Staggered Orders strategy](https://github.com/Codaone/DEXBot/wiki/The-Staggered-Orders-strategy).

## Worker Parameters

Each parameter can be acquired by a few different means. For instance, the _center price_ can be specified manually, calculated from the closest opposite orders on the market, or calculated from a certain depth in the orderbooks. Additional methods will still be added, but the existing methods already enable a huge amount of possible configuration combinations from which to choose and experiment with. Here are the existing ones by category (not by actual order):
### Center Price (to be thought of as the reference price for placing own orders)
- [ ] **[Center Price](https://github.com/Codaone/DEXBot/wiki/Fixed-Center-Price):** You can input any price value for _Quote asset_, which the bot will respect. "Measure center price from market orders" must be disabled for this method to be available
- [ ] **[Measure center price from market orders](https://github.com/Codaone/DEXBot/wiki/Dynamic-Center-Price):** means that each time new orders are placed, the market center price is calculated from the opposite orders in the market.
- [ ] **[Measurement depth](https://github.com/Codaone/DEXBot/wiki/Center-Price-from-Depth):** If zero, the center price is calculated from highest bid and lowest ask, regardless of the size of the orders. They might be dust orders, and thus give us poor information. If nonzero(n), the bid and ask prices (of which the center price is calculated) are the average prices you would get by selling n _quote_ or you would have to pay for buying n _quote_.
- [ ] **[Center Price Offset based on asset balances](https://github.com/Codaone/DEXBot/wiki/Center-Price-Offset-Based-on-Asset-Balances):** This will move your center price up or down based on your asset balances and defined _Spread_. This helps keep your assets and order sizes balanced, and also helps coping with trending prices.
- [ ] **Manual center:** You can add an additional offset to move the orders up or down if you think the market is trending. This is independent of the aforementioned automatic offset; you can use either or both. Be careful with this as it could cause the bot to sell everything.

### Spread

- [ ] **[Fixed Spread](https://github.com/Codaone/DEXBot/wiki/Fixed-Spread):** "Dynamic spread" must be disabled for this option to be available. Spread means _how many percent higher will your ask be than your bid_, so you can use numbers bigger than 100%.
- [ ] **[Dynamic spread](https://github.com/Codaone/DEXBot/wiki/Dynamic_Spread):** Makes your spread depend on the market's spread - making it change every time new orders are created. To reset orders on market spread changes, you also need to enable "Reset orders on price change" option.
- [ ] **[Market depth](https://github.com/Codaone/DEXBot/wiki/Dynamic_Spread):** If zero, the market spread will be calculated from the opposite orders on the market, regardless of the order sizes. They might be dust orders, giving us the illusion of a smaller than actual spread. If nonzero(n), the spread will be calculated from n _quote_ depth in the orderbooks. (what would be the average price for/of n _quote_.)
- [ ] **[Dynamic spread factor](https://github.com/Codaone/DEXBot/wiki/Dynamic_Spread):** How many percent of the market spread should our spread be. < 100% will give us a spread smaller than the market.

### Order Size

- [ ] **[Fixed Order Size](https://github.com/Codaone/DEXBot/wiki/Fixed-Order-Size):** Order size in _Quote Asset_, for both buy and sell orders. "Relative order size" must be unchecked for this option to be available.
- [ ] **[Relative Order Size]():** Order size relative to how much of the asset you have. 10% means it will allocate 10% of the _Base asset_ you have, and 10% of the _Quote asset you have.

### Reset Options

- [ ] **[Reset orders on partial fill](https://github.com/Codaone/DEXBot/wiki/Reset_Options):** If unchecked, orders will be reset only when completely filled. The percentage means how many percent of the order must be filled to trigger order resets.
- [ ] **[Price change](https://github.com/Codaone/DEXBot/wiki/Reset_Options):** If unchecked, orders will be replaced only when expired or filled. When enabled, it will keep an eye on the market center price, and if changed more than <your defined percentage> it will trigger an orders reset.
- [ ] **[Order expiration](https://github.com/Codaone/DEXBot/wiki/Reset_Options)** (seconds): With this you can force orders to reset every n seconds. In effect, the orders will follow market price more closely

## When and how to use this strategy

This strategy is suitable for markets where there is sufficient activity and enough participants for it to be hard to manipulate. It is also important that sufficient price discovery has already happened, so the market doesn't fluctuate too much. For new and/or fluctuating markets, [Staggered Orders](https://github.com/Codaone/DEXBot/wiki/The-Staggered-Orders-strategy) is a much better choice.

For maximal profit opposite orders need to be similar in size. Your profit is determined by the smaller of the orders. You need to look for values that give you the best combination of a spread as large as possible, and as many filled orders as possible. The market activity in question limits both. In active markets you get lots of filled orders, and the spreads are small. In inactive markets the spreads are large, but filled orders only few.

It is wise to start by experimenting with conservative parameters, like a 10-20% spread and 1-10% relative order size, and see if it makes any trades and any profit. Then gradually adjust values to more aggressive.

Please note that if you start the strategy one-sided, it could aggressively try to balance your portfolio. It shouldn't buy at stupid prices though. In any case, it might be better to manually aquire some of the other asset before starting the bot.