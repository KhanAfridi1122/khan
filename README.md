# khan
codex ai 
//@version=6
indicator("Advanced RSI: Divergence + MTF", shorttitle="Adv RSI", max_lines_count=200, max_labels_count=200)

// ── Inputs ─────────────────────────────────────────
src       = input.source(close, "Source")
len       = input.int(14, "RSI length", minval=2)
maLen     = input.int(9, "Signal EMA length", minval=1)
obLevel   = input.int(70, "Overbought", minval=50, maxval=100)
osLevel   = input.int(30, "Oversold", minval=0, maxval=50)

useHtf    = input.bool(true, "Filter signals by higher timeframe", group="Trend filter")
htf       = input.timeframe("240", "Higher timeframe", group="Trend filter")

showDiv   = input.bool(true, "Show divergences", group="Divergence")
showHid   = input.bool(false, "Show hidden divergences", group="Divergence")
pivL      = input.int(5, "Pivot bars left", minval=1, group="Divergence")
pivR      = input.int(5, "Pivot bars right", minval=1, group="Divergence")
minGap    = input.int(5, "Min bars between pivots", minval=1, group="Divergence")
maxGap    = input.int(60, "Max bars between pivots", minval=2, group="Divergence")

// ── Calculations ───────────────────────────────────
rsi    = ta.rsi(src, len)
signal = ta.ema(rsi, maLen)
// Uses the last CLOSED higher-timeframe bar, so it does not repaint
htfRsi = request.security(syminfo.tickerid, htf, ta.rsi(src, len)[1], lookahead=barmerge.lookahead_on)

// ── Signals ────────────────────────────────────────
crossUp   = ta.crossover(rsi, osLevel)
crossDown = ta.crossunder(rsi, obLevel)
buy  = crossUp and barstate.isconfirmed and (not useHtf or htfRsi > 50)
sell = crossDown and barstate.isconfirmed and (not useHtf or htfRsi < 50)

// ── Plots ──────────────────────────────────────────
obLine = hline(obLevel, "Overbought", color=color.red)
hline(50, "Midline", color=color.gray, linestyle=hline.style_dotted)
osLine = hline(osLevel, "Oversold", color=color.green)
fill(obLine, osLine, color=color.new(color.purple, 92), title="Zone")

rsiColor = rsi >= obLevel ? color.red : rsi <= osLevel ? color.green : color.purple
plot(rsi, "RSI", color=rsiColor, linewidth=2)
plot(signal, "Signal", color=color.orange)
plot(useHtf ? htfRsi : na, "HTF RSI", color=color.new(color.blue, 40))

plotshape(buy ? osLevel : na, "Buy", shape.triangleup, location.absolute, color.green, size=size.tiny)
plotshape(sell ? obLevel : na, "Sell", shape.triangledown, location.absolute, color.red, size=size.tiny)

// ── Divergences ────────────────────────────────────
drawDiv(int x1, float y1, int x2, float y2, color c, string txt, string style) =>
    line.new(x1, y1, x2, y2, color=c, width=2)
    label.new(x2, y2, txt, style=style, color=c, textcolor=color.white, size=size.tiny)

pl = ta.pivotlow(rsi, pivL, pivR)
ph = ta.pivothigh(rsi, pivL, pivR)

bool bullDiv = false
bool bearDiv = false
bool hidBull = false
bool hidBear = false

var float lowRsi    = na
var float lowPrice  = na
var int   lowBar    = na
var float highRsi   = na
var float highPrice = na
var int   highBar   = na

if not na(pl) and barstate.isconfirmed
    x = bar_index - pivR
    price = low[pivR]
    if not na(lowBar) and x - lowBar >= minGap and x - lowBar <= maxGap
        bullDiv := price < lowPrice and pl > lowRsi
        hidBull := price > lowPrice and pl < lowRsi
        if showDiv and bullDiv
            drawDiv(lowBar, lowRsi, x, pl, color.green, "Bull", label.style_label_up)
        if showHid and hidBull
            drawDiv(lowBar, lowRsi, x, pl, color.teal, "H Bull", label.style_label_up)
    lowRsi := pl
    lowPrice := price
    lowBar := x

if not na(ph) and barstate.isconfirmed
    x = bar_index - pivR
    price = high[pivR]
    if not na(highBar) and x - highBar >= minGap and x - highBar <= maxGap
        bearDiv := price > highPrice and ph < highRsi
        hidBear := price < highPrice and ph > highRsi
        if showDiv and bearDiv
            drawDiv(highBar, highRsi, x, ph, color.red, "Bear", label.style_label_down)
        if showHid and hidBear
            drawDiv(highBar, highRsi, x, ph, color.maroon, "H Bear", label.style_label_down)
    highRsi := ph
    highPrice := price
    highBar := x

// ── Alerts ─────────────────────────────────────────
alertcondition(buy, "RSI Buy", "RSI buy signal on {{ticker}}")
alertcondition(sell, "RSI Sell", "RSI sell signal on {{ticker}}")
alertcondition(bullDiv, "Bullish divergence", "Bullish divergence on {{ticker}}")
alertcondition(bearDiv, "Bearish divergence", "Bearish divergence on {{ticker}}")
alertcondition(hidBull, "Hidden bullish divergence", "Hidden bullish divergence on {{ticker}}")
alertcondition(hidBear, "Hidden bearish divergence", "Hidden bearish divergence on {{ticker}}")