# Quanta exoTrader - TradingView Tuning

## Overview

Quanta exoTrader is an advanced trading algorithm developed specifically for digital currency and cryptocurrency markets which are known for their high volatility. This strategy uses a wave form core algorithm for signals and two additional guards to find high probability reversal points to buy and sell, focusing on the natural rise and fall of market prices known as accumulation and distribution.

## Strategy Logic

### High-Level Functionality
The strategy combines signals and guards from the algorithm. By analysing these signals together, it determines the best moments to enter or exit the market.

### Buy Signal Criteria
- **Market Trend Compliance**: Checks if the current price is in agreement with the overall trend.
- **Indicator Confluence**: Looks for multiple signals to agree on an confluence condition, indicating a good time to buy.
- **Safety Checks**: Ensures extra conditions are met, such as the price being below the average price, to make safer purchases.

### Sell Signal Criteria
- These are essentially the opposite of the buy criteria. The strategy looks for conditions and prices at the top of the wave form to decide when to sell.

## Implementation and Testing

### Running Backtests
1. Set up the backtesting environment with the desired historical data range and the amounts you want to test trading with.
2. Apply the strategy to your selected cryptocurrency trading pair to see how it would have performed historically.
3. Adjust the settings based on the outcomes to fine-tune the strategy's effectiveness.

### Interpreting Backtesting Results
- **Performance Metrics**: Look at how much profit the strategy would have made, the percentage of winning trades, and how much the value of the portfolio could have dropped at its lowest point.
- **Trade Log Analysis**: Review the details of each trade to understand under what market conditions the strategy performs best.
- **Visual Cues**: The charts will show buy and sell signals as small icons or lines, helping you visualize when and why the strategy made certain decisions.

## Configuration Parameters

### Back Testing Settings
- **Backtest Start and End**: Define the historical period you want to analyse. Setting the correct period can help you understand how the strategy performs during different market conditions.
- **Buy and Sell Quote Amount**: Specify how much of the cryptocurrency you want to buy or sell during the simulation. This helps in testing the strategy's performance with different investment sizes.

## Safety Settings

The safety settings section comprises configurations related to risk management and trade safety. Traders can enable or disable trend protection, safe trade, and full sell-only mode. These settings help traders mitigate risks associated with unfavorable market conditions, ensuring that buy orders are executed only during bullish trends, below break-even prices, or with the option to sell the entire quote balance during downtrends. By utilising these safety features, traders can enhance the resilience of their trading strategy and protect capital from potential losses.

- **Trend Protection (`TREND_PROTECTION`) - Default: false**
  - **Purpose**: Enables or disables trend protection, allowing the algorithm to avoid buying in bearish market conditions.
  - **Impact**: When trend protection is enabled, the algorithm refrains from initiating buy orders if the macro trend (H4) is bearish, reducing the likelihood of entering positions during downtrends. Disabling trend protection may result in buy orders being executed regardless of the prevailing market direction, increasing the risk of losses during downtrends.

- **Safe Trade (`BUY_BELOW_BEP`) - Default: true**
  - **Purpose**: Determines whether buy orders are only executed below the break-even price, helping to ensure purchases occur at favorable prices.
  - **Impact**: Enabling safe trade ensures that buy orders are executed only when the price is below the break-even point, reducing the risk of buying at overvalued prices. Disabling safe trade allows buy orders to be executed regardless of price position relative to the break-even point, potentially leading to purchases at less favorable prices.

- **Full Sell Only (`SELL_ALL_ASSET`) - Default: false**
  - **Purpose**: Enables or disables full sell-only mode, allowing the algorithm to sell the entire quote balance on the next sell signal.
  - **Impact**: When full sell-only mode is enabled, the algorithm sells the entire quote balance on the next sell signal, which can be beneficial during downtrending markets to liquidate positions quickly. Disabling full sell-only mode allows for standard sell orders, providing more flexibility in managing assets during varying market conditions.

## Algorithm Tuning

The algorithm tuning section consists of advanced parameters for fine-tuning the trading algorithm's technical indicators and signal generation. Traders can adjust parameters such as WT channel length, RSI length, Bollinger length, and various guard settings. These settings allow traders to customise the algorithm's sensitivity to market trends, momentum, volatility, and oversold/overbought conditions. By fine-tuning these parameters, traders can optimise the algorithm's performance and adaptability to different market environments, enhancing the precision and effectiveness of their trading strategy.

- **WT Channel Length (`WT_CH_LENGTH`) - Default: 10**
  - **Purpose**: Adjusts the lookback period for the main wave component of the wave form, affecting how quickly the strategy reacts to price changes.
  - **Impact**: Modifying this length changes the sensitivity of the wave form to recent price movements. Longer periods smooth out fluctuations, potentially missing early signals but reducing false positives. Shorter periods increase responsiveness, capturing more immediate market shifts at the risk of increased noise.

- **WT Average Length (`WT_AVG_LENGTH`) - Default: 21**
  - **Purpose**: Defines the smoothing period for the signal line within the wave form, influencing the clarity and reliability of trade signals.
  - **Impact**: Adjusting this length affects the delay in signal crossovers. Longer averages provide more robust signals at the expense of timeliness, while shorter averages generate more timely but potentially less reliable signals.

