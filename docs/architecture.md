# BackTestingHeatMap - Architecture Document

**Project:** BackTestingHeatMap  
**Author:** Gat  
**Date:** 2025-11-15  
**Version:** 1.0

---

## Executive Summary

BackTestingHeatMap is a high-performance, real-time order book visualization tool built with **Vite + React + TypeScript** and **custom Canvas rendering**. The architecture prioritizes sub-100ms latency for displaying Tradovate Level 2 market data through three synchronized visualizations: TradingView-style candlestick charts, blue-intensity heatmaps showing order flow history, and prominent horizontal liquidity lines (yellow/orange/red) that instantly highlight significant resting orders.

The architecture uses **native WebSocket** for direct Tradovate connectivity, **Zustand** for high-frequency state management (100+ updates/sec), and **requestAnimationFrame throttling** to process all data while rendering at 60fps. All decisions are optimized for the critical performance requirements: <100ms data latency, <50ms UI responsiveness, and stable 8+ hour trading sessions.

---

## Project Initialization

**First Implementation Story (Story 1.1):** Initialize the project foundation using the Vite starter template.

```bash
npm create vite@latest backtesting-heatmap -- --template react-ts
cd backtesting-heatmap
npm install
```

**What the Starter Provides:**
- ✅ React 18+ with TypeScript configuration
- ✅ Vite build tool with optimized dev server
- ✅ ESLint configuration for code quality
- ✅ Hot Module Replacement (HMR)
- ✅ Optimized production build pipeline
- ✅ Modern project structure (`src/`, `public/`)

**Additional Setup (Story 1.1 continuation):**

```bash
# Install core dependencies
npm install zustand date-fns

# Install dev dependencies
npm install -D prettier vitest @testing-library/react @testing-library/user-event jsdom @playwright/test

# Configure TypeScript strict mode (edit tsconfig.json)
# Enable: "strict": true, "noUncheckedIndexedAccess": true
```

---

## Decision Summary

| Category | Decision | Version | Affects Epics | Rationale |
| -------- | -------- | ------- | ------------- | --------- |
| **Framework** | Vite + React + TypeScript | Vite 5.x, React 18.x, TS 5.x | All | Fast dev server, optimized builds, type safety for financial data |
| **State Management** | Zustand | 4.x | All | Lightweight (1.2KB), handles 100+ updates/sec without re-render issues |
| **WebSocket Client** | Native WebSocket API | Browser built-in | Epic 1, 5 | Direct Tradovate compatibility, custom reconnection logic, zero bundle overhead |
| **Rendering Strategy** | Custom Canvas API | HTML5 Canvas | Epic 2, 3, 4 | Maximum performance control, handles 100+ fps, <100ms latency |
| **Styling** | CSS Modules | Built into Vite | Epic 2, 5, 6 | Zero runtime overhead, scoped styles, minimal DOM components |
| **Testing** | Vitest + RTL + Playwright | Vitest 1.x, RTL 14.x, Playwright 1.x | All | Modern stack, Vite-native, comprehensive coverage for financial accuracy |
| **Date/Time** | date-fns | 4.1.0 | Epic 2, 5 | Modular/tree-shakeable, excellent formatting for 12-hour requirement (FR13) |
| **Code Quality** | Prettier + TypeScript Strict | Prettier 3.x, TS Strict | All | Consistent formatting across AI agents, maximum type safety |
| **Data Pipeline** | Hybrid (immediate state, batched render) | Custom pattern | Epic 1, 3, 4 | Process all data, render at 60fps, no data loss |
| **Order Book Storage** | Map<price, volume> | Native JS | Epic 1, 3, 4 | O(1) lookups, sort on-demand for rendering |
| **Heatmap History** | Circular Buffer | Custom | Epic 3 | Memory efficient, matches fixed time window (FR16) |

---

## Project Structure

