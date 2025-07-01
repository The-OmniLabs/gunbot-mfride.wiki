# MFRider Strategy API Documentation

## Overview
MFRider is a sophisticated momentum-based trading strategy designed for spot trading that combines trend-following principles with dynamic Dollar-Cost Averaging (DCA). The strategy rides market waves with precision through intelligent entry/exit mechanisms and adaptive risk management.

**Strategy Type:** Spot Trading  
**License Compatibility:** All Gunbot licenses  
**Buy Method:** Custom  
**Sell Method:** Custom  

---

## API Endpoints & Parameters

### 1. Pair Configuration

#### `PAIR_NAME`
- **Type:** String
- **Default:** `"USDT-BTC"`
- **Description:** Defines the trading pair using Gunbot's standardized format
- **Performance Impact:** 
  - Determines which market the strategy operates on
  - Different pairs have varying volatility and liquidity characteristics
  - Higher volatility pairs may trigger more DCA orders
- **Usage:** Set to your desired trading pair (e.g., "USDT-ETH", "USDT-ADA")

---

## 2. Core Trading Configuration

### `TRADE_MODE`
- **Type:** Select (auto, normal, safe)
- **Default:** `"auto"`
- **Description:** Controls the overall trading approach and risk level
- **Performance Impact:**
  - **auto:** Dynamically selects best method based on market conditions - highest adaptability
  - **normal:** Standard trading approach - balanced risk/reward
  - **safe:** Conservative approach - lower risk but potentially lower returns
- **Recommendation:** Use "auto" for most scenarios unless you need specific risk control

### `MF_TRADING_LIMIT`
- **Type:** String (Numeric)
- **Default:** `"5"`
- **Description:** Minimum base amount allocated per individual trade
- **Performance Impact:**
  - **Lower values:** More frequent smaller trades, better for ranging markets
  - **Higher values:** Fewer but larger trades, better for trending markets
  - Must comply with exchange minimum order requirements
- **Critical:** Ensure this value meets your exchange's minimum order size

### `MF_CAPITAL`
- **Type:** String (Numeric)
- **Default:** `"500"`
- **Description:** Total capital allocated for the entire trading cycle
- **Performance Impact:**
  - **Recommended ratio:** 100x Trading Limit (e.g., if Trading Limit = 5, Capital = 500)
  - **Higher capital:** Allows more DCA orders and better position averaging
  - **Lower capital:** Limits DCA capacity, may exit positions prematurely
- **Critical:** This determines your maximum exposure per trading pair

### `MIN_VOLUME_TO_SELL`
- **Type:** String (Numeric)
- **Default:** `"1"`
- **Description:** Minimum volume required to execute a sell order
- **Performance Impact:**
  - Prevents dust trades that may not be profitable after fees
  - Higher values may delay exits on partial positions
  - Should align with exchange minimum sell requirements

### `MF_COMPOUND_RATIO`
- **Type:** Range (0-1)
- **Default:** `0`
- **Description:** Percentage of realized profits to reinvest back into trading capital
- **Performance Impact:**
  - **0:** No compounding - maintains fixed capital
  - **0.5:** Reinvests 50% of profits - moderate growth
  - **1:** Reinvests all profits - maximum growth but higher risk exposure
- **Risk:** Higher ratios increase position sizes over time

### `MF_COMPOUND_CAPITAL_SINCE`
- **Type:** String (Epoch timestamp in ms)
- **Default:** `"648687600000"`
- **Description:** Starting point for profit compounding calculations
- **Performance Impact:**
  - Only profits after this timestamp are considered for compounding
  - Allows excluding previous losses from compound calculations
  - Set to strategy start date for accurate compounding

### `MF_COMPOUND_TL`
- **Type:** Boolean
- **Default:** `false`
- **Description:** Whether to also compound the trading limit based on profits
- **Performance Impact:**
  - **true:** Increases minimum trade sizes as profits accumulate
  - **false:** Maintains consistent trade sizes regardless of profits
  - Can significantly impact position sizing over time

---

## 3. Timeframe Configuration

### `PERIOD` (Short Timeframe)
- **Type:** Select (1, 5, 15, 30, 60, 240 minutes)
- **Default:** `5`
- **Description:** Primary timeframe for trade signals and market analysis
- **Performance Impact:**
  - **1-5 minutes:** Very reactive, more trades, higher fees, good for scalping
  - **15-30 minutes:** Balanced approach, filters out noise
  - **60-240 minutes:** Slower reaction, fewer trades, better for trending markets
