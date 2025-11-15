# BackTestingHeatMap - Epic & Story Breakdown

**Project:** BackTestingHeatMap  
**Author:** Gat  
**Date:** 2025-11-15  
**Version:** 1.0

---

## Overview

This document decomposes the PRD requirements into implementable epics and user stories. Each story is sized for completion by a single developer in one focused session.

**Total Functional Requirements:** 38  
**Total Epics:** 6  
**Implementation Track:** BMad Method (PRD → UX Design → Architecture → Stories)

**Living Document Status:**
- ✅ Epic breakdown complete (this workflow)
- ⏳ Awaiting UX Design workflow (will add interaction details)
- ⏳ Awaiting Architecture workflow (will add technical decisions)

---

## Epic Summary

### Epic 1: Foundation & Infrastructure
**Goal:** Establish project foundation with Tradovate WebSocket connection  
**FRs:** Infrastructure foundation, FR1, FR2, FR5  
**Stories:** [To be filled]

### Epic 2: Price Chart Visualization  
**Goal:** TradingView-style candlestick chart with pan/zoom/crosshair  
**FRs:** FR6-FR13, FR31-FR34 (chart interactions)  
**Stories:** [To be filled]

### Epic 3: Order Book Heatmap Display  
**Goal:** Live order book depth as blue intensity heatmap  
**FRs:** FR14-FR18  
**Stories:** [To be filled]

### Epic 4: Horizontal Liquidity Lines (THE KEY FEATURE)  
**Goal:** Auto-detect and display liquidity levels as colored lines  
**FRs:** FR19-FR26  
**Stories:** [To be filled]

### Epic 5: Connection Status & Data Trust  
**Goal:** Connection monitoring, stale data warnings, reliability  
**FRs:** FR3, FR4, FR35-FR38  
**Stories:** [To be filled]

### Epic 6: Instrument Selection & Management  
**Goal:** Ticker search and multi-contract support  
**FRs:** FR27-FR30  
**Stories:** [To be filled]

---

## Epic 1: Foundation & Infrastructure

**Epic Goal:** Establish project foundation with build system, deployment setup, and working Tradovate Level 2 WebSocket connection. This epic creates the foundation that enables all subsequent development.

**Business Value:** Without this infrastructure, no features can be built or deployed.

**FRs Covered:** Foundation for all FRs, specifically FR1 (WebSocket connection), FR2 (persistent connection), FR5 (auth/session management)

---

### Story 1.1: Project Initialization & Build Setup

**As a** developer,  
**I want** a properly configured project with build system and dependencies,  
**So that** I can start implementing features with a solid foundation.

**Acceptance Criteria:**

**Given** a new project repository  
**When** I clone and run the build command  
**Then** the project builds successfully with no errors

**And** the following are configured:
- Modern JavaScript framework/library setup (React, Vue, or vanilla - to be decided in Architecture)
- Build tool (Vite, Webpack, or similar)
- Development server with hot reload
- TypeScript configuration for type safety
- ESLint and Prettier for code quality
- Package.json with clear scripts (dev, build, test, lint)

**And** basic project structure exists:
- `/src` - source code
- `/public` - static assets
- `/docs` - documentation
- README.md with setup instructions

**Prerequisites:** None (first story)

**Technical Notes:**
- Choose lightweight, performant stack suitable for real-time data visualization
- Consider bundle size - performance critical application
- Set up with modern browser targets (last 2 versions Chrome/Firefox/Edge per NFR20)

---

### Story 1.2: Tradovate API Credentials & Authentication Setup

**As a** trader,  
**I want** the application to authenticate with my Tradovate account,  
**So that** I can access my Level 2 market data subscription.

**Acceptance Criteria:**

**Given** valid Tradovate API credentials  
**When** I configure the application with my credentials  
**Then** the application successfully authenticates with Tradovate

**And** authentication includes:
- Secure credential storage (environment variables, not hardcoded)
- Access token acquisition
- Token refresh logic before expiration
- Session management

**And** authentication failures are handled:
- Clear error messages for invalid credentials
- Retry logic with exponential backoff
- User-friendly error display

**Prerequisites:** Story 1.1 (project setup)

**Technical Notes:**
- Review Tradovate authentication documentation
- Implement OAuth or API key authentication (whichever Tradovate uses)
- Store credentials securely - never commit to git
- Consider configuration file in .gitignore for local development

---

### Story 1.3: WebSocket Connection to Tradovate Level 2 Data

**As a** trader,  
**I want** the application to establish a WebSocket connection to Tradovate Level 2 market data,  
**So that** I can receive real-time order book updates.

**Acceptance Criteria:**

**Given** successful Tradovate authentication  
**When** I start the application  
**Then** WebSocket connection is established to Tradovate Level 2 feed

**And** connection handles:
- Initial connection establishment
- WebSocket handshake completion
- Subscription to Level 2 data stream for specified instrument
- Heartbeat/ping-pong to keep connection alive

**And** connection logs:
- Connection opened timestamp
- Connection closed timestamp
- Subscription confirmations
- Any connection errors

**Prerequisites:** Story 1.2 (authentication)

**Technical Notes:**
- Tradovate WebSocket endpoint URL (from documentation)
- Level 2 data subscription message format
- Heartbeat interval requirements
- Message parsing for Level 2 updates
- Consider using WebSocket library (e.g., ws, socket.io-client) or native WebSocket API

---

### Story 1.4: Automatic Reconnection with Exponential Backoff