```
backtesting-heatmap/
├── src/
│   ├── components/           # React components (minimal, mostly UI controls)
│   │   ├── Chart/
│   │   │   ├── ChartCanvas.tsx
│   │   │   ├── ChartCanvas.module.css
│   │   │   └── useChartRenderer.ts
│   │   ├── Heatmap/
│   │   │   ├── HeatmapCanvas.tsx
│   │   │   ├── HeatmapCanvas.module.css
│   │   │   └── useHeatmapRenderer.ts
│   │   ├── LiquidityLines/
│   │   │   ├── LiquidityOverlay.tsx
│   │   │   └── useLiquidityDetection.ts
│   │   ├── Controls/
│   │   │   ├── TimeframeSelector.tsx
│   │   │   ├── InstrumentSearch.tsx
│   │   │   ├── ConnectionStatus.tsx
│   │   │   └── *.module.css
│   │   └── App.tsx
│   │
│   ├── stores/              # Zustand state management
│   │   ├── orderBookStore.ts      # Epic 1: Order book state
│   │   ├── chartStore.ts          # Epic 2: Chart data & viewport
│   │   ├── heatmapStore.ts        # Epic 3: Heatmap history (circular buffer)
│   │   ├── liquidityStore.ts      # Epic 4: Threshold calculations
│   │   ├── connectionStore.ts     # Epic 5: Connection status
│   │   └── instrumentStore.ts     # Epic 6: Selected instrument
│   │
│   ├── services/            # External integrations
│   │   ├── tradovate/
│   │   │   ├── websocket.ts       # Epic 1: WebSocket client
│   │   │   ├── auth.ts            # Epic 1: Authentication
│   │   │   ├── reconnection.ts    # Epic 1: Reconnect logic
│   │   │   └── types.ts           # Tradovate message types
│   │   └── validation.ts          # Epic 5: Data integrity checks
│   │
│   ├── rendering/           # Canvas rendering engines
│   │   ├── chart/
│   │   │   ├── candlestick.ts     # Draw candlesticks
│   │   │   ├── axis.ts            # Price/time axes
│   │   │   ├── grid.ts            # Grid lines
│   │   │   └── crosshair.ts       # Crosshair overlay
│   │   ├── heatmap/
│   │   │   ├── heatmapRenderer.ts # Blue intensity rendering
│   │   │   └── colorMapping.ts    # Volume → color conversion
│   │   └── liquidity/
│   │       ├── lineRenderer.ts    # Yellow/orange/red lines
│   │       └── labelRenderer.ts   # Price + volume labels
│   │
│   ├── utils/               # Shared utilities
│   │   ├── circularBuffer.ts      # Heatmap history storage
│   │   ├── orderBookUtils.ts      # Sort, filter order book
│   │   ├── thresholdCalculator.ts # Epic 4: Volume sampling
│   │   ├── formatters.ts          # Date/price formatting
│   │   └── constants.ts           # Colors, timeframes, etc.
│   │
│   ├── types/               # Shared TypeScript types
│   │   ├── orderBook.ts
│   │   ├── candle.ts
│   │   ├── liquidity.ts
│   │   └── index.ts
│   │
│   ├── hooks/               # Custom React hooks
│   │   ├── useWebSocket.ts
│   │   ├── useCanvas.ts
│   │   └── useAnimationFrame.ts
│   │
│   ├── main.tsx             # Entry point
│   └── vite-env.d.ts
│
├── public/                  # Static assets
│   └── favicon.ico
│
├── tests/                   # Test files
│   ├── unit/                # Vitest unit tests
│   │   ├── stores/
│   │   ├── utils/
│   │   └── services/
│   ├── components/          # React Testing Library
│   │   └── *.test.tsx
│   └── e2e/                 # Playwright E2E tests
│       ├── connection.spec.ts
│       ├── dataFlow.spec.ts
│       └── performance.spec.ts
│
├── .env.local               # Tradovate credentials (gitignored)
├── .env.example             # Template for credentials
├── .gitignore
├── tsconfig.json            # TypeScript config (strict mode)
├── vite.config.ts           # Vite configuration
├── package.json
├── README.md
└── docs/                    # Project documentation
    ├── PRD.md
    ├── epics.md
    └── architecture.md
```

---

## Epic to Architecture Mapping

