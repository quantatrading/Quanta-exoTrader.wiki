# Quanta exoTrader Sidebar Metrics

This document provides a comprehensive overview of the sidebar metrics and operational indicators used in the Quanta exoTrader trading strategy. Each section of the document details specific financial metrics, performance and risk metrics, volume and exposure metrics, sidebar signals, and additional operational metrics. It outlines the value, purpose, and impact of each metric and indicator, equipping traders with crucial insights into how each component contributes to the overall effectiveness of the trading strategy. These detailed descriptions ensure traders understand the implications of these metrics on their trading decisions, optimising strategy execution and risk management.

The structured approach of the documentation helps traders grasp the complex interactions and dependencies within the trading environment facilitated by the Quanta exoTrader. By offering a deep dive into operational metrics such as refresh speed, code processing times, and the timing of API calls, the document highlights the strategy’s operational efficiency and responsiveness. This clarity aids traders in maximising their use of the platform, ensuring that they are making informed decisions based on the latest market data and the strategic insights provided by the comprehensive array of trading metrics and indicators.

## Financial Metrics

### Realised Profit
This metric represents the profit locked in from selling the trading pair above its cost basis, accounting for the costs associated with both buying and selling the assets.
- **Value**: `Realised Profit`
- **Purpose**: To provide a clear measure of the actual profits secured from trades that have been completed.
- **Impact**: Positive values indicate successful trading outcomes, increasing the trader's capital and confidence in the strategy.

### Unrealised Profit
This reflects potential gains or losses on positions that are open and not yet settled, showing how the value of open positions has changed with market prices.
- **Value**: `Unrealised Profit`
- **Purpose**: To monitor the performance of open positions and provide insights into potential future profitability.
- **Impact**: Helps traders decide whether to hold or close current positions based on market performance and anticipated movements.

### Total Profit
This combines the realised and unrealised profits to give an overall picture of the strategy's effectiveness across all transactions.
- **Value**: `Total Profit`
- **Purpose**: To aggregate all earnings and potential earnings, providing a holistic view of profitability.
- **Impact**: Essential for strategic financial assessments, guiding long-term trading decisions and strategy optimisation.

### PNL (Profit and Loss) - **Related to dYdX Longs ONLY**
Shows the profit or loss for specific trading pairs as reported by the exchange, including the impact of funding rates. Resets to zero once positions are closed.
- **Value**: `PNL`
- **Purpose**: To reflect the performance of the current trading position, including all associated costs.
- **Impact**: Directly influences the trading account's balance, informing immediate trading decisions and strategy adjustments.

### UPNL (Unrealised PNL) - **Related to dYdX Longs ONLY**
Indicates the unrealised profit or loss on open positions as reported by the exchange, accounting for current market conditions.
- **Value**: `UPNL`
- **Purpose**: To provide real-time updates on the financial outcomes of open positions.
- **Impact**: Crucial for managing ongoing trades, allowing for prompt adjustments in response to market changes.

### Net Funding - **Related to dYdX Longs ONLY**
Represents the cost or income from holding a position overnight, calculated by the exchange based on the underlying market prices and funding rates.
- **Value**: `Net Funding`
- **Purpose**: To account for the financial impact of maintaining leveraged positions in a margin account.
- **Impact**: Affects the overall profitability of trades, with costs reducing net earnings and rebates adding to profits.

## Performance and Risk Metrics

### Sortino Ratio
The Sortino Ratio measures the risk-adjusted return by dividing excess returns against BlackRock Global CMA10Y (27.12%) by the downside deviation (standard deviation of returns below CMA10Y).
- **Value**: `Sortino Ratio`
- **Purpose**: To assess the performance of the trading strategy by focusing only on the downside risk, rather than total volatility.
- **Impact**: A higher Sortino Ratio indicates a favorable risk-to-reward profile, supporting more aggressive trading strategies. A low ratio suggests the need for improved risk management.

### ROTC (Return on Trading Capital)
Represents the percentage return based on the total capital employed for trading, comparing it against benchmarks like US Treasury yields and S&P 500 performance.
- **Value**: `ROTC`
- **Purpose**: To evaluate the efficiency of capital usage in generating returns from trading activities.
- **Impact**: High ROTC values demonstrate effective capital management and successful trading strategies, influencing future capital allocations and leverage decisions.

### Sharpe Ratio
Measures the performance of the strategy against a risk-free asset (BlackRock Global CMA10Y), adjusted for the risk (standard deviation of returns).
- **Value**: `Sharpe Ratio`
- **Purpose**: To quantify the additional return per unit of risk taken by the strategy, compared to a risk-free investment.
- **Impact**: Provides insights into how well the strategy compensates for the risk taken, guiding adjustments in risk tolerance and strategy scaling.