- **Recommendation:** 5-15 minutes for most scenarios

### `PERIOD_MEDIUM` (Medium Timeframe)
- **Type:** Select (1, 5, 15, 30, 60, 240 minutes)
- **Default:** `240`
- **Description:** Secondary timeframe for trend confirmation
- **Performance Impact:**
  - Should be higher than PERIOD for proper trend filtering
  - Helps avoid false signals from short-term noise
  - Influences medium-term trend detection

### `PERIOD_LONG` (Long Timeframe)
- **Type:** Select (60, 240, 360, 720, 1440 minutes)
- **Default:** `240`
- **Description:** Long-term timeframe for overall trend direction
- **Performance Impact:**
  - Determines overall market bias (bullish/bearish)
  - Affects entry timing and position sizing
  - Longer timeframes provide more stable trend signals

---

## 4. Profit & Loss Management

### `AUTO_GAIN`
- **Type:** Boolean
- **Default:** `true`
- **Description:** Automatically calculates profit targets based on market conditions
- **Performance Impact:**
  - **true:** Dynamic profit targets adapt to volatility - generally more profitable
  - **false:** Uses fixed GAIN percentage - more predictable but less adaptive
- **Recommendation:** Keep enabled for optimal performance

### `MIN_AUTO_PROFIT`
- **Type:** Range (0.1-10%)
- **Default:** `0.3`
- **Description:** Minimum profit percentage when using auto gain
- **Performance Impact:**
  - **Lower values:** More frequent but smaller profits
  - **Higher values:** Less frequent but larger profits
  - Acts as a safety net to ensure minimum profitability

### `MIN_AUTO_PARTIAL_PROFIT`
- **Type:** Range (0.1-10%)
- **Default:** `0.3`
- **Description:** Minimum profit for partial position exits
- **Performance Impact:**
  - Controls when partial sells can occur
  - Lower values allow earlier profit taking
  - Higher values wait for more significant profits

### `PROFIT_QUOTIENT`
- **Type:** Range (1-10)
- **Default:** `2`
- **Description:** Multiplier applied to auto-calculated profit targets
- **Performance Impact:**
  - **1:** Conservative profit targets - more frequent exits
  - **2-3:** Balanced approach - moderate profit targets
  - **>3:** Aggressive targets - higher profits but fewer exits
- **Risk:** Higher values may result in missed profit opportunities

### `PARTIAL_PROFIT_QUOTIENT`
- **Type:** Range (1-10)
- **Default:** `2`
- **Description:** Multiplier for partial profit targets
- **Performance Impact:**
  - Controls how much profit is required before partial selling
  - Higher values keep larger positions longer
  - Lower values take profits more conservatively

### `GAIN`
- **Type:** Range (1-10%)
- **Default:** `2`
- **Description:** Manual profit target when AUTO_GAIN is disabled
- **Performance Impact:**
  - Fixed profit target for all trades
  - **1-2%:** Conservative, frequent exits
  - **3-5%:** Moderate risk/reward
  - **>5%:** Aggressive, fewer but larger profits

### `ENABLE_TRAILING`
- **Type:** Boolean
- **Default:** `true`
- **Description:** Activates trailing stop functionality
- **Performance Impact:**
  - **true:** Maximizes profits by following price higher
  - **false:** Exits at fixed profit targets
- **Recommendation:** Keep enabled for better profit capture

### `TRAILING_SPREAD`
- **Type:** Range (1-10%)
- **Default:** `1`
- **Description:** Distance trailing stop maintains from peak price
- **Performance Impact:**
  - **<1%:** Tight trailing, frequent exits, captures quick profits
  - **1-2%:** Balanced approach, good for most markets
  - **>2%:** Loose trailing, allows larger moves but risks more pullback

### `RIDE_PROFIT_WAVE`
- **Type:** Boolean
- **Default:** `true`
- **Description:** Continues holding profitable positions beyond initial targets
- **Performance Impact:**
  - **true:** Maximizes profits during strong trends
  - **false:** Exits at predetermined levels
- **Recommendation:** Enable for trending markets, disable for ranging markets

### `ENABLE_STOP_LOSS`
- **Type:** Boolean
- **Default:** `false`
- **Description:** Activates stop-loss functionality
- **Performance Impact:**
  - **true:** Limits losses but may exit positions prematurely
  - **false:** Relies on DCA to average down losing positions