| Epic | Primary Components | Data Store | Rendering | Services |
| ---- | ------------------ | ---------- | --------- | -------- |
| **Epic 1: Foundation & Infrastructure** | N/A (infrastructure) | `orderBookStore`, `connectionStore` | N/A | `services/tradovate/*` |
| **Epic 2: Price Chart Visualization** | `Chart/ChartCanvas` | `chartStore` | `rendering/chart/*` | N/A |
| **Epic 3: Order Book Heatmap Display** | `Heatmap/HeatmapCanvas` | `heatmapStore` | `rendering/heatmap/*` | N/A |
| **Epic 4: Horizontal Liquidity Lines** | `LiquidityLines/LiquidityOverlay` | `liquidityStore` | `rendering/liquidity/*` | `utils/thresholdCalculator` |
| **Epic 5: Connection Status & Data Trust** | `Controls/ConnectionStatus` | `connectionStore` | N/A | `services/validation` |
| **Epic 6: Instrument Selection & Management** | `Controls/InstrumentSearch` | `instrumentStore` | N/A | N/A |

---

## Technology Stack Details

### Core Technologies

**Frontend Framework:**
- **React 18+** - Component-based UI architecture
- **TypeScript 5+** - Type safety for financial data (strict mode enabled)
- **Vite 5+** - Build tool with instant HMR and optimized production builds

**State Management:**
- **Zustand 4.x** - Lightweight state management for high-frequency updates
- Pattern: Separate stores per domain (order book, chart, heatmap, liquidity, connection, instrument)
- Performance: Selective subscriptions prevent unnecessary re-renders

**Rendering:**
- **HTML5 Canvas API** - Custom rendering for all visualizations
- Pattern: `requestAnimationFrame` with throttling (process all data, render at 60fps)
- Context options: `{ alpha: false, desynchronized: true }` for maximum performance

**WebSocket:**
- **Native WebSocket API** - Direct browser implementation
- Custom reconnection logic with exponential backoff: 1s, 2s, 4s, 8s, 16s, max 30s
- Unlimited retry attempts (reconnect until app closes)

**Styling:**
- **CSS Modules** - Scoped styles, built into Vite
- Zero runtime overhead, standard CSS syntax
- Used only for minimal DOM controls (search bar, status indicator, timeframe selector)

**Testing:**
- **Vitest 1.x** - Unit and component tests (Vite-native)
- **React Testing Library 14.x** - Component behavior tests
- **Playwright 1.x** - E2E tests including WebSocket flows

**Utilities:**
- **date-fns 4.1.0** - Date formatting (12-hour time requirement FR13)
- **Prettier 3.x** - Code formatting consistency across AI agents

### Integration Points

**Tradovate Level 2 WebSocket:**
- **Endpoint:** (from Tradovate documentation in Story 1.3)
- **Authentication:** OAuth/API key (determined in Story 1.2)
- **Message Format:** JSON with price levels and volumes
- **Update Frequency:** 100+ messages/second potential
- **Heartbeat:** Ping/pong to maintain connection

**Data Flow:**
```
Tradovate WebSocket
    ↓
Parse & Validate (services/validation.ts)
    ↓
Update Zustand Stores (immediate)
    ↓
Trigger RAF if not pending
    ↓
Batch Render (60fps max)
    ↓
Canvas Drawing (rendering/*)
```

**Component Communication:**
- Components subscribe to Zustand stores: `const data = useStore(selector)`
- Canvas components use refs: `const canvasRef = useRef<HTMLCanvasElement>(null)`
- No prop drilling - stores provide global state access

---

## Implementation Patterns

### Naming Conventions

**Files:**
- Components: `PascalCase.tsx` (e.g., `ChartCanvas.tsx`)
- Hooks: `camelCase.ts` with `use` prefix (e.g., `useWebSocket.ts`)
- Utilities: `camelCase.ts` (e.g., `circularBuffer.ts`)
- Stores: `camelCase.ts` with `Store` suffix (e.g., `orderBookStore.ts`)
- CSS Modules: `ComponentName.module.css`
- Types: `camelCase.ts` (e.g., `orderBook.ts`)
- Tests: `*.test.ts` or `*.spec.ts` (colocated with source)

**Variables/Functions:**
- `camelCase` for variables and functions
- `PascalCase` for components and classes
- `UPPER_SNAKE_CASE` for constants
- Boolean variables: `is`, `has`, `should` prefixes (e.g., `isConnected`, `hasData`)

**Types/Interfaces:**
- `PascalCase` for interfaces and types
- Interface names: descriptive, no `I` prefix (e.g., `OrderBookLevel` not `IOrderBookLevel`)