### Net Investment
Shows the actual amount invested or at risk, adjusted for both realised and unrealised profits or losses.
- **Value**: `Net Investment`
- **Purpose**: To monitor the total capital exposure of the trading strategy.
- **Impact**: Provides a basis for financial management and risk assessment, crucial for maintaining balance between exposure and profitability.

## Volume and Exposure Metrics

### ITV Ratio
Measures the ratio of investment to volume, assessing the risk or exposure related to unsold assets relative to total trading volume.
- **Value**: `ITV Ratio`
- **Purpose**: To evaluate the risk associated with the inventory of unsold assets.
- **Impact**: Helps in managing the exposure level to market volatility, guiding decisions on asset liquidation and risk reduction.

### % Profit Vol
This ratio illustrates the profitability of trading activities relative to the buy-side trading volume over a specific period, showing how much profit each unit of volume generates.
- **Value**: `% Profit Vol`
- **Purpose**: To measure trading efficiency and performance, providing insight into how effectively the trading volume is converted into profits.
- **Impact**: Influences operational adjustments and strategy optimisation, aiming to enhance profit margins and trading efficacy.

### Buy Side Volume
Indicates the total gross volume of buying trades, providing a measure of the buying activity and market influence of the strategy.
- **Value**: `Buy Side Volume`
- **Purpose**: To assess the aggressiveness and effectiveness of market entry strategies.
- **Impact**: Higher volumes suggest strong market presence and buying power, essential for influencing market trends and price movements.

### Sell Side Volume
Represents the total gross volume of selling trades, reflecting the strategy's ability to exit the market profitably.
- **Value**: `Sell Side Volume`
- **Purpose**: To evaluate the effectiveness of market exit strategies and profit-taking.
- **Impact**: Crucial for realising profits and managing market impact, with higher volumes indicating successful exits and market influence.

### PS Rate
This is an algorithmic determination of the feasibility to sell assets profitably below the break-even point.
- **Value**: `PS Rate`
- **Purpose**: To enable the implementation of flexible exit strategies, enhancing the ability to secure profits under less favorable market conditions.
- **Impact**: Provides strategic flexibility in price movements, allowing for partial sell executions to lock in profits or minimise losses.

### PS NPU (Profitable Units)
Calculates the amount of the asset that can be sold profitably below the unit cost, as determined by predefined algorithms.
- **Value**: `PS NPU`
- **Purpose**: To facilitate better inventory management and optimise profit realisation, even under adverse market conditions.
- **Impact**: Ensures effective capital utilisation by enabling the sale of assets at potentially profitable rates despite being below the cost price.

### PS Distance (Partial Sell Distance)
Measures the gap between the current asset price and the target price for initiating partial sells, expressed as a percentage.
- **Value**: `PS Distance`
- **Purpose**: To inform traders of the proximity to price targets necessary for partial sell executions.
- **Impact**: Aids in timely decision-making for profit-taking, optimising the timing of sells to maximise financial outcomes.

## Sidebar Signals and Operational Metrics

### BAG
Indicates if there is a sufficient quote balance available to make sell orders above the minimum volume trade size (MVTS).
- **Value**: `BAG`
- **Purpose**: To ensure that there is enough quote balance for executing sell orders.
- **Impact**: Prevents the strategy from entering positions that cannot be exited efficiently due to insufficient funds, ensuring liquidity and trade execution.

### SIG (Signal)
Represents the algorithm's method of gating orders, indicating whether the conditions are favorable for buying or selling.
- **Value**: `SIG`
- **Purpose**: To provide real-time trading signals based on the strategy's analysis and predefined conditions.
- **Impact**: Guides trading actions, indicating optimal times for entering or exiting the market, thereby maximising the strategy's effectiveness.

### DEBAG
A setting that enables the algorithm to sell all quote assets at the next sell signal opportunity where the balance is in profit.
- **Value**: `DEBAG`
- **Purpose**: To allow for total liquidation of positions at a profit, ensuring that all holdings can be sold during favorable market conditions.
- **Impact**: Enhances liquidity and capital realisation, securing profits and reducing exposure to market downturns.

### PS ACTIVE
Indicates if the partial sell function is active, allowing for the sale of profitable units below the unit cost.
- **Value**: `PS ACTIVE`
- **Purpose**: To activate the strategy's ability to execute partial sells under specific conditions.
- **Impact**: Provides greater control over inventory levels and profit taking, allowing for more granular management of trading positions.