- **Risk:** Disabling removes a key risk management tool

### `STOP_LOSS_PERCENTAGE`
- **Type:** Range (0.1-20%)
- **Default:** `2`
- **Description:** Loss percentage at which stop-loss triggers
- **Performance Impact:**
  - **<2%:** Tight stop-loss, fewer large losses but more frequent small losses
  - **2-5%:** Balanced risk management
  - **>5%:** Loose stop-loss, allows more drawdown

### `STOP_LOSS_THRESHOLD`
- **Type:** Range (1-100%)
- **Default:** `50`
- **Description:** Capital usage percentage at which stop-loss becomes active
- **Performance Impact:**
  - **<50%:** Stop-loss active on smaller positions
  - **50-75%:** Moderate risk management
  - **>75%:** Only protects heavily invested positions

---

## 5. Execution & Automation

### `BUY_ENABLED`
- **Type:** Boolean
- **Default:** `true`
- **Description:** Controls whether strategy can place buy orders
- **Performance Impact:**
  - **false:** Only manages existing positions - useful for exit-only mode
  - **true:** Full strategy functionality

### `SELL_ENABLED`
- **Type:** Boolean
- **Default:** `true`
- **Description:** Controls whether strategy can place sell orders
- **Performance Impact:**
  - **false:** Accumulates positions without selling - high risk
  - **true:** Normal profit-taking behavior

### `STOP_AFTER_SELL`
- **Type:** Boolean
- **Default:** `false`
- **Description:** Pauses trading after completing a sell order
- **Performance Impact:**
  - **true:** Prevents immediate re-entry, good for manual review
  - **false:** Continuous automated trading

### `FIRST_TRADE_MULTIPLIER`
- **Type:** Boolean
- **Default:** `false`
- **Description:** Allows dynamic sizing of initial trade based on market conditions
- **Performance Impact:**
  - **true:** Optimizes entry size for market conditions
  - **false:** Uses fixed trading limit for all entries

### `ENABLE_DCA_MULTIPLIER`
- **Type:** Boolean
- **Default:** `false`
- **Description:** Enables dynamic adjustment of DCA order sizes
- **Performance Impact:**
  - **true:** Larger DCA orders in favorable conditions
  - **false:** Consistent DCA sizing

### `MAX_DCA_MULTIPLIER`
- **Type:** Range (1-10)
- **Default:** `3`
- **Description:** Maximum multiplier for DCA orders
- **Performance Impact:**
  - **1:** No size increase in DCA orders
  - **2-3:** Moderate scaling of DCA orders
  - **>3:** Aggressive DCA scaling - higher risk/reward

### `DCA_QUOTIENT`
- **Type:** Range (1-20)
- **Default:** `3`
- **Description:** Maximum consecutive buy orders allowed in a price region
- **Performance Impact:**
  - **1-3:** Conservative DCA, limited position building
  - **4-8:** Moderate DCA, balanced approach
  - **>8:** Aggressive DCA, significant position building

### `TRADE_SUPPORTS`
- **Type:** Range (0-1)
- **Default:** `0`
- **Description:** Probability of placing limit orders at support levels
- **Performance Impact:**
  - **0:** No support trading
  - **0.25-0.5:** Moderate support trading
  - **>0.5:** Aggressive support trading

### `BATTLEGROUND_DCA_QUOTIENT`
- **Type:** Range (1-20)
- **Default:** `5`
- **Description:** DCA limit for trades below the battleground level
- **Performance Impact:**
  - Lower values: More conservative in deep drawdowns
  - Higher values: More aggressive position building in oversold conditions

### `ENFORCE_DCA_MIN_STEP`
- **Type:** Boolean
- **Default:** `false`
- **Description:** Enforces minimum price distance between DCA orders
- **Performance Impact:**
  - **true:** Prevents clustering of DCA orders
  - **false:** Allows DCA orders at any price level

### `ENFORCE_DCA_MIN_STEP_QUOTIENT`
- **Type:** Range (1-20)
- **Default:** `3`
- **Description:** Multiplier determining minimum DCA step size
- **Performance Impact:**
  - Higher values: Larger gaps between DCA orders
  - Lower values: Smaller gaps, more frequent DCA