- **WT SMA Length (`WT_SMA`) - Default: 3**
  - **Purpose**: Determines the length of the Simple Moving Average applied to the wave form, smoothing out short-term price fluctuations.
  - **Impact**: Shorter SMA lengths increase the oscillator's responsiveness, suitable for capturing short-term trends but potentially leading to more false signals. Longer lengths provide smoother outputs, filtering out noise but potentially causing delayed responses.

- **WT Sell Level (`OB_LEVEL_ONE`) - Default: 53**
  - **Purpose**: Sets the threshold for identifying sell conditions using the wave form, signaling potential sell opportunities.
  - **Impact**: Higher thresholds result in fewer sell signals, ensuring trades occur in more clearly overbought conditions, suitable for avoiding premature exits. Lower thresholds increase sensitivity, potentially capturing earlier sell signals but risking false positives.

- **WT Buy Level (`OS_LEVEL_ONE`) - Default: -53**
  - **Purpose**: Establishes a threshold for detecting buy conditions, indicating potential reversals and buying opportunities.
  - **Impact**: Lower thresholds result in more frequent buy signals, potentially capturing early entry points but risking false positives. Higher thresholds reduce the number of buy signals, ensuring trades occur in more deeply oversold conditions.

- **RSI Length (`RSI_LENGTH`) - Default: 14**
  - **Purpose**: Determines the calculation period for the Relative Strength Index (RSI) bound transformation, affecting its sensitivity to short-term price changes.
  - **Impact**: Longer RSI lengths provide smoother outputs, suitable for identifying longer-term trends but potentially resulting in delayed signals. Shorter lengths increase responsiveness, capturing short-term price movements but potentially leading to more noise.

- **RSI Buy Level (`BUY_RSI_LEVEL`) - Default: 30**
  - **Purpose**: Defines the maximum RSI value required to trigger buy signals, ensuring purchases occur in genuinely oversold conditions.
  - **Impact**: Lower buy levels lead to more frequent buy signals, potentially capturing early market reversals but increasing the risk of false positives. Higher levels provide more conservative entry points, reducing the risk of entering prematurely but potentially missing early opportunities.

- **RSI Sell Level (`SELL_RSI_LEVEL`) - Default: 70**
  - **Purpose**: Specifies the minimum RSI value needed to trigger sell signals, helping traders capitalise on market peaks before potential downturns.
  - **Impact**: Higher sell levels result in fewer sell signals, ensuring exits occur at higher RSI values and potentially maximising profits. Lower levels increase sensitivity, potentially capturing early sell signals but increasing the risk of premature exits.

- **Bollinger Length (`BB_PERIOD`) - Default: 50**
  - **Purpose**: Adjusts the period over which Bollinger Bands are calculated, influencing the indicator's sensitivity to price volatility.
  - **Impact**: Longer periods provide a broader view of price volatility, resulting in fewer but potentially more reliable signals. Shorter periods increase responsiveness, capturing short-term price movements but potentially leading to more false signals.

- **Bollinger Multiplier (`BB_STDEV`) - Default: 1.25**
  - **Purpose**: Sets the standard deviation multiplier for Bollinger Bands, determining the bands' width and sensitivity to price deviations.
  - **Impact**: Increasing the multiplier widens the bands, increasing the sensitivity to price movements but potentially leading to more false signals. Decreasing the multiplier narrows the bands, reducing sensitivity but potentially missing significant price moves.

- **Use RSI on Buy (`USE_RSI_BUY`) - Default: True**
  - **Purpose**: Enables or disables the use of RSI as a guard for buy decisions, allowing traders to adjust the strategy's aggressiveness based on RSI readings.
  - **Impact**: Enabling RSI on buy decisions adds a layer of confirmation to buy signals, potentially reducing the number of trades but increasing their quality. Disabling it may lead to more frequent buy signals but with increased risk.

- **Use RSI on Sell (`USE_RSI_SELL`) - Default: True**
  - **Purpose**: Enables or disables the use of RSI as a guard for sell decisions, allowing traders to adjust the strategy's conservatism based on RSI readings.
  - **Impact**: Enabling RSI on sell decisions adds confirmation to sell signals, potentially reducing the number of trades but increasing their quality. Disabling it may lead to more frequent sell signals but with increased risk.

- **Use Bollinger Bands on Buy (`USE_BBANDS_BUY`) - Default: True**
  - **Purpose**: Determines whether to incorporate Bollinger Bands as a guard into buy decisions, providing additional confirmation for trade entries based on price volatility.
  - **Impact**: Enabling Bollinger Bands on buy decisions adds validation to buy signals, potentially reducing the number of trades but increasing their quality. Disabling it may lead to more frequent buy signals but with increased risk.

- **Use Bollinger Bands on Sell (`USE_BBANDS_SELL`) - Default: True**
  - **Purpose**: Determines whether to incorporate Bollinger Bands as a guard into sell decisions, providing additional confirmation for trade exits based on price volatility.
  - **Impact**: Enabling Bollinger Bands on sell decisions adds validation to sell signals, potentially reducing the number of trades but increasing their quality. Disabling it may lead to more frequent sell signals but with increased risk.

## Conclusion


