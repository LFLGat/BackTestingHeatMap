# BackTestingHeatMap

A high-performance, real-time order book visualization tool for futures trading.

![Status](https://img.shields.io/badge/status-architecture%20complete-blue)
![Phase](https://img.shields.io/badge/phase-solutioning-orange)

---

## 🎯 What Is This?

BackTestingHeatMap is a **personal tool** for visualizing Tradovate Level 2 market data on a second monitor while trading. It displays:

- **Candlestick Price Chart** - TradingView-style interactions (pan, zoom, crosshair)
- **Order Book Heatmap** - Blue intensity zones showing liquidity over time
- **Horizontal Liquidity Lines** - Yellow/orange/red lines highlighting significant resting orders ⭐ **THE KEY FEATURE**

**Not a trading platform** - This is pure visualization with no trade execution.

---

## 📊 Project Status

**Current Phase:** Architecture Complete (Phase 2 of 4)

**Completed:**
- ✅ Brainstorming & Requirements Discovery
- ✅ Product Requirements Document (PRD)
- ✅ Epic & Story Breakdown (34 stories across 6 epics)
- ✅ Complete Architecture Design

**Next Steps:**
- ⏳ Solutioning Gate Check (required before implementation)
- ⏳ Test Design (recommended)
- 🎬 Begin Implementation (Story 1.1: Project Initialization)

**Progress:** 0/34 stories complete (0%)

---

## 📚 Documentation

**Start Here:**
- 📖 **[DEVELOPER_ONBOARDING.md](docs/DEVELOPER_ONBOARDING.md)** - Complete guide to get up to speed
  
**Core Documents:**
- 📋 [PRD.md](docs/PRD.md) - Product requirements (38 FRs, 21 NFRs)
- 📦 [epics.md](docs/epics.md) - All 34 implementation stories
- 🏗️ [architecture.md](docs/architecture.md) - Complete technical architecture
- 💡 [brainstorming-session-results-2025-11-15.md](docs/brainstorming-session-results-2025-11-15.md) - Project vision

**Process:**
- 🔄 [bmm-workflow-status.yaml](docs/bmm-workflow-status.yaml) - Current workflow status

---

## 🚀 Quick Start (After Solutioning Gate Check)

```bash
# 1. Initialize project
npm create vite@latest backtesting-heatmap -- --template react-ts
cd backtesting-heatmap

# 2. Install dependencies
npm install zustand date-fns

# 3. Install dev dependencies
npm install -D prettier vitest @testing-library/react @testing-library/user-event jsdom @playwright/test

# 4. Configure environment
cp .env.example .env.local
# Edit .env.local with your Tradovate credentials

# 5. Start development
npm run dev
```

---

## 🛠️ Technology Stack

- **Framework:** Vite + React 18+ + TypeScript 5+ (strict mode)
- **State Management:** Zustand 4.x (high-frequency updates)
- **Rendering:** Custom Canvas API (maximum performance)
- **WebSocket:** Native browser API (direct Tradovate connection)
- **Styling:** CSS Modules (zero runtime overhead)
- **Testing:** Vitest + React Testing Library + Playwright
- **Date/Time:** date-fns 4.1.0

---

## 📋 Epic Structure

1. **Epic 1: Foundation & Infrastructure** (6 stories)
   - WebSocket connection, authentication, data parsing

2. **Epic 2: Price Chart Visualization** (8 stories)
   - Candlestick rendering, pan/zoom, timeframe selector

3. **Epic 3: Order Book Heatmap Display** (5 stories)
   - Blue intensity heatmap, fixed time window, real-time updates

4. **Epic 4: Horizontal Liquidity Lines** (6 stories) ⭐ **KEY FEATURE**
   - Auto-detect thresholds, yellow/orange/red lines

5. **Epic 5: Connection Status & Data Trust** (5 stories)
   - Status indicator, stale data warnings, validation

6. **Epic 6: Instrument Selection & Management** (4 stories)
   - Search UI, instrument switching

---

## 🎯 Key Features

### The Liquidity Lines (THE Feature)
- **Yellow:** Medium liquidity (2x average volume)
- **Orange:** Bigger liquidity (5x average volume)
- **Red:** Huge liquidity walls (10x average volume)
- Auto-detect thresholds adapt to each instrument
- Instantly visible from 2-3 feet away

### Performance Requirements
- **<100ms** data update latency
- **<50ms** UI interaction response
- **100+ updates/second** from WebSocket
- **8+ hours** stable memory usage

### Safety Features
- Fixed heatmap time window (prevents misreading old data as current)
- Clear connection status (green = live, red = stale)
- 20% black overlay when data is stale
- Independent chart/heatmap zoom

---

## 🧑‍💻 For Developers

**New to the project?**
1. Read [DEVELOPER_ONBOARDING.md](docs/DEVELOPER_ONBOARDING.md)
2. Review [architecture.md](docs/architecture.md) for technical decisions
3. Check [epics.md](docs/epics.md) for story details

**Resuming work?**
1. Check [bmm-workflow-status.yaml](docs/bmm-workflow-status.yaml) for current status
2. Review recent git commits
3. Continue from last completed story

**Key Architectural Decisions:**
- Custom Canvas rendering (no charting libraries)
- Zustand for state (not Redux)
- Native WebSocket (not Socket.IO)
- Hybrid data pipeline (immediate state, batched render)
- Circular buffer for heatmap history

---

## 🧪 Testing Strategy

- **Unit Tests (Vitest):** 90%+ coverage for critical paths (liquidity calculations, validation)
- **Component Tests (RTL):** 70%+ coverage for UI components
- **E2E Tests (Playwright):** WebSocket flows, performance benchmarks

---

## 📞 Support

**Questions?** Review the documentation:
- Architecture decisions → [architecture.md](docs/architecture.md)
- Story acceptance criteria → [epics.md](docs/epics.md)
- Feature requirements → [PRD.md](docs/PRD.md)

---

## 🎓 Project Phases

```
✅ Phase 0: Discovery (Brainstorming)
✅ Phase 1: Planning (PRD, Epics)
✅ Phase 2: Solutioning (Architecture) ← YOU ARE HERE
⏳ Phase 3: Implementation (Not Started)
```

---

## 📝 License

Personal use only. Not for distribution or commercial use.

---

## 🙏 Acknowledgments

Built using the **BMAD (Business Model-Agile Development)** methodology:
- Brainstorming with Analyst Mary
- PRD by PM
- Architecture by Architect Winston
- Implementation with Dev Agent (upcoming)

**Powered by AI-assisted development workflows**

---

_Last Updated: 2025-11-15_  
_Owner: Gat_