### Code Organization

**Component Structure:**
```typescript
// Imports (grouped: React, libraries, local)
import React, { useRef, useEffect } from 'react';
import { useOrderBookStore } from '@/stores/orderBookStore';
import styles from './Component.module.css';

// Types
interface Props {
  width: number;
  height: number;
}

// Component
export function Component({ width, height }: Props) {
  // Refs first
  const canvasRef = useRef<HTMLCanvasElement>(null);
  
  // Store subscriptions
  const data = useOrderBookStore((state) => state.bids);
  
  // Effects
  useEffect(() => {
    // ...
  }, [dependencies]);
  
  // Event handlers
  const handleClick = () => {
    // ...
  };
  
  // Render
  return (
    <canvas ref={canvasRef} className={styles.canvas} />
  );
}
```

**Store Structure:**
```typescript
interface StoreState {
  // State shape
  data: Map<number, number>;
  isLoading: boolean;
}

interface StoreActions {
  // Actions
  updateData: (price: number, volume: number) => void;
  reset: () => void;
}

export const useStore = create<StoreState & StoreActions>((set, get) => ({
  // Initial state
  data: new Map(),
  isLoading: false,
  
  // Actions
  updateData: (price, volume) => set((state) => ({
    data: new Map(state.data).set(price, volume)
  })),
  
  reset: () => set({ data: new Map(), isLoading: false })
}));
```

### Error Handling

**Pattern: Try-Catch with Logging and Recovery**

```typescript
// WebSocket message handling
wsSocket.onmessage = (event) => {
  try {
    const msg = JSON.parse(event.data);
    
    // Validate (Story 5.4)
    if (!isValidOrderBookUpdate(msg)) {
      console.warn('[DATA] Invalid message', msg);
      return; // Discard and continue
    }
    
    // Update state immediately
    useOrderBookStore.getState().updateLevel(msg);
    
  } catch (error) {
    console.error('[WS] Parse error', error);
    // Continue processing - don't crash
  }
};

// Canvas rendering
function render() {
  try {
    drawChart(ctx, data);
  } catch (error) {
    console.error('[RENDER] Draw error', error);
    // Attempt recovery on next frame
  }
}
```

**Rules:**
- **Never throw** in: rendering loops, WebSocket handlers, state updates
- **Always log** errors with structured tags: `[WS]`, `[DATA]`, `[RENDER]`, `[STORE]`
- **Graceful degradation:** Show last known data, continue operation where possible
- **User feedback:** Toast notifications for critical errors (connection lost, invalid instrument)

### Logging Strategy

**Structured Logging with Tags:**

```typescript
// Connection events
console.info('[WS] Connected to Tradovate');
console.warn('[WS] Connection lost, reconnecting...');
console.error('[WS] Authentication failed', error);

// Data processing
console.info('[DATA] Order book snapshot received');
console.warn('[DATA] Invalid price level, discarding');
console.error('[DATA] Validation failed', error);

// Rendering
console.info('[RENDER] Canvas initialized');
console.warn('[RENDER] High frame time detected: 25ms');
console.error('[RENDER] Canvas context lost', error);

// Performance monitoring
console.time('[PERF] Order book update');
// ... processing ...
console.timeEnd('[PERF] Order book update');

// Store updates
console.info('[STORE] Liquidity thresholds recalculated', thresholds);
```

**Log Tags:**
- `[WS]` - WebSocket events
- `[DATA]` - Data parsing and validation
- `[RENDER]` - Canvas rendering
- `[STORE]` - Zustand state updates
- `[PERF]` - Performance measurements

**Levels:**
- `console.info` - Normal operations, milestones
- `console.warn` - Recoverable issues, degraded state
- `console.error` - Errors requiring attention

---

## Data Architecture

### Order Book Structure

```typescript
interface OrderBookLevel {
  price: number;        // Always a number, never null/undefined
  volume: number;       // Always positive integer
  side: 'bid' | 'ask'; // Strict union type
  timestamp: number;    // Unix timestamp milliseconds
}

// Storage: Map for O(1) lookups
type OrderBookMap = Map<number, number>; // price → volume

// Store
interface OrderBookStore {
  bids: OrderBookMap;
  asks: OrderBookMap;
  lastUpdate: number;
  
  updateLevel: (side: 'bid' | 'ask', price: number, volume: number) => void;
  reset: () => void;
}
```