### `DCA_MODE`
- **Type:** Select (decline)
- **Default:** `"decline"`
- **Description:** Method for determining DCA execution timing
- **Performance Impact:**
  - **decline:** Executes DCA on price declines from previous buy level

### `SMOOTH_FACTOR`
- **Type:** Range (1-10)
- **Default:** `3`
- **Description:** Smoothing factor for DCA calculations
- **Performance Impact:**
  - **1-2:** More reactive DCA
  - **3-5:** Balanced smoothing
  - **>5:** Heavily smoothed, less reactive

---

## 6. Technical Indicators

### `OVERSOLD_TYPE`
- **Type:** Select (mfi, rsi)
- **Default:** `"mfi"`
- **Description:** Primary indicator for oversold condition detection
- **Performance Impact:**
  - **mfi:** Money Flow Index - considers volume, better for trending markets
  - **rsi:** Relative Strength Index - price-based, better for ranging markets

### `RSI_BUY_LEVEL`
- **Type:** Range (1-100)
- **Default:** `30`
- **Description:** RSI threshold below which buying is considered
- **Performance Impact:**
  - **<30:** More selective buying, fewer entries
  - **30-40:** Balanced approach
  - **>40:** More aggressive buying, more entries

### `RSI_SELL_LEVEL`
- **Type:** Range (1-100)
- **Default:** `70`
- **Description:** RSI threshold above which selling is considered
- **Performance Impact:**
  - **<70:** Earlier profit taking
  - **70-80:** Balanced selling
  - **>80:** Later profit taking, higher targets

### `MFI_BUY_LEVEL` / `MFI_SELL_LEVEL`
- **Type:** Range (1-100)
- **Default:** `30` / `70`
- **Description:** Money Flow Index thresholds for buy/sell signals
- **Performance Impact:** Similar to RSI but incorporates volume data

### `ADX_THRESHOLD`
- **Type:** Range (1-100)
- **Default:** `25`
- **Description:** Minimum ADX level for trend strength confirmation
- **Performance Impact:**
  - **<20:** Allows trading in weak trends
  - **20-30:** Moderate trend filtering
  - **>30:** Only trades in strong trends

### `STOCHRSI_BUY_LEVEL` / `STOCHRSI_SELL_LEVEL`
- **Type:** Range (0-1)
- **Default:** `0.2` / `0.7`
- **Description:** Stochastic RSI thresholds for momentum signals
- **Performance Impact:**
  - More sensitive than regular RSI
  - Lower buy level = more selective entries
  - Higher sell level = later exits

### `OVERSOLD_BULLISH_BUY_LEVEL`
- **Type:** Range (1-100)
- **Default:** `50`
- **Description:** Modified buy level during bullish momentum
- **Performance Impact:**
  - Allows buying at higher levels during strong uptrends
  - Prevents missing opportunities in trending markets

### `STOCHRSI_BULLISH_LEVEL`
- **Type:** Range (0-1)
- **Default:** `0.5`
- **Description:** StochRSI buy level during bullish conditions
- **Performance Impact:**
  - Higher threshold for momentum trading
  - Adapts to different market conditions

---

## 7. Advanced Strategy Behaviors

### `BASE_DCA_PERCENT`
- **Type:** Range (0.05-5%)
- **Default:** `0.5`
- **Description:** Minimum price decline required to trigger DCA
- **Performance Impact:**
  - **<0.5%:** Very frequent DCA, good for ranging markets
  - **0.5-1%:** Balanced DCA frequency
  - **>1%:** Less frequent DCA, waits for bigger dips

### `SR` (Soft Reduction)
- **Type:** Range (1-100%)
- **Default:** `50`
- **Description:** Target capital usage percentage for position management
- **Performance Impact:**
  - **<50%:** Conservative position sizing
  - **50-75%:** Moderate position sizing
  - **>75%:** Aggressive position sizing

### `MS` (Momentum Sell)
- **Type:** Range (1-100%)
- **Default:** `100`
- **Description:** Capital usage threshold for momentum-based selling
- **Performance Impact:**
  - Lower values trigger momentum sells earlier
  - Higher values allow larger positions before momentum selling

### `SCALPING_RATIO`
- **Type:** Range (0-100%)
- **Default:** `100`
- **Description:** Maximum capital for upper region trading
- **Performance Impact:**
  - **<50%:** Conservative scalping approach
  - **50-100%:** Balanced to aggressive scalping