**As a** trader,  
**I want** the application to automatically reconnect if WebSocket connection drops,  
**So that** I don't miss market data during temporary network issues.

**Acceptance Criteria:**

**Given** an established WebSocket connection  
**When** connection is lost (network issue, server restart, etc.)  
**Then** application automatically attempts to reconnect

**And** reconnection logic includes:
- Exponential backoff: 1s, 2s, 4s, 8s, 16s, max 30s between attempts
- Maximum retry attempts: unlimited (keep trying until user closes app)
- Automatic re-authentication if token expired
- Automatic re-subscription to last instrument

**And** during reconnection:
- UI shows "Reconnecting..." status
- Last known data remains visible (not cleared)
- Reconnection attempt count displayed

**And** when reconnected:
- UI shows "Connected" status
- Fresh data starts flowing
- Order book resets/resyncs to avoid stale state

**Prerequisites:** Story 1.3 (WebSocket connection)

**Technical Notes:**
- Implement robust state machine for connection states (disconnected, connecting, connected, reconnecting)
- Handle edge case: repeated rapid disconnections (don't spam reconnect attempts)
- Per NFR6: reconnect within 3 seconds of connection loss for first attempt

---

### Story 1.5: Order Book Data Parsing & State Management

**As a** trader,  
**I want** incoming Level 2 data to be parsed and stored in application state,  
**So that** visualization components can access current order book state.

**Acceptance Criteria:**

**Given** WebSocket connection receiving Level 2 data  
**When** messages arrive  
**Then** data is parsed into structured format

**And** parsed data includes:
- Price levels (bid and ask sides)
- Volume at each price level
- Timestamp of update
- Instrument identifier

**And** state management handles:
- Initial order book snapshot
- Incremental updates (add/modify/delete price levels)
- Bid/ask side separation
- Sorted price levels (bids descending, asks ascending)

**And** state updates trigger:
- Re-render of visualization components
- No unnecessary re-renders (only when data actually changes)

**Prerequisites:** Story 1.3 (WebSocket connection)

**Technical Notes:**
- Order book data structure: Map or sorted array for O(log n) lookups
- Handle Tradovate's specific Level 2 message format (snapshot vs incremental)
- State management library (Redux, Zustand, Context API) - to be decided in Architecture
- Memory efficiency: limit history depth to prevent memory leaks (per NFR4)
- Validate data integrity per NFR10

---

### Story 1.6: Basic Health Check & Error Logging

**As a** developer,  
**I want** comprehensive error logging and health monitoring,  
**So that** I can troubleshoot issues and ensure system reliability.

**Acceptance Criteria:**

**Given** the application is running  
**When** errors or important events occur  
**Then** they are logged with sufficient detail

**And** logging includes:
- Connection events (connect, disconnect, reconnect)
- Authentication successes/failures
- Data parsing errors
- Performance warnings (slow updates, high memory)
- Timestamps for all log entries

**And** logs are:
- Displayed in browser console during development
- Categorized by severity (info, warning, error)
- Non-blocking (logging doesn't slow down data processing)

**And** health check includes:
- Connection status indicator (to be visually implemented in Epic 5)
- Last data update timestamp
- Message receive rate (messages per second)

**Prerequisites:** Story 1.5 (data parsing)

**Technical Notes:**
- Use console.log levels appropriately (console.info, console.warn, console.error)
- Consider structured logging format for easier debugging
- Performance logging for identifying bottlenecks
- Per NFR9: log connection issues for troubleshooting

---

**Epic 1 Complete - Ready for Epic 2**



---

## Epic 2: Price Chart Visualization

**Epic Goal:** Implement TradingView-style candlestick chart with smooth pan/zoom interactions and crosshair price display.

**Business Value:** Provides price context for order flow analysis. Traders need to see current price action alongside the heatmap.

**FRs Covered:** FR6-FR13 (chart visualization), FR31-FR34 (chart interactions)

---

### Story 2.1: Basic Candlestick Chart Rendering

**As a** trader,  
**I want** to see a candlestick price chart for the selected instrument,  
**So that** I can view price action alongside order flow.

**Acceptance Criteria:**

**Given** price data is available for the selected instrument  
**When** I view the application  
**Then** a candlestick chart is displayed

**And** chart displays:
- Candlesticks (open, high, low, close) for selected timeframe
- Green candles for up moves (close > open)
- Red candles for down moves (close < open)
- Wicks showing high/low range
- Most recent candles on the right side

**And** chart layout includes:
- Price axis on the right side with clear price labels
- Grid lines (horizontal for price, vertical for time)
- Dark theme background (#1a1a1a or similar)
- Appropriate spacing and padding

**Prerequisites:** Story 1.5 (can access market data state)

**Technical Notes:**
- Consider using charting library (Lightweight Charts, D3.js, or custom Canvas)
- Will be decided in Architecture workflow
- Initial implementation can use sample/mock price data if Tradovate historical data not yet available
- Render using Canvas for performance (per NFR3: handle 100+ updates/sec)

---

### Story 2.2: Timeframe Selector Implementation

**As a** trader,  
**I want** to select different candlestick timeframes,  
**So that** I can view price action at different time scales.

**Acceptance Criteria:**

**Given** the chart is displayed  
**When** I access the timeframe selector  
**Then** I can choose from: 1m, 2m, 3m, 4m, 5m, 15m, 30m, 1h, 4h, 1d

**And** timeframe selector:
- Displays all available timeframe options
- Highlights currently selected timeframe
- Is easily accessible (top of chart or dedicated control area)
- Has clear labels (not abbreviations that are unclear)

**And** when I select a new timeframe:
- Chart re-renders with new candlestick interval within 500ms
- Chart maintains current price focus (doesn't jump to different time)
- Selection persists until changed (doesn't reset)

**Prerequisites:** Story 2.1 (basic chart)

**Technical Notes:**
- Timeframe changes may require fetching different historical data from Tradovate
- Cache historical data per timeframe to avoid repeated API calls
- Per FR10: exactly these timeframes (1m, 2m, 3m, 4m, 5m, 15m, 30m, 1h, 4h, 1d)

---

### Story 2.3: Time Axis with 12-Hour Format

**As a** trader,  
**I want** the time axis displayed in 12-hour format,  
**So that** I can easily read timestamps without converting military time.

**Acceptance Criteria:**

**Given** the chart is displayed  
**When** I look at the time axis  
**Then** timestamps are in 12-hour format (e.g., "2:30 PM" not "14:30")

**And** time formatting includes:
- AM/PM indicator clearly visible
- Appropriate time intervals based on timeframe (e.g., show every 30 min for 1m chart, every 4h for 1h chart)
- Date labels when crossing day boundaries
- Clear, readable font size

**And** time labels:
- Align with grid lines
- Don't overlap each other
- Auto-adjust density based on zoom level

**Prerequisites:** Story 2.1 (basic chart)

**Technical Notes:**
- Use JavaScript Date formatting or library like date-fns
- Handle timezone (display in user's local time or exchange time - decide in Architecture)
- Per FR13: 12-hour format required

---

### Story 2.4: Pan Through Historical Data

**As a** trader,  
**I want** to drag the chart left/right to view historical price data,  
**So that** I can analyze past price action.

**Acceptance Criteria:**

**Given** the chart is displayed  
**When** I click and drag on the chart  
**Then** the chart pans left or right based on drag direction

**And** pan interaction:
- Smooth scrolling with no lag (< 16ms frame time for 60fps)
- Mouse cursor changes to indicate drag mode (grab/grabbing cursor)
- Chart stops panning when drag is released
- Can pan to view historical data as far back as available

**And** during pan:
- Candlesticks re-render smoothly
- Price axis updates to show current visible range
- Time axis updates to show current visible timestamps
- Heatmap does NOT pan (per FR17: independent zoom/pan)

**Prerequisites:** Story 2.1 (basic chart)

**Technical Notes:**
- Implement using mouse events (mousedown, mousemove, mouseup)
- Calculate delta from drag start to current position
- Translate chart data viewport accordingly
- Consider touch events for tablet support (future enhancement)
- Per FR7, FR31: pan via dragging
- Per NFR2: UI interactions < 50ms response

---

### Story 2.5: Zoom In/Out with Scroll Wheel

**As a** trader,  
**I want** to zoom the chart using scroll wheel,  
**So that** I can see more or fewer candles for different analysis perspectives.

**Acceptance Criteria:**

**Given** the chart is displayed  
**When** I scroll the mouse wheel  
**Then** the chart zooms in (fewer, larger candles) or out (more, smaller candles)

**And** zoom behavior:
- Scroll up = zoom in (see fewer candles, more detail)
- Scroll down = zoom out (see more candles, broader view)
- Zoom centers on mouse cursor position (zoom into where you're looking)
- Smooth zoom with no stuttering

**And** zoom limits:
- Minimum zoom: at least 50 candles visible
- Maximum zoom: candles are clearly readable (not too wide)
- Reasonable zoom speed (not too sensitive, not too slow)

**And** during zoom:
- Candlesticks resize smoothly
- Price axis range adjusts if needed
- Time axis labels adjust density
- Heatmap does NOT zoom (per FR17: independent)

**Prerequisites:** Story 2.4 (pan implemented - shares viewport logic)

**Technical Notes:**
- Implement using wheel event listener
- Calculate zoom factor from wheel delta
- Adjust visible data range (number of candles shown)
- Per FR8: zoom shows more/fewer candles, NOT change timeframe
- Per FR17: chart zoom is independent from heatmap

---

### Story 2.6: Crosshair with Price Level Display

**As a** trader,  
**I want** a crosshair that follows my mouse and shows the exact price level,  
**So that** I can precisely identify prices on the chart.

**Acceptance Criteria:**

**Given** the chart is displayed  
**When** I move my mouse over the chart  
**Then** a crosshair appears at the mouse position

**And** crosshair displays:
- Vertical line at mouse X position (time)
- Horizontal line at mouse Y position (price)
- Price value label at the intersection or on price axis
- Subtle styling (thin lines, not distracting)

**And** crosshair behavior:
- Follows mouse smoothly with no lag
- Disappears when mouse leaves chart area
- Price label is always visible (doesn't go off-screen)
- Updates in real-time as mouse moves

**Prerequisites:** Story 2.1 (basic chart)

**Technical Notes:**
- Implement using mousemove event
- Calculate price from Y pixel position using chart scale
- Render crosshair lines and label on separate canvas layer or SVG overlay
- Per FR9: shows exact price level
- Keep crosshair rendering lightweight for performance

---

### Story 2.7: Grid Lines and Price Axis Styling

**As a** trader,  
**I want** clear grid lines and well-styled price axis,  
**So that** I can easily read price levels at a glance.

**Acceptance Criteria:**

**Given** the chart is displayed  
**When** I view the chart  
**Then** grid lines and price axis are clearly visible

**And** grid lines:
- Horizontal lines at major price intervals
- Vertical lines at major time intervals
- Subtle color (not too bright, not invisible) - perhaps rgba(255,255,255,0.1)
- Align with price axis labels and time axis labels

**And** price axis:
- Clear price labels at regular intervals
- Labels don't overlap each other
- Font size readable from 2-3 feet away (per NFR15)
- Auto-adjust label density based on zoom level

**And** styling matches:
- Dark theme (per FR12)
- Professional, trading-focused aesthetic
- Consistent with TradingView reference design

**Prerequisites:** Story 2.1 (basic chart)

**Technical Notes:**
- Calculate appropriate grid line spacing based on visible price range
- Use monospace font for price labels (easier to read numbers)
- Consider anti-aliasing for smooth lines
- Per FR11: grid lines and clear price axis required

---

### Story 2.8: Real-Time Candlestick Updates

**As a** trader,  
**I want** the current candlestick to update in real-time as prices change,  
**So that** I see live price action.

**Acceptance Criteria:**

**Given** the chart is displayed and market is open  
**When** new price data arrives from Tradovate  
**Then** the current (rightmost) candlestick updates immediately

**And** real-time updates:
- Current candle's high/low/close update as new ticks arrive
- Candle color changes dynamically (green ↔ red as close crosses open)
- Updates are smooth with no flickering
- Performance remains stable (per NFR1: < 100ms update latency)

**And** when timeframe interval completes:
- Current candle "closes" and becomes historical
- New candle starts for next interval
- Chart may auto-scroll right to keep current candle visible (optional: user can disable)

**Prerequisites:** Story 1.5 (order book data available), Story 2.1 (chart rendering)

**Technical Notes:**
- Subscribe to real-time price updates from order book data
- Aggregate tick data into OHLC for current candle
- Efficient re-render strategy (only redraw affected area, not entire chart)
- Per NFR3: must handle 100+ updates/sec without lag
- Consider throttling redraws (e.g., max 60fps) while still processing all data

---

**Epic 2 Complete - Ready for Epic 3**



---

## Epic 3: Order Book Heatmap Display

**Epic Goal:** Render live order book depth as a blue intensity heatmap visualization that shows order flow over time.

**Business Value:** Provides visual context for order flow history. The heatmap shows WHERE liquidity has been over time, setting the foundation for the liquidity line detection.

**FRs Covered:** FR14-FR18 (heatmap visualization)

---

### Story 3.1: Basic Heatmap Canvas Layer

**As a** trader,  
**I want** a dedicated heatmap visualization area,  
**So that** I can see order book depth over time.

**Acceptance Criteria:**

**Given** the chart is displayed  
**When** I view the application  
**Then** a heatmap area is visible alongside the price chart

**And** heatmap layout:
- Positioned adjacent to price chart (likely overlaid or side-by-side)
- Shares the same price axis as the chart (aligned price levels)
- Has its own time dimension (shows order book history)
- Canvas-based for performance

**And** initial rendering:
- Empty/blank until order book data arrives
- Proper dimensions and scaling
- Integrated with application layout

**Prerequisites:** Story 2.1 (chart rendering foundation)

**Technical Notes:**
- Use Canvas API for performance (per NFR3: 100+ updates/sec)
- Consider separate canvas layer from price chart for independent updates
- Coordinate system: X = time, Y = price
- Will be populated with actual data in subsequent stories

---

### Story 3.2: Order Book Depth to Heatmap Conversion

**As a** trader,  
**I want** order book volume data converted to visual heatmap intensity,  
**So that** I can see relative liquidity at different price levels.

**Acceptance Criteria:**

**Given** order book data is available  
**When** data is processed for heatmap  
**Then** volume at each price level is mapped to blue color intensity

**And** color mapping:
- Higher volume = brighter/more intense blue
- Lower volume = darker/less intense blue
- Zero volume = background color (nearly black)
- Smooth color gradient (not harsh steps)

**And** intensity calculation:
- Normalize volume relative to current order book (brightest = highest volume in current view)
- Dynamic normalization (adapts as volume changes)
- Bid and ask sides can have different intensity (both shown)

**Prerequisites:** Story 1.5 (order book state), Story 3.1 (heatmap canvas)

**Technical Notes:**
- Color scheme: shades of blue (e.g., rgb(0, 100, 255) at various alpha/intensity)
- Logarithmic scale may work better than linear for volume-to-color mapping
- Per FR15: blue color gradients for intensity
- Consider color-blind friendly variations (future enhancement)

---

### Story 3.3: Fixed Time Window Display

**As a** trader,  
**I want** the heatmap to show a fixed time window of order flow,  
**So that** I always see recent liquidity without confusion from old data.

**Acceptance Criteria:**

**Given** the heatmap is rendering  
**When** I view the heatmap  
**Then** it displays a fixed time window (e.g., last 30 minutes)

**And** time window behavior:
- Fixed duration (30 min initially - will be configurable in Phase 1)
- Scrolls continuously as time progresses (like a scrolling window)
- Oldest data drops off the left edge
- Newest data appears on the right edge

**And** time window is independent:
- Does NOT change when chart is zoomed (per FR17)
- Does NOT pan when chart is panned (per FR17)
- Always shows "now" on the right edge

**Prerequisites:** Story 3.2 (heatmap data conversion)

**Technical Notes:**
- Implement circular buffer or sliding window data structure for efficiency
- Per FR16, FR17: fixed time window, independent from chart zoom
- Memory management: discard data older than time window (per NFR4)
- Per brainstorming insight: prevents misreading old liquidity as current

---

### Story 3.4: Real-Time Heatmap Updates

**As a** trader,  
**I want** the heatmap to update in real-time as order book changes,  
**So that** I see live order flow as it happens.

**Acceptance Criteria:**

**Given** the heatmap is displayed and market is open  
**When** order book data updates arrive  
**Then** the heatmap updates to reflect new data

**And** update behavior:
- New order book snapshot appears on right edge of heatmap
- Update frequency matches data feed (potentially 100+ times per second)
- Smooth animation (not choppy or flickering)
- Performance remains stable (per NFR1, NFR3: <100ms latency, handle 100+/sec)

**And** updates show:
- Changes in volume at price levels (intensity changes)
- New price levels appearing (as market moves)
- Price levels disappearing (as orders are filled or cancelled)

**Prerequisites:** Story 3.3 (time window), Story 1.5 (real-time data)

**Technical Notes:**
- Efficient rendering: only update affected pixels/regions
- Consider using requestAnimationFrame for smooth updates
- May need to throttle rendering to 60fps while still processing all data
- Per FR18: real-time updates as Level 2 data changes

---

### Story 3.5: Heatmap-Chart Price Alignment

**As a** trader,  
**I want** the heatmap price axis to perfectly align with the chart price axis,  
**So that** I can easily correlate order flow with price action.

**Acceptance Criteria:**

**Given** both chart and heatmap are displayed  
**When** I look at a specific price level  
**Then** that price is at the same vertical position on both chart and heatmap

**And** alignment maintains:
- When chart is zoomed (vertical price range changes)
- When chart is panned (vertical position shifts)
- When price moves dramatically (autoscale triggers)
- During real-time updates

**And** synchronization:
- Heatmap price axis matches chart price axis exactly
- Grid lines align across both visualizations
- Price labels are consistent

**Prerequisites:** Story 2.1 (chart), Story 3.4 (heatmap updates)

**Technical Notes:**
- Share price scale/transformation logic between chart and heatmap
- Update heatmap viewport when chart price range changes
- Consider using shared coordinate system or explicit sync mechanism
- This is critical for usability - misaligned visualizations are confusing

---

**Epic 3 Complete - Ready for Epic 4**



---

## Epic 4: Horizontal Liquidity Lines (THE KEY FEATURE)

**Epic Goal:** Implement auto-detect liquidity threshold logic and render horizontal colored lines (yellow/orange/red) that instantly highlight significant resting orders.

**Business Value:** THIS IS THE FEATURE. Everything else exists to support these lines. They make spotting critical liquidity levels instantaneous during live trading.

**FRs Covered:** FR19-FR26 (liquidity detection and display)

---

### Story 4.1: Volume Sampling for Threshold Calculation

**As a** trader,  
**I want** the system to automatically sample recent volume data,  
**So that** liquidity thresholds adapt to the current market's characteristics.

**Acceptance Criteria:**

**Given** order book data is flowing  
**When** the system calculates liquidity thresholds  
**Then** it samples recent volume to establish a baseline

**And** sampling includes:
- Rolling window of recent order book snapshots (e.g., last 100 snapshots or last 5 minutes)
- Volume at all price levels across bid and ask sides
- Statistical analysis to find typical/average volume

**And** sampling produces:
- Average volume per price level
- Median volume (for robustness against outliers)
- Standard deviation or percentile-based metrics

**And** sampling updates:
- Continuously as new data arrives
- Efficient calculation (incremental update, not full recalculation each time)

**Prerequisites:** Story 1.5 (order book data available)

**Technical Notes:**
- Per FR24: dynamically calculate thresholds based on ticker's average volume
- Consider using exponential moving average for smooth adaptation
- Handle low-volume periods gracefully (don't divide by zero, don't flag everything)
- Per brainstorming: sampling logic needs research - Architecture will specify exact algorithm

---

### Story 4.2: Auto-Detect Threshold Logic (Yellow/Orange/Red)

**As a** trader,  
**I want** the system to automatically determine what counts as medium/big/huge liquidity,  
**So that** colored lines are always meaningful relative to current market activity.

**Acceptance Criteria:**

**Given** volume sampling data is available  
**When** system calculates thresholds  
**Then** three threshold levels are determined: yellow, orange, red

**And** threshold calculation:
- Yellow threshold = 2x average volume (medium liquidity)
- Orange threshold = 5x average volume (bigger liquidity)
- Red threshold = 10x average volume (huge liquidity walls)
- (Exact multipliers may be adjusted based on Architecture research)

**And** thresholds adapt:
- When switching instruments (per FR26)
- As market conditions change (per FR25)
- Gradually (not jarring threshold jumps)

**And** edge cases handled:
- Low volume markets: thresholds don't become too sensitive
- High volume spikes: temporary spikes don't throw off baseline
- Market open/close: handle volatility transitions

**Prerequisites:** Story 4.1 (volume sampling)

**Technical Notes:**
- Per FR21-FR23: yellow = medium, orange = bigger, red = huge
- Per FR24-FR26: auto-detect, dynamic updates, adapt per instrument
- Multipliers (2x, 5x, 10x) are initial values from brainstorming - may be tuned
- Consider percentile-based thresholds (e.g., 75th, 90th, 99th percentile) as alternative

---

### Story 4.3: Liquidity Level Detection in Order Book

**As a** trader,  
**I want** the system to scan the order book for significant liquidity,  
**So that** important price levels are identified.

**Acceptance Criteria:**

**Given** current order book and calculated thresholds  
**When** system scans for liquidity  
**Then** price levels exceeding thresholds are flagged

**And** detection includes:
- Both bid and ask sides of order book
- All price levels in visible range
- Classification (yellow, orange, or red based on volume)

**And** detected liquidity:
- Price level (exact price where liquidity sits)
- Volume amount at that level
- Side (bid or ask)
- Threshold category (yellow/orange/red)

**And** detection updates:
- In real-time as order book changes
- Efficient (O(n) scan, not O(n²))
- Handles rapid changes (orders appearing/disappearing)

**Prerequisites:** Story 4.2 (thresholds calculated), Story 1.5 (order book state)

**Technical Notes:**
- Per FR19-FR20: automatically detect and display as horizontal lines
- Scan algorithm must be performant (per NFR3: handle 100+ updates/sec)
- Consider hysteresis to prevent lines flickering on/off at threshold boundaries

---

### Story 4.4: Render Horizontal Liquidity Lines

**As a** trader,  
**I want** detected liquidity levels rendered as horizontal colored lines on the heatmap,  
**So that** I can instantly spot significant orders.

**Acceptance Criteria:**

**Given** liquidity levels have been detected  
**When** I view the heatmap  
**Then** horizontal lines are drawn at each significant liquidity price level

**And** line rendering:
- Yellow lines for medium liquidity (2x threshold)
- Orange lines for bigger liquidity (5x threshold)
- Red lines for huge liquidity walls (10x threshold)
- Lines span the full width of the heatmap
- Lines are clearly visible against blue heatmap background

**And** line styling:
- Appropriate thickness (visible but not obtrusive)
- Slight transparency or glow effect for visual prominence
- Distinct from grid lines (different styling)
- Color intensity ensures visibility from 2-3 feet away (per NFR15)

**And** lines update:
- In real-time as liquidity changes
- Smoothly (no flickering)
- Appear/disappear as orders enter/leave thresholds

**Prerequisites:** Story 4.3 (detection), Story 3.4 (heatmap rendering)

**Technical Notes:**
- Render on top of heatmap (separate canvas layer or z-index)
- Per FR20-FR23: horizontal colored lines, yellow/orange/red
- Per NFR16: color differentiation must be distinguishable
- Consider anti-aliasing for smooth lines

---

### Story 4.5: Liquidity Line Labels (Price + Volume)

**As a** trader,  
**I want** liquidity lines to show the exact price and volume,  
**So that** I know the precise level and size of significant orders.

**Acceptance Criteria:**

**Given** liquidity lines are rendered  
**When** I view a line  
**Then** it displays the price level and volume amount

**And** label content:
- Price formatted appropriately for instrument (tick precision)
- Volume formatted with thousands separator (e.g., "2,500")
- Side indicator (bid or ask) if not obvious from context

**And** label positioning:
- Near the line (left or right edge of heatmap)
- Doesn't obscure other important information
- Stays visible when lines are clustered
- Readable font size (per NFR15, NFR18)

**And** label behavior:
- Updates when volume changes
- Fades out when line disappears
- Handles overlapping labels gracefully (stack or alternate sides)

**Prerequisites:** Story 4.4 (lines rendered)

**Technical Notes:**
- Consider showing labels only for red/orange lines if too cluttered
- Or show on hover for all lines
- Labels should not impact performance (pre-render or cache)

---

### Story 4.6: Adaptive Threshold Tuning & Edge Case Handling

**As a** trader,  
**I want** threshold logic to handle edge cases and unusual market conditions,  
**So that** liquidity lines remain useful in all scenarios.

**Acceptance Criteria:**

**Given** various market conditions  
**When** thresholds are calculated  
**Then** system handles edge cases appropriately

**And** edge cases covered:

**Market Open (Low Volume):**
- Thresholds don't become hypersensitive
- Minimum volume floor prevents flagging tiny orders
- Gradual ramp-up as volume increases

**Volatile Periods (High Volume):**
- Thresholds adapt upward to match increased activity
- Don't overwhelm screen with too many lines

**Instrument Switch:**
- Thresholds reset immediately for new instrument
- Initial thresholds use reasonable defaults until enough samples
- Fast adaptation (within 30 seconds of switching)

**Low Liquidity Instruments:**
- System doesn't fail or show nothing
- Adjusts multipliers downward if needed
- User still gets value from relative liquidity indication

**And** fallback behavior:
- If calculation fails, use safe defaults
- Log issues for debugging
- Degrade gracefully (show heatmap without lines rather than crash)

**Prerequisites:** Story 4.2 (threshold logic), Story 4.3 (detection)

**Technical Notes:**
- Per FR26: adapt automatically when switching instruments
- Per FR25: update dynamically as market conditions change
- This story is about robustness - making the feature work in real world
- May need configuration constants (min volume floor, max lines shown, etc.)

---

**Epic 4 Complete - Ready for Epic 5**



---

## Epic 5: Connection Status & Data Trust

**Epic Goal:** Implement visual connection status indicators and stale data warnings to ensure traders always know if data is live and trustworthy.

**Business Value:** Safety-critical feature. Trading decisions based on stale data can cause significant financial loss. This prevents dangerous misreads.

**FRs Covered:** FR3 (connection status display), FR4 (stale data indication), FR35-FR38 (data integrity and safety)

---

### Story 5.1: Connection Status Indicator UI

**As a** trader,  
**I want** a clear visual indicator showing connection status,  
**So that** I always know if data is live or disconnected.

**Acceptance Criteria:**

**Given** the application is running  
**When** I view the interface  
**Then** a connection status indicator is clearly visible

**And** indicator shows:
- Green dot/icon when connected and receiving live data
- Red dot/icon when disconnected or connection lost
- Yellow/amber during reconnection attempts (optional)
- Clear visual element (not just text that can be missed)

**And** indicator positioning:
- Prominent location (top corner or near heatmap)
- Visible in peripheral vision (per NFR17)
- Doesn't obscure important trading information
- Large enough to see from 2-3 feet away (per NFR15, NFR18)

**Prerequisites:** Story 1.4 (connection state management)

**Technical Notes:**
- Simple dot/circle icon works well
- Consider pulsing animation for "connecting" state
- Per FR3: display real-time connection status
- Refer to brainstorming: green = live, red = stale

---

### Story 5.2: Stale Data Visual Overlay

**As a** trader,  
**I want** the entire heatmap to visually indicate when data is stale,  
**So that** I cannot miss that I'm looking at frozen data.

**Acceptance Criteria:**

**Given** connection is lost or data stops updating  
**When** system detects stale data  
**Then** heatmap is overlaid with a semi-transparent dark layer

**And** overlay appearance:
- 20% black overlay (rgba(0,0,0,0.2) or similar) over entire heatmap
- Subtle but impossible to miss
- Last known data remains visible underneath (not hidden)
- Doesn't flicker if connection bounces

**And** overlay behavior:
- Appears within 2 seconds of data becoming stale
- Remains until fresh data arrives
- Disappears smoothly when connection restored
- Works in combination with red connection dot

**Prerequisites:** Story 1.4 (connection monitoring), Story 3.4 (heatmap display), Story 5.1 (status indicator)

**Technical Notes:**
- Per FR4: visually indicate stale data
- Per brainstorming: 20% black overlay for gray-out effect
- Per FR36: clearly differentiate live vs stale states
- Render as overlay canvas layer or semi-transparent div

---

### Story 5.3: Last Update Timestamp Display

**As a** trader,  
**I want** to see when the last data update was received,  
**So that** I can verify data freshness at a glance.

**Acceptance Criteria:**

**Given** the application is running  
**When** I view the interface  
**Then** I can see the last data update timestamp

**And** timestamp shows:
- Time of last received data (e.g., "Last update: 2:34:15 PM")
- Updates in real-time as data arrives
- Or "seconds ago" format (e.g., "Updated 2s ago")

**And** timestamp behavior:
- Positioned near connection status indicator
- Changes color if data is stale (e.g., red after 5 seconds of no updates)
- Clear, readable font

**And** timestamp helps diagnose:
- Connection issues (timestamp stops updating)
- Slow data (timestamp shows delays)
- Normal operation (timestamp updates frequently)

**Prerequisites:** Story 1.6 (health check/logging), Story 5.1 (status indicator)

**Technical Notes:**
- Update timestamp on every data message received
- Calculate time since last update for staleness detection
- Per FR4, FR36: help user identify data freshness issues

---

### Story 5.4: Data Integrity Validation

**As a** trader,  
**I want** the system to validate order book data integrity,  
**So that** corrupted or malformed data doesn't cause incorrect visualization.

**Acceptance Criteria:**

**Given** data is received from Tradovate  
**When** data is processed  
**Then** system validates data integrity before visualization

**And** validation checks:
- Price levels are valid numbers (not NaN, null, undefined)
- Volumes are non-negative numbers
- Bid prices < ask prices (basic order book sanity)
- Timestamp is reasonable (not far in past or future)
- Required fields are present

**And** when validation fails:
- Log error with details (which validation failed, what data)
- Discard invalid data (don't render)
- Don't crash or freeze application
- Alert user if persistent (via console or status message)

**And** validation is efficient:
- Minimal performance impact (per NFR1, NFR3: <100ms, handle 100+/sec)
- Doesn't slow down data processing pipeline

**Prerequisites:** Story 1.5 (data parsing)

**Technical Notes:**
- Per FR37: ensure order book data accuracy through validation
- Per NFR11: data must accurately reflect feed with no transformation errors
- Per NFR8: handle malformed data without crashing
- Consider schema validation or type checking

---

### Story 5.5: Graceful Error Handling & Recovery

**As a** trader,  
**I want** the system to handle errors gracefully without crashing,  
**So that** temporary issues don't force me to restart during trading.

**Acceptance Criteria:**

**Given** various error conditions occur  
**When** system encounters errors  
**Then** it handles them gracefully and attempts recovery

**And** error handling covers:
- WebSocket connection failures → auto-reconnect (already in Story 1.4)
- Data parsing errors → log and skip bad message, continue processing
- Rendering errors → log error, attempt to recover on next frame
- Authentication failures → clear error message, retry or prompt for new credentials

**And** error recovery:
- System continues operating where possible
- Degrades gracefully (e.g., show heatmap without lines if line rendering fails)
- Provides user feedback about what's wrong
- Logs errors for debugging (per NFR9)

**And** never happens:
- Application crash or white screen
- Silent failure (user thinks it's working but it's not)
- Infinite error loops

**Prerequisites:** Story 1.6 (logging), Story 5.2 (stale data overlay)

**Technical Notes:**
- Per FR35: prevent display of misleading information
- Per FR38: handle interruptions gracefully without crashing
- Per NFR7, NFR8: display last known state, handle malformed data
- Implement error boundaries (React) or try-catch with recovery logic

---

**Epic 5 Complete - Ready for Epic 6**



---

## Epic 6: Instrument Selection & Management

**Epic Goal:** Implement ticker search and instrument switching to enable traders to use the tool across all Tradovate futures contracts.

**Business Value:** Universal contract support. Traders need flexibility to switch between ES, NQ, or any futures contract without reconfiguration.

**FRs Covered:** FR27-FR30 (instrument selection and switching)

---

### Story 6.1: Instrument Search Bar UI

**As a** trader,  
**I want** a search bar to find and select futures instruments,  
**So that** I can quickly switch to any contract I want to trade.

**Acceptance Criteria:**

**Given** the application is running  
**When** I access the instrument selector  
**Then** I see a search bar where I can type instrument symbols

**And** search bar features:
- Positioned prominently (top of interface per brainstorming)
- Text input with clear placeholder (e.g., "Search instrument... (ES, NQ, YM)")
- Visible and accessible at all times
- Keyboard-friendly (can type without clicking first)

**And** search interaction:
- Shows dropdown/suggestions as I type
- Fuzzy matching (e.g., "es" matches "ES", "MES", "VIX")
- Shows popular instruments first (ES, NQ, YM, RTY common futures)
- Keyboard navigation (arrow keys, enter to select)

**Prerequisites:** Story 2.1 (basic UI framework)

**Technical Notes:**
- Per FR27-FR28: search and select any Tradovate futures instrument
- Consider using autocomplete component library
- Will need list of available Tradovate instruments (from API or static list)
- Mobile-friendly input for potential tablet use

---

### Story 6.2: Instrument Switching Logic

**As a** trader,  
**I want** the system to switch all visualizations when I select a new instrument,  
**So that** I see data for my chosen contract.

**Acceptance Criteria:**

**Given** I am viewing an instrument  
**When** I select a different instrument from search  
**Then** the entire application switches to the new instrument

**And** switching includes:
- Unsubscribe from old instrument's Level 2 feed
- Subscribe to new instrument's Level 2 feed
- Clear old order book state
- Reset chart data for new instrument
- Reset heatmap for new instrument
- Reset liquidity thresholds (per FR26: adapt automatically)

**And** switching is fast:
- Completes within 2 seconds (per NFR5)
- Shows loading indicator during switch
- No leftover data from previous instrument
- Smooth transition (no jarring flickers)

**Prerequisites:** Story 1.3 (WebSocket subscription), Story 6.1 (search UI)

**Technical Notes:**
- Per FR29: switch all visualizations when new instrument selected
- Per FR30: maintain independent data streams (don't mix instruments)
- Clear all state to avoid showing wrong data
- May need to fetch new historical data for chart

---

### Story 6.3: Current Instrument Display

**As a** trader,  
**I want** to always see which instrument is currently displayed,  
**So that** I don't confuse myself about what I'm looking at.

**Acceptance Criteria:**

**Given** an instrument is selected  
**When** I view the application  
**Then** the current instrument symbol is prominently displayed

**And** display shows:
- Instrument symbol (e.g., "ESH25" for E-mini S&P March 2025)
- Large, clear font (readable from 2-3 feet per NFR15, NFR18)
- Positioned near search bar or at top of chart
- Updates immediately when instrument is switched

**And** display helps prevent confusion:
- Different from search bar (clearly shows current, not search)
- Cannot be missed (prominent placement)
- Shows full instrument name if helpful (e.g., "ES - E-mini S&P 500")

**Prerequisites:** Story 6.2 (instrument switching)

**Technical Notes:**
- Simple text display, but important for safety
- Prevents trading wrong contract accidentally
- Consider showing instrument details (tick size, contract month, etc.) as secondary info

---

### Story 6.4: Instrument State Isolation

**As a** trader,  
**I want** each instrument's data to be completely separate,  
**So that** switching instruments doesn't cause data corruption or confusion.

**Acceptance Criteria:**

**Given** I switch between multiple instruments during a session  
**When** I return to a previously viewed instrument  
**Then** system loads fresh data (doesn't show stale cached data)

**And** state isolation ensures:
- No data leakage between instruments (order books don't mix)
- Threshold calculations are instrument-specific (per FR26)
- Chart history is instrument-specific
- Heatmap history is instrument-specific

**And** memory management:
- Old instrument data is discarded (not kept in memory)
- No memory leaks from switching instruments repeatedly (per NFR4)
- Efficient cleanup when switching

**Prerequisites:** Story 6.2 (instrument switching), Story 1.5 (state management)

**Technical Notes:**
- Per FR30: maintain independent data streams for each instrument
- Clear state completely on instrument switch
- Don't cache old instruments (personal tool, memory efficiency priority)
- Validate instrument symbol before subscribing (handle invalid symbols)

---

**Epic 6 Complete - All MVP Epics Done!**

---

## Summary

**Total Stories:** 34 across 6 epics

**Epic 1:** Foundation & Infrastructure (6 stories)  
**Epic 2:** Price Chart Visualization (8 stories)  
**Epic 3:** Order Book Heatmap Display (5 stories)  
**Epic 4:** Horizontal Liquidity Lines - THE KEY FEATURE (6 stories)  
**Epic 5:** Connection Status & Data Trust (5 stories)  
**Epic 6:** Instrument Selection & Management (4 stories)

**All 38 Functional Requirements Covered** ✅

**Next Steps:**
1. UX Design workflow will add detailed interaction specifications
2. Architecture workflow will add technical design decisions
3. Stories will then be ready for implementation

---

_This epic breakdown provides the tactical implementation details that were intentionally left out of the strategic PRD. Each story is sized for single-session completion by a dev agent._