### Candlestick Data

```typescript
interface Candle {
  timestamp: number;  // Candle open time (Unix ms)
  open: number;
  high: number;
  low: number;
  close: number;
  volume: number;
  timeframe: Timeframe; // '1m' | '2m' | '5m' | '15m' | '30m' | '1h' | '4h' | '1d'
}

// Storage: Array sorted by timestamp (ascending)
type CandleArray = Candle[];
```

### Heatmap History (Circular Buffer)

```typescript
interface HeatmapSnapshot {
  timestamp: number;
  priceMap: Map<number, number>; // price → volume intensity
}

class CircularBuffer<T> {
  private buffer: T[];
  private capacity: number;
  private head: number;
  
  constructor(capacity: number) {
    this.buffer = new Array(capacity);
    this.capacity = capacity;
    this.head = 0;
  }
  
  push(item: T): void {
    this.buffer[this.head] = item;
    this.head = (this.head + 1) % this.capacity;
  }
  
  toArray(): T[] {
    // Return in chronological order
    return [
      ...this.buffer.slice(this.head),
      ...this.buffer.slice(0, this.head)
    ].filter(Boolean);
  }
}

// Usage
const heatmapHistory = new CircularBuffer<HeatmapSnapshot>(1800); // 30 min at 1 update/sec
```

### Liquidity Thresholds

```typescript
interface LiquidityThreshold {
  yellow: number;  // 2x average volume
  orange: number;  // 5x average volume
  red: number;     // 10x average volume
  averageVolume: number;
  sampleSize: number;
  lastCalculated: number;
}

interface DetectedLiquidity {
  price: number;
  volume: number;
  side: 'bid' | 'ask';
  tier: 'yellow' | 'orange' | 'red';
  timestamp: number;
}
```

### Tradovate WebSocket Messages

```typescript
// Incoming message types (adjust based on actual Tradovate API)
interface TradovateL2Update {
  type: 'snapshot' | 'update';
  timestamp: number;
  instrument: string;
  bids: Array<[price: number, volume: number]>;
  asks: Array<[price: number, volume: number]>;
}

interface TradovateAuthMessage {
  type: 'auth';
  token: string;
}

interface TradovatePingMessage {
  type: 'ping';
  timestamp: number;
}

type TradovateMessage = 
  | TradovateL2Update 
  | TradovateAuthMessage 
  | TradovatePingMessage;
```

---

## API Contracts

### WebSocket API (Tradovate)

**Connection:**
```typescript
const ws = new WebSocket('wss://api.tradovate.com/v1/websocket'); // Example URL

ws.onopen = () => {
  // Send authentication
  ws.send(JSON.stringify({
    type: 'auth',
    token: process.env.TRADOVATE_TOKEN
  }));
};

ws.onmessage = (event) => {
  const message: TradovateMessage = JSON.parse(event.data);
  // Handle message types
};
```

**Subscription:**
```typescript
// Subscribe to Level 2 data for instrument
ws.send(JSON.stringify({
  type: 'subscribe',
  channel: 'marketdata.level2',
  instrument: 'ESH25' // E-mini S&P 500 March 2025
}));
```

**Unsubscription:**
```typescript
// Unsubscribe when switching instruments
ws.send(JSON.stringify({
  type: 'unsubscribe',
  channel: 'marketdata.level2',
  instrument: 'ESH25'
}));
```

**Heartbeat:**
```typescript
// Send ping every 30 seconds to keep connection alive
setInterval(() => {
  if (ws.readyState === WebSocket.OPEN) {
    ws.send(JSON.stringify({ type: 'ping' }));
  }
}, 30000);
```

---

## Security Architecture

**Credential Management:**
- Tradovate API credentials stored in `.env.local` (gitignored)
- Never hardcode credentials in source code
- Use environment variables: `import.meta.env.VITE_TRADOVATE_TOKEN`

**Example `.env.local`:**
```bash
VITE_TRADOVATE_USERNAME=your_username
VITE_TRADOVATE_PASSWORD=your_password
VITE_TRADOVATE_TOKEN=your_api_token
VITE_TRADOVATE_WS_URL=wss://api.tradovate.com/v1/websocket
```

