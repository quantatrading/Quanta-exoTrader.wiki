# How It Works: A Beginner's Guide to Quanta exoTrader

Welcome to Quanta exoTrader. This guide aims to detail the key features and settings of exoTrader, ensuring even those new to trading can understand and effectively use the algorithm.

## Understanding Basic Strategy Settings

Think of setting up your trading strategy like setting up your new smartphone. You adjust the settings to make sure it works optimally for your needs. Here's how you can tailor your trading approach with exoTrader:

- **Trading Size and Frequency**: You decide how much currency (like Bitcoin) to use for each trade. Setting a limit (`TRADE_LIMIT`) controls your risk. Choosing how often the algorithm checks the market (`PERIOD`) lets you capture opportunities at your preferred timeframe, fast markets for aggresive trading or higher timeframes for a less aggressive approach.

- **Compliance and Efficiency**: To comply with exchange rules, you set a minimum trade size - this the minimum value in BASE (i.e USDT) that the exchange allows (`MIN_VOLUME_TO_SELL`), ensuring all your trades are valid and won't be rejected. You also avoid using outdated data (`IGNORE_TRADES_BEFORE`) that will ensure previous trading data is not included in exoTraders calculations.

## Managing Risk with Safety Settings

In trading, managing your risk is as crucial as seeking profit. exoTrader gives you tools to protect your investments:

- **Market Trend Awareness**: `TREND_PROTECTION` stops you from buying when the market trend is going down. It's like having a weather app that tells you to carry an umbrella when it's likely to rain, avoiding unnecessary exposure.

- **Safe Price Purchase**: `BUY_BELOW_BEP` ensures you only buy at prices that are below your algorithmic break-even point, helping you avoid overbuying during sudden price spikes.

- **Emergency Exit**: `SELL_ALL_ASSET` is a setting that when turned on, allows exoTrader to sell all your quote balance at the next profitable opportunity, useful in rapidly falling markets to prevent lost opportunities.

- **Full Sell Gain**: `SELL_ALL_ASSET_GAIN` sets the minimum gain required for a full sell (emergency exit). It’s like setting a reserve price at an auction to ensure you only sell when the price is high enough to make your desired profit (available from v1.7).

- **Dont Enter New Position**: `STOP_AFTER_FULL_SELL` is a setting that when turned on, allows the algorithm to stop further trading once all quote is sold. Useful for exiting a spot position and awaiting the traders input before continuing trading (available from v1.7).

![USDTSOL Avoiding Drawdown](https://github.com/quantatrading/Quanta-exoTrader/assets/3750100/d0f9d911-217a-40ef-ad87-8969891ba53a)
**Example where Market Trend Awareness avoided 37% drawdown (March 2024) when price experienced heavy downside.**

## Profit Taking with Partial Sell Settings

Imagine you're selling pieces of a profitable asset to secure some gains while hoping the price goes higher. exoTrader lets you do just that with cryptocurrencies:

- **Partial Sells**: You can choose to sell just a part of your asset when it's profitable but still below your initial cost (`PARTIAL_SELL_BELOW_BEP`). It's like cashing out winnings bit by bit while leaving some money in the game.

- **Control Over Your Profit Taking**: How much of your asset to sell (`PARTIAL_SELL_RATIO`) and at what minimum profit (`PARTIAL_SELL_GAIN`) can be pre-decided, offering you flexibility in how and when you secure your gains.

![USDCETH partial sell orders](https://github.com/quantatrading/Quanta-exoTrader/assets/3750100/c38c7bcd-f73d-4a7b-ba78-71f0dfe4ef23)
**Example of aggressive settings where ETH price fell 27% (March 2024). Partial Sell orders are booking profit despite being below BEP**

## Streamlining Trades with Order Handling

Order handling is about making your trading as efficient as possible, reducing missed opportunities and unnecessary costs:

- **Order Types**: Choose between automatically setting exact price limits for your trades (`POST_ONLY_ORDERS`) or letting them execute at the best available price (market orders). It’s akin to choosing between setting a strict budget for shopping or grabbing the best deal as you see it.

- **Order Positioning and Timing**: Where your orders sit in the line (`BID_ORDER_BOOK_POSITION` and `ASK_ORDER_BOOK_POSITION`) can affect how quickly they are filled. How long they stay open (`ORDER_REFRESH_DELAY`) ensures they are canceled if not filled within a set time, keeping your trades up-to-date with current prices.

- **Keeping Orders Fresh**: The `ORDER_KILL` feature acts like a reset button, clearing out any pending orders at the end of your trading session to prevent them from executing at an undesirable price.

- **Trade Cooldown Management**: The (`BUY_TRADE_TIMER_MULTIPLE`and `SELL_TRADE_TIMER_MULTIPLE`) settings help space out your trades. By setting these multipliers, you control how long to wait between trades, based on a multiple of the trading period. This helps avoid too many quick successive trades. (available from v1.5)

![USDCVELODROME with limit makers](https://github.com/quantatrading/Quanta-exoTrader/assets/3750100/b6f400d6-0168-4dfe-90d3-d19de91238de)
**Example where limit makers are posted in user defined order book positions anticipating upside price moves (LIMIT MAKER #1).**

## Advanced Customisation with Algorithm Tuning

For those who want to dive deeper, exoTrader offers advanced settings to fine-tune the algorithm according to the market's heartbeat:

- **WT Channel Length (`WT_CH_LENGTH`) and WT Average Length (`WT_AVG_LENGTH`)**: Adjusting these parameters tweaks how the system senses and reacts to price movements—longer settings for smoother, less reactive signals, shorter for quicker responses.

- **Buy/Sell Thresholds (`WT_BUY_LEVEL` and `WT_SELL_LEVEL`)**: Set specific levels where the system recognises it’s a good time to buy or sell, much like setting a thermostat to trigger heating or cooling at certain temperatures.

## Miscellaneous Settings for Enhanced Control

Beyond the core trading functions, exoTrader provides additional settings to personalise your trading experience:

- **Enable/Disable Trades (`BUY_ENABLED` and `SELL_ENABLED`)**: Sometimes, you might want to pause buying or selling; toggling these lets you do that without altering your other settings.

- **Verbose and Charting (`VERBOSE` and `DISPLAY_CHART_SHAPES`)**: Turning on Verbose Mode gives you a detailed play-by-play of the trading algorithm’s decisions, great for learning or troubleshooting. Displaying Chart Shapes can visually map out trading signals directly on the charts, enhancing your understanding of the strategy's actions.

![Verbose logging](https://github.com/quantatrading/Quanta-exoTrader/assets/3750100/6933516d-4ca7-4fda-8ae6-39ac195c55b3)
**Example of verbose logging, outputting detailed information in console for headless operation or diagnostics.**

By configuring these settings, traders can customise their trading experience to align perfectly with their financial goals, risk tolerance, and market conditions. This flexibility makes Quanta exoTrader a powerful tool in your trading kit, enabling both novice and experienced traders to navigate the complexities of cryptocurrency markets with greater confidence and control.