### PS AMOUNT
Shows the amount of units that can be sold in a profitable partial sell.
- **Value**: `PS AMOUNT`
- **Purpose**: To quantify the number of units eligible for profitable sale below the cost price.
- **Impact**: Enables precise control over which portions of holdings are sold to maximise profit or minimise loss on each transaction.

### PS RATE
Reflects the current state of market prices relative to the rates required for profitable sells below unit cost.
- **Value**: `PS RATE`
- **Purpose**: To assess the feasibility of selling at current market prices under partial sell conditions.
- **Impact**: Critical for deciding when to execute trades that could optimise financial returns from sub-optimal market positions.

### SAFE MODE
Indicates whether Safe Mode is activated, meaning orders will only be placed if the price is below break-even.
- **Value**: `SAFE MODE`
- **Purpose**: To minimise potential losses by preventing buying at inflated prices.
- **Impact**: Safeguards the strategy against high-risk purchases, enhancing risk management by ensuring purchases are made only at favorable prices.

### TREND PROT (Trend Protection)
Shows if trend protection measures are active, ensuring buy orders are placed only when prices are above the SMA200 on the H4 chart.
- **Value**: `TREND PROT`
- **Purpose**: To align buying strategies with long-term market trends, ensuring entries are made in favorable conditions.
- **Impact**: Reduces the likelihood of entering during a downtrend, aligning trades with overall market momentum for improved profitability.

### TREND
Indicates the overall market trend on a macro scale based on the SMA200 on the H4 timeframe.
- **Value**: `TREND`
- **Purpose**: To provide a quick visual indicator of the general market direction, aiding in aligning trades with the broader market movements.
- **Impact**: Informs trading decisions by highlighting prevailing trends, which can dictate strategic entries and exits in the market.

### MKT ORDER (Market Order)
Signals if market orders have been selected as the preferred order type, ensuring trades are executed immediately at current market prices.
- **Value**: `MKT ORDER`
- **Purpose**: To guarantee that orders are filled without delay, avoiding missed opportunities.
- **Impact**: Ensures immediate trade execution at the cost of potentially higher fees and price slippage, balancing speed against cost.

### POST ONLY
Indicates if post-only orders are active, which are limit orders that are guaranteed to be placed as maker orders, avoiding taker fees.
- **Value**: `POST ONLY`
- **Purpose**: To maximise cost efficiency by ensuring trades are executed as maker orders, benefiting from lower fees.
- **Impact**: Reduces trading costs by avoiding taker fees, although it may result in delayed order execution.

### KILL ORDERS
Shows if the kill orders feature is active, which ensures that orders are only active during specific signal windows and are canceled otherwise.
- **Value**: `KILL ORDERS`
- **Purpose**: To manage open orders actively, ensuring that they do not remain in the market beyond their intended window.
- **Impact**: Enhances trade management by preventing unintended exposure and optimising the timing and conditions of order execution.

## Additional Sidebar Indicators (Buy Side)

### WT X UP (WaveForm Cross Up)
Indicates a high probability price reversal to the upside based on the WaveForm algorithm calculation.
- **Value**: `WT X UP`
- **Purpose**: To signal potential buying opportunities when the WaveForm indicators suggest a reversal from a downtrend to an uptrend.
- **Impact**: Aids traders in identifying optimal entry points for buying, enhancing the strategy's potential for capturing upward market movements.

### OOT BUY (Out of Trade Buy)
Represents the cooldown period for buying to avoid high-frequency trading errors.
- **Value**: `OOT BUY`
- **Purpose**: To manage the frequency of trades by enforcing a cooldown period after each buy order.
- **Impact**: Prevents overtrading and enhances strategic trade execution by allowing market conditions to stabilise after an entry.

### WT OS (WaveForm Over Sold)
Signals an oversold condition in the market, suggesting a potential upward reversal based on the WaveForm algorithm.
- **Value**: `WT OS`
- **Purpose**: To identify conditions where the market is potentially undervalued, offering a good entry point for buying.
- **Impact**: Enables traders to capitalise on market corrections by entering just before anticipated recoveries, potentially increasing profitability.

### RSI OS (RSI Over Sold)
Indicates when the market is oversold according to a custom RSI calculation, which includes several confluence values.
- **Value**: `RSI OS`
- **Purpose**: To provide a robust indicator of oversold conditions, suggesting that a price increase may be imminent.
- **Impact**: Assists in making informed buying decisions by pinpointing market bottoms, potentially maximising entry effectiveness.