### `SCALPING_SELL_AMOUNT`
- **Type:** Range (0.1-1)
- **Default:** `0.25`
- **Description:** Portion of profitable positions to sell for scalping
- **Performance Impact:**
  - **0.1-0.3:** Conservative profit taking
  - **0.4-0.7:** Moderate profit taking
  - **>0.7:** Aggressive profit taking

### `SCALPING_UPPER_SELL_AMOUNT`
- **Type:** Range (0.1-1)
- **Default:** `0.75`
- **Description:** Sell percentage for upper region scalping
- **Performance Impact:**
  - Higher values realize profits more quickly
  - Lower values hold positions longer for larger gains

### `TRADING_DURATION`
- **Type:** String (Hours)
- **Default:** `"168"`
- **Description:** Maximum time to hold positions before forced exit
- **Performance Impact:**
  - **<72 hours:** Quick turnover, good for active markets
  - **72-168 hours:** Balanced holding period
  - **>168 hours:** Long-term holding, fewer trades

### `PARTIAL_SELL_TYPE`
- **Type:** Select (trail, decline, limit, auto)
- **Default:** `"auto"`
- **Description:** Method for executing partial sells
- **Performance Impact:**
  - **trail:** Follows price higher, maximizes profits
  - **decline:** Sells on pullbacks, locks in gains
  - **limit:** Predetermined levels, predictable exits
  - **auto:** Dynamic selection based on market conditions

### `MAGIC_COOLDOWN`
- **Type:** Boolean
- **Default:** `false`
- **Description:** Automatically adjusts trading frequency based on market conditions
- **Performance Impact:**
  - **true:** Reduces overtrading in choppy markets
  - **false:** Maintains consistent trading frequency

### `STRICT_ENTRY`
- **Type:** Boolean
- **Default:** `false`
- **Description:** Enforces stricter criteria for trade entries
- **Performance Impact:**
  - **true:** Fewer but higher quality entries
  - **false:** More frequent entries

### `STRICT_DCA`
- **Type:** Boolean
- **Default:** `false`
- **Description:** Enforces stricter conditions for DCA execution
- **Performance Impact:**
  - **true:** More selective DCA, better entry quality
  - **false:** More frequent DCA, better averaging

### `IGNORE_TRADES_BEFORE`
- **Type:** String (Epoch timestamp)
- **Default:** `"0"`
- **Description:** Excludes trade history before specified time
- **Performance Impact:**
  - Useful for strategy resets or excluding poor performance periods
  - Affects compounding and performance calculations

---

## Performance Optimization Guidelines

### Conservative Setup (Lower Risk)
- `MF_COMPOUND_RATIO`: 0-0.3
- `GAIN`: 1-2%
- `TRAILING_SPREAD`: 0.5-1%
- `DCA_QUOTIENT`: 1-3
- `STRICT_ENTRY`: true
- `STRICT_DCA`: true

### Balanced Setup (Moderate Risk)
- `MF_COMPOUND_RATIO`: 0.3-0.6
- `GAIN`: 2-3%
- `TRAILING_SPREAD`: 1-2%
- `DCA_QUOTIENT`: 3-6
- `AUTO_GAIN`: true
- `MAGIC_COOLDOWN`: true

### Aggressive Setup (Higher Risk)
- `MF_COMPOUND_RATIO`: 0.6-1.0
- `GAIN`: 3-5%
- `TRAILING_SPREAD`: 2-3%
- `DCA_QUOTIENT`: 6-10
- `ENABLE_DCA_MULTIPLIER`: true
- `MAX_DCA_MULTIPLIER`: 3-5

---

## Risk Warnings

1. **Capital Management**: Never allocate more than you can afford to lose
2. **DCA Limits**: High DCA quotients can lead to significant drawdowns
3. **Compounding**: Aggressive compounding increases position sizes over time
4. **Stop Loss**: Consider enabling stop-loss in volatile markets
5. **Backtesting**: Test parameters on historical data before live trading

---

## Support & Resources

- **Documentation**: [GitHub Wiki](https://github.com/The-OmniLabs/gunbot-mfride/wiki/MFRider-Documentation)
- **Community**: [Telegram Group](https://t.me/+YCyWte0IGKszY2M0)
- **Updates**: [Telegram Channel](https://t.me/tradewithmfanya)

---

*This documentation is for MFRider v1.0+. Parameters and behavior may vary with different versions.*