# Brainstorming Session Results

**Session Date:** 2025-11-15
**Facilitator:** Business Analyst Mary
**Participant:** Gat

## Session Start

**Approach Selected:** AI-Recommended Techniques

**Techniques Planned:**
1. Analogical Thinking (creative) - 15 min - Analyze TradingView patterns and map to bookmap context
2. Resource Constraints (structured) - 15 min - Turn constraint into advantage, prioritize features
3. Role Playing (collaborative) - 15 min - Explore different trader perspectives and workflows

**Total Estimated Time:** 45 minutes

## Executive Summary

**Topic:** BackTestingHeatMap - Free bookmap visualization tool for Tradovate Level 2 data

**Session Goals:** Create free alternative to paid bookmap tools using existing Level 2 subscription. UI/UX should feel like TradingView chart with familiar interaction patterns. Focus on practical trading use.

**Techniques Used:** Analogical Thinking, Resource Constraints, Role Playing

**Total Ideas Generated:** 22+ concrete decisions and requirements

### Key Themes Identified:

1. **The Liquidity Lines Are Everything:** Horizontal yellow/orange/red lines showing resting liquidity are THE core feature - everything else supports making these visible and trustworthy
2. **Safety-First Design:** Multiple decisions prioritize preventing misreads that could cause bad trades (independent zoom, fixed time window, stale data warnings)
3. **Adaptive Intelligence:** Auto-detect thresholds and adapt to each ticker's characteristics rather than requiring manual configuration
4. **Visualization Purity:** This is NOT a trading platform - it's a pure visualization tool for a second monitor, which dramatically simplifies scope
5. **ICT Future Vision:** Backtesting engine for ICT strategies with Level 2 data could be genuinely unique in the market

## Technique Sessions

### Technique 1: Analogical Thinking (15 min)

**Goal:** Map TradingView interaction patterns and Bookmap visual structure to our free tool.

**Key Decisions Made:**

**Visual/Formatting (from TradingView):**
- Clean candlestick display with clear price axis
- Grid lines and price levels
- Dark theme with green/red colors
- Time axis in 12-hour format (no military time)

**Interaction Patterns (from TradingView):**
- Click and drag to pan through time
- Scroll wheel to zoom in/out (shows more/fewer candles, not timeframe change)
- Crosshair shows price level only (keep simple)

**Ticker Selection:**
- Search bar at top
- Favorites/watchlist on right side - click to switch tickers
- No keyboard shortcuts needed

**Visual Structure (from Bookmap screenshot):**
- Candlestick price chart with volume dots overlay
- Order book heatmap showing depth over time (blue intensity zones)
- Volume bars below chart
- Volume profile histogram on right
- CVD and volume imbalance indicators
- Grid lines aligned across all views

**Phase 0 MVP Scope (Essential only):**
1. Basic candlestick chart
2. Live heatmap (blue intensity zones)
3. Connection status indicator
4. Everything else (volume profile, CVD, volume bars, indicators) → Phase 1+

**Critical UX Decision - Zoom Sync:**
- Chart zoom is INDEPENDENT from heatmap
- Heatmap always shows FIXED time window (e.g., last 30 min)
- Rationale: Prevents misreading old liquidity as current levels - safety feature to avoid bad trades

**Ideas Generated:** 8 concrete decisions

---

### Technique 2: Resource Constraints (15 min)

**Goal:** Turn the constraint (no budget, DIY) into competitive advantage and define customization priorities.