**Data Validation (Story 5.4):**
```typescript
function isValidOrderBookUpdate(msg: unknown): msg is TradovateL2Update {
  if (typeof msg !== 'object' || msg === null) return false;
  
  const m = msg as any;
  
  // Type checks
  if (typeof m.timestamp !== 'number') return false;
  if (typeof m.instrument !== 'string') return false;
  if (!Array.isArray(m.bids) || !Array.isArray(m.asks)) return false;
  
  // Price/volume validation
  const validateLevels = (levels: any[]) => levels.every(([p, v]) => 
    typeof p === 'number' && 
    typeof v === 'number' && 
    !isNaN(p) && 
    !isNaN(v) && 
    v >= 0
  );
  
  if (!validateLevels(m.bids) || !validateLevels(m.asks)) return false;
  
  // Sanity checks
  const maxBid = Math.max(...m.bids.map(([p]) => p));
  const minAsk = Math.min(...m.asks.map(([p]) => p));
  if (maxBid >= minAsk) {
    console.warn('[DATA] Invalid order book: bid >= ask', { maxBid, minAsk });
    return false;
  }
  
  return true;
}
```

**No External APIs:**
- This is a pure client-side application
- No backend server required
- No user data storage or transmission
- Personal use only (per PRD)

---

## Performance Considerations

### Real-Time Data Pipeline (100+ updates/sec)

**Pattern: Hybrid Processing**

```typescript
// Immediate state update (no data loss)
wsSocket.onmessage = (event) => {
  const msg = parseMessage(event.data);
  
  // Update Zustand store immediately
  useOrderBookStore.getState().updateLevel(msg);
  
  // Trigger render if not already pending
  scheduleRender();
};

// Batched rendering (60fps throttle)
let rafId: number | null = null;

function scheduleRender() {
  if (rafId !== null) return; // Already scheduled
  
  rafId = requestAnimationFrame(() => {
    // Get latest state
    const orderBook = useOrderBookStore.getState();
    const chartData = useChartStore.getState();
    const heatmapData = useHeatmapStore.getState();
    
    // Render all visualizations
    renderChart(chartData);
    renderHeatmap(heatmapData);
    renderLiquidityLines(orderBook);
    
    rafId = null;
  });
}
```

**Result:**
- ✅ Process ALL 100+ updates/second (no data loss)
- ✅ Render at stable 60fps (16.67ms per frame)
- ✅ UI remains responsive during high-frequency updates

### Canvas Optimization

**Context Configuration:**
```typescript
const ctx = canvas.getContext('2d', {
  alpha: false,        // Opaque background (faster)
  desynchronized: true // Async rendering (better perf)
});
```

**Partial Redraws:**
```typescript
// Only redraw changed regions (when possible)
function renderChart(data: ChartData) {
  // Clear only the changed area
  ctx.clearRect(changeX, changeY, changeWidth, changeHeight);
  
  // Redraw only affected elements
  drawChangedCandles(ctx, changedCandles);
}
```

**Off-Screen Canvas:**
```typescript
// Pre-render static elements (grid, axes) to off-screen canvas
const gridCanvas = document.createElement('canvas');
const gridCtx = gridCanvas.getContext('2d');
drawGrid(gridCtx); // Draw once

// Composite on main canvas each frame (fast)
function render() {
  ctx.drawImage(gridCanvas, 0, 0); // Blit pre-rendered grid
  drawDynamicElements(ctx);         // Draw changing data
}
```

### Memory Management

**Circular Buffer for Heatmap (Story 3.3):**
- Fixed capacity (e.g., 1800 snapshots for 30 min history)
- Old data automatically discarded
- Prevents unbounded memory growth during 8+ hour sessions (NFR4)

**Order Book Cleanup:**
```typescript
// Remove price levels with zero volume
function cleanOrderBook(book: OrderBookMap): void {
  for (const [price, volume] of book.entries()) {
    if (volume === 0) {
      book.delete(price);
    }
  }
}
```

**Instrument Switching (Story 6.2):**
```typescript
// Clear all state when switching instruments
function switchInstrument(newInstrument: string): void {
  useOrderBookStore.getState().reset();
  useChartStore.getState().reset();
  useHeatmapStore.getState().reset();
  useLiquidityStore.getState().reset();
  
  // Subscribe to new instrument
  subscribeToInstrument(newInstrument);
}
```

