# BackTestingHeatMap - Product Requirements Document

**Author:** Gat
**Date:** 2025-11-15
**Version:** 1.0

---

## Executive Summary

BackTestingHeatMap is a personal order book heatmap visualization tool for futures trading. It connects to Tradovate's Level 2 market data to display live order flow through an intuitive heatmap interface with prominent liquidity level indicators. The tool runs on a dedicated monitor for visual reference while trading on a separate device - a pure visualization tool with no trade execution capabilities.

### What Makes This Special

The horizontal liquidity lines (yellow/orange/red) that instantly highlight significant resting orders. These lines are THE feature - they make spotting critical price levels instantaneous during live trading. Everything else in the tool exists to make these lines visible, trustworthy, and actionable.

---

## Project Classification

**Technical Type:** Desktop Web Application
**Domain:** Financial Trading / Order Flow Analysis
**Complexity:** Medium-High

Greenfield, performance-critical real-time visualization tool. No trade execution - pure visual reference for second monitor setup.

---

## Success Criteria

Success means the tool becomes an essential part of your daily trading workflow:

1. **Instant liquidity visibility** - Yellow/orange/red lines are clearly visible and accurate during live trading, allowing immediate identification of significant order levels
2. **Data trust** - Connection status is always clear with no ambiguity about whether data is live or stale
3. **Performance meets trading needs** - Updates are fast enough (<100ms latency) that the tool never lags behind market action
4. **Universal contract support** - Auto-detect thresholds enable switching between ES, NQ, or any futures contract without manual reconfiguration
5. **Daily usage** - The tool runs on your second monitor during every trading session

**Ultimate Success Metric:** You make better trading decisions because you can see order flow patterns that were previously invisible or cost-prohibitive to access.

---

## Product Scope

### MVP - Minimum Viable Product

**Phase 0 - Core Visualization:**

1. **Candlestick Price Chart**
   - TradingView-style interaction (click and drag to pan, scroll wheel to zoom)
   - Crosshair showing price level
   - Clean display with grid lines and price axis
   - Dark theme with green/red coloring
   - 12-hour time format (no military time)

2. **Live Order Book Heatmap**
   - Blue intensity zones showing order book depth over time
   - Fixed time window (always shows recent order flow)
   - Independent from chart zoom (safety feature to prevent misreading old data)

3. **Horizontal Liquidity Lines** (THE KEY FEATURE)
   - Yellow = medium liquidity pools
   - Orange = bigger liquidity pools
   - Red = huge liquidity walls
   - Auto-detect thresholds based on ticker's average volume (2x = yellow, 5x = orange, 10x = red)
   - Dynamically adapt as market conditions change

4. **Connection Status & Data Trust**
   - Green dot = live data streaming
   - Red dot = connection lost or stale data
   - 20% black overlay on entire heatmap when data is stale (subtle but unmissable)

5. **Ticker Management**
   - Search bar at top for switching instruments
   - Works with any Tradovate futures contract

6. **Timeframe Selector**
   - Options: 1m, 2m, 3m, 4m, 5m, 15m, 30m, 1h, 4h, 1d
   - Controls candlestick timeframe

7. **Tradovate Integration**
   - WebSocket connection to Level 2 market data
   - Handles reconnection with exponential backoff
   - Session management

### Growth Features (Post-MVP)

**Phase 1 Enhancements:**

- Favorites/watchlist panel on right side (click to instantly switch tickers)
- Hex code color customization for heatmap
- Color intensity adjustment slider
- Volume bars display below chart
- Volume profile histogram on right side
- Adjustable heatmap time window (research-based defaults)
- Price level granularity settings (research-based recommendations)

**Phase 2+ Advanced Features:**

- Volume dots overlay on candlesticks
- CVD (Cumulative Volume Delta) indicator
- Volume imbalance indicator
- Additional order flow indicators

### Vision (Future)

**ICT Strategy Backtesting Engine** (Separate Major Project):

- Code strategies using ICT concepts (order blocks, fair value gaps, liquidity raids)
- Run across historical Level 2 data with configurable date ranges
- Performance dashboard showing win rate, profit/loss, max drawdown
- Full execution simulation with slippage, fills, position sizing
- Visual replay mode showing WHERE in the order flow strategy entries/exits occurred
- Integration with live tool for seamless workflow (backtest → live trade)

**Note:** This is a transformative separate product. Most backtesting tools only use OHLC data, not Level 2 depth. ICT strategy testing with order flow data would be genuinely unique in the market.

---

## Functional Requirements

### Market Data & Connection

- **FR1:** System connects to Tradovate Level 2 market data via WebSocket
- **FR2:** System maintains persistent connection with automatic reconnection on failure
- **FR3:** System displays real-time connection status (connected/disconnected)
- **FR4:** System visually indicates when displayed data is stale or outdated
- **FR5:** System handles Tradovate authentication and session management

### Price Chart Visualization

- **FR6:** Users can view candlestick price chart for selected instrument
- **FR7:** Users can pan through historical price data by dragging
- **FR8:** Users can zoom in/out to see more or fewer candles
- **FR9:** Users can see crosshair with exact price level at mouse position
- **FR10:** Users can select candlestick timeframe from predefined options (1m, 2m, 3m, 4m, 5m, 15m, 30m, 1h, 4h, 1d)
- **FR11:** Chart displays grid lines and clear price axis
- **FR12:** Chart uses dark theme with green (up) and red (down) color scheme
- **FR13:** Chart displays time axis in 12-hour format