**Your Competitive Advantages:**
- No subscription cost - leverage existing Tradovate Level 2 access
- Full control over code and features
- Can build exactly for YOUR workflow without compromise
- Future: ICT strategy backtesting (most tools don't support ICT concepts natively)

**Phase 0 Customization Requirements:**
- Candlestick timeframe selector: 1m, 2m, 3m, 4m, 5m, 15m, 30m, 1h, 4h, 1d
- Heatmap color control via hex code
- Color intensity adjustment slider/setting
- Fast updates with clear "data is stale" warnings
- Personal use only (not for sale)

**Research Needed (defer to PRD/Architecture phase):**
- Heatmap time window: Is this typically adjustable? What are common defaults?
- Price level granularity: How many levels is standard for order book display?
- Liquidity threshold: What's a good default filter to remove noise?
- Decision: Implement if research finds solid standards, otherwise defer to Phase 1+

**Future Vision (Post Phase 1):**
- ICT strategy backtesting engine
  - Code strategies using ICT concepts (order blocks, fair value gaps, liquidity raids)
  - Run across historical Level 2 data date ranges
  - Performance dashboard with results
  - Details to be defined when ready for that phase

**Ideas Generated:** 6 clear requirements + 3 research items + 1 major future feature

---

### Technique 3: Role Playing (15 min)

**Goal:** Explore real trading workflow to ensure tool supports actual use cases.

**Role: Active Trader Using the Tool**

**What You Look For First:**
- Horizontal colored lines indicating resting liquidity levels (the KEY visual element)
- Yellow = medium liquidity pools
- Orange = bigger liquidity pools  
- Red = huge liquidity walls (critical levels)

**What Triggers You to Check the Heatmap:**
- Those bright horizontal lines appearing at key price levels
- If NO significant pools visible → ignore and focus on trading platform
- Bright lines = potential levels to trade around

**Critical Insight:** The liquidity threshold isn't just noise filtering - it's about making those horizontal lines **POP** so you can spot significant levels instantly.

**Pre-Trade Mental Checklist:**
- Is the heatmap still updating? (connection status check)
- This makes connection/live status a **must-have for trust**

**Connection Status Design Requirements:**
- Simple indicator: Green dot = live, Red dot = stale/disconnected
- When stale: Entire heatmap gets 20% black overlay (gray-out effect)
- Subtle but impossible to miss that data is frozen
- User can still see last data but knows it's not current

**Liquidity Threshold Logic (Phase 0 Decision):**
- Auto-detect thresholds based on ticker's average volume
- Tool adapts to whatever contract being traded
- Thresholds as multiples of average (e.g., 2x = yellow, 5x = orange, 10x = red)
- Update dynamically as market conditions change
- Research needed: sampling logic and multiplier values

**Ideas Generated:** 8 workflow insights + 4 design requirements

---

## Idea Categorization

### Immediate Opportunities

_Ideas ready to implement now (Phase 0 MVP)_

1. **Basic candlestick chart** with TradingView-style interaction (zoom, pan, crosshair showing price level)
2. **Live heatmap** with blue intensity zones showing order book depth over time
3. **Horizontal liquidity lines** (yellow/orange/red) - THE key visual feature for spotting resting liquidity
4. **Connection status indicator** (green dot = live, red dot = stale) with 20% black overlay gray-out when data is stale
5. **Ticker search bar** at top for switching instruments
6. **Timeframe selector** with options: 1m, 2m, 3m, 4m, 5m, 15m, 30m, 1h, 4h, 1d
7. **Auto-detect liquidity thresholds** for coloring lines based on ticker's average volume (2x = yellow, 5x = orange, 10x = red)

### Future Innovations

_Ideas requiring development/research (Phase 1 and beyond)_

**Phase 1 Enhancements:**
- Favorites/watchlist panel on right side (click to switch tickers instantly)
- Hex code color customization for heatmap colors
- Color intensity adjustment slider/setting
- Volume bars display below chart
- Volume profile histogram on right side
- Adjustable heatmap time window (research needed: standard defaults)
- Price level granularity settings (research needed: recommended values)

**Phase 2+ Advanced Features:**
- Volume dots overlay on candlesticks
- CVD (Cumulative Volume Delta) indicator
- Volume imbalance indicator
- Additional order flow indicators

### Moonshots

_Ambitious, transformative concepts (Future separate project)_

**ICT Strategy Backtesting Engine:**
- Code strategies using ICT concepts (order blocks, fair value gaps, liquidity raids, etc.)
- Run across historical Level 2 data with configurable date ranges
- Performance dashboard showing win rate, profit/loss, max drawdown, etc.
- Full execution simulation with slippage, fills, position sizing
- Visual replay mode showing WHERE in the order flow strategy entries/exits occurred
- Integration with live tool for seamless workflow (backtest → live trade)

### Insights and Learnings

_Key realizations from the session_

**Critical UX Insight:**
The horizontal liquidity lines (yellow/orange/red) are not just a feature - they're THE feature. Everything else supports spotting those lines quickly and trusting them. The heatmap provides context, but the lines are what trigger trading decisions.

**Safety-First Design:**
Multiple decisions prioritize avoiding misreads that could cause bad trades:
- Independent chart/heatmap zoom (prevents confusing old data with current)
- Fixed heatmap time window (always shows recent order flow only)
- Clear stale data indication (impossible to miss when connection drops)
- Auto-detect thresholds (adapts to each ticker's normal activity)

**Scope Clarity:**
This is a pure visualization tool, not a trading platform. No order entry, no position tracking, no account management. This dramatically simplifies Phase 0 and lets you focus on perfecting the visualization.

**Path 1 vs Path 2 Decision Framework:**
Start with DOM-based rendering (Path 1) to ship faster. Only upgrade to custom canvas rendering (Path 2) if performance testing shows DOM can't handle the update rate. This validates the concept before investing in optimization.

**ICT as Future North Star:**
The backtesting engine isn't just a feature - it's a potential separate product. Most backtesting tools only use OHLC data, not Level 2 depth. ICT strategy testing with order flow data could be genuinely unique in the market.

## Action Planning

### Top 3 Priority Ideas

#### #1 Priority: Horizontal Liquidity Lines Feature (Yellow/Orange/Red)

- **Rationale:** This is THE key trading decision trigger. The entire tool exists to make these lines visible and trustworthy. Without this working perfectly, nothing else matters.
- **Next steps:** 
  1. Research auto-detect threshold algorithms (how to sample volume and set multipliers)
  2. Define exact color coding logic in PRD
  3. Design rendering approach in Architecture (DOM vs canvas for lines)
  4. Prototype line detection and rendering early
- **Resources needed:** Research on order flow analysis patterns, Tradovate Level 2 API documentation
- **Timeline:** Must be working in Phase 0 MVP - core feature

#### #2 Priority: Connection Status and Stale Data Handling

- **Rationale:** Critical for trust. Trading decisions based on stale data can cause significant losses. This is a safety feature that prevents dangerous misreads.
- **Next steps:**
  1. Define connection health monitoring logic in Architecture
  2. Design WebSocket reconnection strategy with exponential backoff
  3. Specify exact visual feedback (green/red dot + 20% overlay)
  4. Implement heartbeat/timestamp checking
- **Resources needed:** WebSocket best practices research, Tradovate connection reliability specs
- **Timeline:** Must be working in Phase 0 MVP - safety critical

#### #3 Priority: Auto-Detect Threshold Logic

- **Rationale:** Makes the tool adapt to any ticker automatically. Eliminates manual configuration burden and ensures yellow/orange/red lines are always meaningful relative to that market's activity.
- **Next steps:**
  1. Research standard approaches for volume-based thresholding
  2. Design sampling window and update frequency in Architecture
  3. Define fallback behavior for low-volume periods
  4. Test across different futures contracts to validate adaptiveness
- **Resources needed:** Trading volume analysis patterns, statistical sampling techniques
- **Timeline:** Phase 0 MVP - enables tool to work across all tickers without manual tuning

## Reflection and Follow-up

### What Worked Well

- **Analogical Thinking** was perfect for mapping TradingView and Bookmap patterns to our tool - gave us concrete UX decisions
- **Resource Constraints** helped flip "no budget" into advantages and clarified what makes this tool unique
- **Role Playing** uncovered the critical insight that liquidity lines are THE feature, not just one of many features
- **Screenshots** you provided were game-changers - seeing the actual Bookmap interface eliminated ambiguity

### Areas for Further Exploration

- **Tradovate API specifics:** Need to research Level 2 data format, update rates, connection reliability
- **Volume threshold algorithms:** Research how to sample and set dynamic thresholds
- **Performance requirements:** Define exact latency targets (<100ms mentioned, but need to validate)
- **Heatmap rendering:** DOM vs Canvas trade-offs for Phase 0
- **ICT strategy patterns:** Future phase, but start collecting examples of ICT concepts to backtest

### Recommended Follow-up Techniques

For the PRD phase:
- **Five Whys** on each Phase 0 feature to ensure we understand the true requirements
- **Failure Mode Analysis** to identify all the ways real-time data could fail
- **Pre-mortem Analysis** - imagine Phase 0 fails, work backwards to prevent it

### Questions That Emerged

1. What is Tradovate's Level 2 data update frequency? (Determines if DOM rendering is sufficient)
2. What's the typical order book depth available? (Affects price level granularity decisions)
3. How does Tradovate handle WebSocket reconnection? (Impacts connection status design)
4. What are standard heatmap time windows in existing tools? (30 min? 1 hour? Configurable?)
5. How do professional traders using Bookmap set their threshold filters? (Informs auto-detect algorithm)

### Next Session Planning

- **Suggested topics:** None needed - ready to move to PRD workflow
- **Recommended timeframe:** Start PRD immediately while brainstorming insights are fresh
- **Preparation needed:** 
  - Have Tradovate API documentation handy
  - Screenshots of Bookmap (already provided)
  - Be ready to define exact user workflows for PRD