### BELOW BEP (Below Break-Even Price)
Shows if the current market price is below the calculated break-even price, suggesting a less favorable time for selling.
- **Value**: `BELOW BEP`
- **Purpose**: To monitor market prices in relation to the break-even point, guiding decisions on whether it's a good time to sell.
- **Impact**: Prevents potential losses by discouraging sales when the market price is below the cost of acquisition.

### SUPPORT (Support Level)
Indicates whether the current price has broken above a critical support level, suggesting a potential buy trigger.
- **Value**: `SUPPORT`
- **Purpose**: To use Bollinger Bands or similar tools to identify strong support levels whose breach might indicate a bullish movement.
- **Impact**: Helps in timing entries by identifying prices that break above support levels, potentially indicating a stable or increasing market.

## Additional Sidebar Indicators (Sell Side)

### WT X DOWN (WaveForm Cross Down)
Signals a high probability of price reversal to the downside based on the WaveForm algorithm.
- **Value**: `WT X DOWN`
- **Purpose**: To alert traders to potential selling opportunities when the WaveForm indicators suggest a reversal from an uptrend to a downtrend.
- **Impact**: Aids in timing the market for optimal exits, enhancing profit-taking and risk reduction strategies.

### OOT SELL (Out of Trade Sell)
Represents the cooldown period for selling to manage the frequency of trades and avoid errors associated with high-frequency trading.
- **Value**: `OOT SELL`
- **Purpose**: To enforce a cooldown period after each sell order, allowing market conditions to stabilise before further action.
- **Impact**: Enhances strategic trade execution by preventing overtrading and ensuring that sales are made under favorable conditions.

### WT OB (WaveForm Over Bought)
Indicates an overbought condition in the market, suggesting a potential downward reversal based on the WaveForm algorithm.
- **Value**: `WT OB`
- **Purpose**: To identify conditions where the market is potentially overvalued, offering a good exit point for selling.
- **Impact**: Enables traders to capitalise on market peaks by exiting before anticipated declines, potentially maximising profitability.

### RSI OB (RSI Over Bought)
Signals when the market is overbought according to a custom RSI calculation, which includes several confluence values.
- **Value**: `RSI OB`
- **Purpose**: To provide a robust indicator of overbought conditions, suggesting that a price decrease may be imminent.
- **Impact**: Assists in making informed selling decisions by pinpointing market tops, potentially maximising exit effectiveness.

### ABOVE BEP (Above Break-Even Price)
Shows if the current market price is above the calculated break-even price, indicating a favorable time for selling.
- **Value**: `ABOVE BEP`
- **Purpose**: To monitor market prices in relation to the break-even point, guiding decisions on the optimal time to sell.
- **Impact**: Encourages profit-taking by identifying when the market price exceeds the cost of acquisition, ensuring profitable exits.

### RESISTANCE (Resistance Level)
Indicates whether the current price has broken above a critical resistance level, suggesting a potential sell trigger.
- **Value**: `RESISTANCE`
- **Purpose**: To use Bollinger Bands or similar tools to identify strong resistance levels whose breach might indicate a bearish movement.
- **Impact**: Helps in timing exits by identifying prices that break above resistance levels, potentially indicating a peaking market.

## Operational Metrics

### Refresh Speed
Measures the total cycle time, including exchange delays and other transient conditions.
- **Value**: `Refresh Speed`
- **Purpose**: To provide information on the responsiveness of the trading system and its ability to process data and execute trades promptly.
- **Impact**: Critical for understanding the system’s efficiency, affecting decision-making speed and the ability to capitalise on market opportunities.

### Code Proc Time
Indicates the time taken to process the core algorithm code.
- **Value**: `Code Proc Time`
- **Purpose**: To measure the processing efficiency of the trading algorithm, highlighting the speed at which the system can analyse and respond to market data.
- **Impact**: Influences the overall performance of the trading strategy, with faster processing times enabling more timely reactions to market changes.

### Last API Call
Records the last time the API was called, providing a timestamp of the most recent interaction with the trading platform.
- **Value**: `Last API Call`
- **Purpose**: To track the frequency and recency of data requests and updates, ensuring that the trading strategy is operating with the most current market information.
- **Impact**: Ensures that the trading decisions are based on the latest available data, enhancing the accuracy and relevance of trade executions.

## Conclusion

This comprehensive documentation covers all metrics and indicators used in the Quanta exoTrader strategy's sidebar, providing a detailed understanding of each component's role and impact. By utilising this information, traders can optimise their strategies for better performance and risk management, leveraging insights to make informed decisions in a dynamic trading environment.