### Performance Targets (from NFRs)

| Requirement | Target | Strategy |
| ----------- | ------ | -------- |
| NFR1: Data update latency | <100ms | Immediate Zustand update, batched render |
| NFR2: UI interaction response | <50ms | CSS Modules (no runtime), optimized event handlers |
| NFR3: Handle 100+ updates/sec | 100+/sec | RAF throttling, efficient Canvas drawing |
| NFR4: 8+ hour memory stability | Stable | Circular buffer, Map cleanup, state reset on switch |
| NFR5: Instrument switch | <2 seconds | Clear state, fast WebSocket re-subscribe |

---

## Deployment Architecture

**Build for Production:**
```bash
npm run build
```

**Output:**
- `dist/` folder with optimized static files
- HTML, JS (minified, tree-shaken), CSS (minified)
- Total bundle size target: <200KB (excluding Canvas rendering code)

**Hosting Options:**
- **Local:** Open `dist/index.html` in browser
- **Static Host:** Vercel, Netlify, GitHub Pages (if desired)
- **Desktop App (Future):** Electron wrapper (not in MVP scope)

**Environment-Specific Builds:**
- Development: `npm run dev` (Vite dev server with HMR)
- Production: `npm run build` (optimized, minified)

**No Server Required:**
- Pure client-side application
- WebSocket connects directly to Tradovate from browser

---

## Development Environment

### Prerequisites

- **Node.js:** v18+ (LTS recommended)
- **npm:** v9+ (comes with Node.js)
- **Modern Browser:** Chrome, Firefox, or Edge (latest 2 versions)
- **Tradovate Account:** With Level 2 market data subscription
- **Tradovate API Credentials:** Username, password, API token

### Setup Commands

```bash
# 1. Initialize project (Story 1.1)
npm create vite@latest backtesting-heatmap -- --template react-ts
cd backtesting-heatmap

# 2. Install dependencies
npm install zustand date-fns

# 3. Install dev dependencies
npm install -D prettier vitest @testing-library/react @testing-library/user-event jsdom @playwright/test

# 4. Create environment file
cp .env.example .env.local
# Edit .env.local with your Tradovate credentials

# 5. Configure TypeScript (edit tsconfig.json)
# Set "strict": true, "noUncheckedIndexedAccess": true

# 6. Configure Prettier (create .prettierrc)
echo '{
  "semi": true,
  "singleQuote": true,
  "tabWidth": 2,
  "trailingComma": "es5"
}' > .prettierrc

# 7. Start development server
npm run dev
```

### Development Workflow

```bash
# Run dev server
npm run dev

# Run type checking
npm run type-check

# Run linter
npm run lint

# Format code
npm run format

# Run unit tests
npm run test

# Run E2E tests
npm run test:e2e

# Build for production
npm run build

# Preview production build
npm run preview
```

---

## Architecture Decision Records (ADRs)

### ADR-001: Full Canvas Rendering Over Library Abstraction

**Context:** Need to display real-time candlestick chart, heatmap, and liquidity lines with <100ms latency and 100+ updates/sec.

**Decision:** Use custom Canvas API rendering instead of charting libraries (e.g., TradingView Lightweight Charts, D3.js).

**Rationale:**
- **Maximum control:** Direct pixel manipulation for optimal performance
- **No abstractions:** Library overhead avoided for high-frequency rendering
- **Unified approach:** Single rendering strategy across all visualizations
- **Learning:** Complete understanding of every frame rendered

**Trade-offs:**
- More implementation code vs using a library
- More testing required for rendering logic
- Better long-term performance and flexibility

**Status:** Accepted

---

### ADR-002: Zustand Over Redux for State Management

**Context:** Need to handle 100+ order book updates per second without re-render performance issues.

**Decision:** Use Zustand v4.x for state management instead of Redux Toolkit.

**Rationale:**
- **Lightweight:** 1.2KB vs Redux's 45KB
- **Performance:** Selective subscriptions prevent unnecessary re-renders
- **Simplicity:** Minimal boilerplate, easier for AI agents to implement consistently
- **React 18 integration:** Uses `useSyncExternalStore` under the hood