### Order Book Heatmap

- **FR14:** Users can view live order book depth as a heatmap visualization
- **FR15:** Heatmap displays order volume intensity using blue color gradients
- **FR16:** Heatmap shows order book depth over a fixed time window
- **FR17:** Heatmap time window is independent from chart zoom level
- **FR18:** Heatmap updates in real-time as Level 2 data changes

### Liquidity Detection & Display

- **FR19:** System automatically detects significant liquidity levels in the order book
- **FR20:** System displays liquidity levels as horizontal colored lines on the heatmap
- **FR21:** System uses yellow color for medium liquidity pools
- **FR22:** System uses orange color for bigger liquidity pools
- **FR23:** System uses red color for huge liquidity walls
- **FR24:** System dynamically calculates liquidity thresholds based on ticker's average volume
- **FR25:** System updates threshold calculations as market conditions change
- **FR26:** Liquidity detection adapts automatically when switching between different instruments

### Instrument Selection

- **FR27:** Users can search for and select any Tradovate futures instrument
- **FR28:** System displays search interface for instrument selection
- **FR29:** System switches all visualizations when new instrument is selected
- **FR30:** System maintains independent data streams for each instrument

### User Interaction & Controls

- **FR31:** Users can interact with chart and heatmap using mouse (click, drag, scroll)
- **FR32:** Users can see visual feedback for all interactive elements
- **FR33:** System provides responsive UI that updates within performance targets (<100ms)
- **FR34:** Users can access timeframe selector to change candlestick interval

### Data Integrity & Safety

- **FR35:** System prevents display of misleading information when connection is lost
- **FR36:** System clearly differentiates between live and stale data states
- **FR37:** System ensures order book data accuracy through validation
- **FR38:** System handles data feed interruptions gracefully without crashing

---

## Non-Functional Requirements

### Performance

Trading decisions happen in milliseconds. The tool must keep pace with market action.

- **NFR1:** Data updates must display within 100ms of receiving Level 2 feed
- **NFR2:** UI interactions (zoom, pan, instrument switch) must respond within 50ms
- **NFR3:** Heatmap rendering must handle high-frequency updates (100+ per second) without visible lag
- **NFR4:** Memory usage must remain stable during extended trading sessions (8+ hours continuous operation)
- **NFR5:** System must handle rapid instrument switching without performance degradation

**Rationale:** A lagging visualization is worse than no visualization - traders will make decisions on stale information. Performance is not optional for this use case.

### Reliability

Connection failures during volatile markets cannot result in crashes or frozen displays.

- **NFR6:** System must automatically reconnect to Tradovate within 3 seconds of connection loss
- **NFR7:** System must continue displaying last known data state during reconnection attempts
- **NFR8:** System must handle malformed or missing data packets without crashing
- **NFR9:** System must log connection issues for troubleshooting
- **NFR10:** System must validate order book integrity and detect corruption

**Rationale:** Trading during high volatility is when the tool is most valuable - it cannot fail during critical moments.

### Accuracy

Incorrect liquidity visualization could lead to bad trading decisions and financial loss.

- **NFR11:** Order book data must accurately reflect Tradovate Level 2 feed with no transformation errors
- **NFR12:** Liquidity threshold calculations must be mathematically correct and deterministic
- **NFR13:** Price levels must display with tick-accurate precision for the instrument
- **NFR14:** Timestamp synchronization must be accurate to within 100ms of exchange time

**Rationale:** This is financial data. A bug in liquidity detection or price display could cause significant financial loss.

### Usability

The tool runs on a second monitor - information must be readable at a glance.

- **NFR15:** Liquidity lines must be visible from typical viewing distance (2-3 feet)
- **NFR16:** Color differentiation (yellow/orange/red) must be distinguishable for users with common color vision variations
- **NFR17:** Connection status indicator must be immediately noticeable in peripheral vision
- **NFR18:** UI elements must be sized appropriately for secondary monitor viewing

**Rationale:** Traders split attention between execution platform and heatmap. Information hierarchy and visual clarity are critical.

### Compatibility

- **NFR19:** System must work with Tradovate's current WebSocket API
- **NFR20:** System must run in modern web browsers (Chrome, Firefox, Edge - latest 2 versions)
- **NFR21:** System must handle Tradovate API rate limits and throttling

**Rationale:** Limited API compatibility needed - this is a personal tool for one broker/platform.

---

## Implementation Planning

### Epic Breakdown Required

Requirements must be decomposed into epics and bite-sized stories (200k context limit).

**Next Step:** Run `workflow epics-stories` to create the implementation breakdown.

---

## References

- Brainstorming Session: docs/brainstorming-session-results-2025-11-15.md

---

## Next Steps

1. **Epic & Story Breakdown** - Run: `workflow epics-stories`
2. **UX Design** (if UI) - Run: `workflow ux-design`
3. **Architecture** - Run: `workflow create-architecture`

---

_This PRD captures the essence of BackTestingHeatMap - instant liquidity visualization through horizontal colored lines that make spotting critical order flow levels instantaneous during live trading._

_Created through collaborative discovery between Gat and AI facilitator._

