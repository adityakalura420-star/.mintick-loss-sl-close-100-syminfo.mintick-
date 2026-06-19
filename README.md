# .mintick-loss-sl-close-100-syminfo.mintick-
//@version=5 strategy("50 EMA Strategy 1H Backtest", overlay=true, initial_capital=1000, commission_type=strategy.commission.percent, commission_value=0.1)  // EMA 50 ema50 = ta.ema(close, 50)  // Plot EMA plot(ema50, title="EMA 50", linewidth=2)  // Buy Condition longCondition = ta.crossover(close, ema50)  // Sell Condition shortCondition 