**Trade-offs:**
- Smaller ecosystem vs Redux
- Less mature DevTools vs Redux DevTools
- Sufficient for this project's needs

**Status:** Accepted

---

### ADR-003: Native WebSocket Over Socket.IO

**Context:** Need to connect to Tradovate's Level 2 WebSocket endpoint with custom reconnection logic.

**Decision:** Use native WebSocket API instead of Socket.IO client.

**Rationale:**
- **Tradovate compatibility:** Uses standard WebSocket protocol, not Socket.IO
- **Zero dependencies:** No bundle overhead
- **Custom reconnection:** Need specific exponential backoff (1s, 2s, 4s, 8s, 16s, max 30s)
- **Full control:** Understand exactly what's happening with connection

**Trade-offs:**
- Manual reconnection logic vs automatic (Socket.IO)
- More code to implement vs using a library
- Better suited to project requirements

**Status:** Accepted

---

### ADR-004: Hybrid Processing (Immediate State, Batched Render)

**Context:** Need to process 100+ updates/sec without data loss while keeping UI responsive at 60fps.

**Decision:** Update Zustand state immediately on every WebSocket message, but batch Canvas rendering using `requestAnimationFrame` throttling.

**Rationale:**
- **No data loss:** All updates processed and stored in state
- **Smooth rendering:** Cap at 60fps (16.67ms per frame) for consistent performance
- **Optimal performance:** Balance between data accuracy and visual smoothness

**Pattern:**
```typescript
// Process ALL data (immediate)
wsSocket.onmessage = (msg) => {
  store.updateData(msg); // Immediate state update
  scheduleRender();       // Throttled render
};

// Render at 60fps (batched)
let rafId = null;
function scheduleRender() {
  if (!rafId) {
    rafId = requestAnimationFrame(() => {
      render();
      rafId = null;
    });
  }
}
```

**Status:** Accepted

---

### ADR-005: Circular Buffer for Heatmap History

**Context:** Need to store 30 minutes of heatmap snapshots (1800 snapshots at 1/sec) for fixed time window (FR16) without unbounded memory growth during 8+ hour sessions (NFR4).

**Decision:** Use circular buffer with fixed capacity for heatmap history storage.

**Rationale:**
- **Memory efficiency:** Fixed size, old data automatically discarded
- **O(1) insertion:** No array shifting or resizing
- **Perfect fit:** Matches "fixed time window" requirement from FR16
- **Predictable:** Memory usage stays constant over time

**Alternative considered:** Array with `shift()`/`push()` - rejected due to O(n) shift operation on every insert.

**Status:** Accepted

---

### ADR-006: TypeScript Strict Mode for Financial Accuracy

**Context:** Financial data bugs could cause trading losses (NFR11-14: accuracy is critical).

**Decision:** Enable TypeScript strict mode and `noUncheckedIndexedAccess` for maximum type safety.

**Rationale:**
- **Catch bugs early:** Compile-time errors for potential runtime issues
- **Financial accuracy:** Extra safety for price/volume calculations
- **Explicit nullability:** Forces handling of undefined cases
- **AI agent consistency:** Strict types guide correct implementation

**Trade-offs:**
- More explicit typing required
- Slightly more verbose code
- Significantly fewer runtime errors

**Status:** Accepted

---

## Summary

This architecture provides a **high-performance, type-safe foundation** for BackTestingHeatMap, optimized for real-time financial data visualization with <100ms latency. All decisions prioritize:

1. **Performance:** Custom Canvas rendering, RAF throttling, efficient data structures
2. **Accuracy:** TypeScript strict mode, data validation, no silent failures
3. **Reliability:** Automatic reconnection, graceful error handling, stable memory usage
4. **Maintainability:** Clear patterns, consistent naming, comprehensive testing

**Next Steps:**
1. **Validate Architecture** - Run `*validate-architecture` (optional)
2. **Solutioning Gate Check** - Run `*solutioning-gate-check` (required before implementation)
3. **Sprint Planning** - Begin Epic 1 implementation (Story 1.1: Project initialization)

---

_Generated by BMAD Decision Architecture Workflow v1.0_  
_Date: 2025-11-15_  
_For: Gat_

