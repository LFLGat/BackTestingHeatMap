# Developer Onboarding - BackTestingHeatMap

**Project:** BackTestingHeatMap  
**Owner:** Gat  
**Last Updated:** 2025-11-15  
**Status:** Architecture Complete - Ready for Implementation

---

## 🎯 Project Overview

BackTestingHeatMap is a **high-performance, real-time order book visualization tool** for futures trading. It connects to Tradovate's Level 2 market data to display:

1. **TradingView-style candlestick chart** (pan/zoom interactions)
2. **Blue intensity heatmap** (order flow over time)
3. **Horizontal liquidity lines** (yellow/orange/red) - **THE KEY FEATURE**

This is a **personal tool** for second monitor viewing while trading. No trade execution - pure visualization with <100ms latency.

---

## 📚 Essential Reading (In Order)

To get fully caught up on this project, read these documents in sequence:

### 1. **Brainstorming Session** (`docs/brainstorming-session-results-2025-11-15.md`)
- **Why read:** Understand the user's vision, feature priorities, and key insights
- **Key takeaways:**
  - Liquidity lines are THE feature (everything supports this)
  - Safety-first design (prevent misreading data)
  - TradingView-style UX patterns
  - ICT backtesting as future vision (not MVP)
- **Time:** 10-15 minutes

### 2. **Product Requirements Document** (`docs/PRD.md`)
- **Why read:** Complete feature specifications and success criteria
- **Key sections:**
  - Executive Summary (project essence)
  - Success Criteria (what "done" looks like)
  - MVP Scope (Phase 0 features only)
  - 38 Functional Requirements (FR1-FR38)
  - 21 Non-Functional Requirements (NFR1-NFR21)
- **Time:** 15-20 minutes

### 3. **Epic Breakdown** (`docs/epics.md`)
- **Why read:** All 34 implementation stories with acceptance criteria
- **Structure:**
  - Epic 1: Foundation & Infrastructure (6 stories)
  - Epic 2: Price Chart Visualization (8 stories)
  - Epic 3: Order Book Heatmap Display (5 stories)
  - Epic 4: Horizontal Liquidity Lines (6 stories) ← THE KEY FEATURE
  - Epic 5: Connection Status & Data Trust (5 stories)
  - Epic 6: Instrument Selection & Management (4 stories)
- **Time:** 20-30 minutes

### 4. **Architecture Document** (`docs/architecture.md`)
- **Why read:** ALL technical decisions AI agents must follow
- **Critical sections:**
  - Technology Stack (Vite + React + TypeScript + Zustand + Canvas)
  - Project Structure (where every file goes)
  - Implementation Patterns (naming, error handling, Canvas, state)
  - Data Architecture (order book, circular buffer, thresholds)
  - Architecture Decision Records (ADRs - why decisions were made)
- **Time:** 30-40 minutes

### 5. **Workflow Status** (`docs/bmm-workflow-status.yaml`)
- **Why read:** Know exactly where we are in the process
- **Current status:**
  - ✅ Phase 0: Discovery (brainstorming)
  - ✅ Phase 1: Planning (PRD, epics)
  - ✅ Phase 2: Solutioning (architecture) ← **YOU ARE HERE**
  - ⏳ Phase 3: Implementation (not started)

---

## 🚀 Quick Start Commands

**To catch up and start working:**

```bash
# 1. Read the essential documents (in order above)
# 2. Understand the current status
# 3. If ready to implement, start here:

# Initialize project (Story 1.1)
npm create vite@latest backtesting-heatmap -- --template react-ts
cd backtesting-heatmap

# Install dependencies
npm install zustand date-fns

# Install dev dependencies
npm install -D prettier vitest @testing-library/react @testing-library/user-event jsdom @playwright/test

# Create environment file
cp .env.example .env.local
# Edit .env.local with Tradovate credentials

# Start development
npm run dev
```

---

## 🎯 Current Status Summary

**Completed Workflows:**
- ✅ Brainstorming (Analyst Mary)
- ✅ PRD Creation (PM)
- ✅ Epic & Story Breakdown (PM)
- ✅ Architecture Design (Architect Winston)

**Next Required Workflow:**
- ⏳ **Solutioning Gate Check** (Architect Winston)
  - Command: `@bmad/bmm/agents/architect` then `*solutioning-gate-check`
  - Validates architecture completeness before implementation
  - Must pass before starting Story 1.1

**Next Recommended Workflow (Optional):**
- ⏳ Test Design (TEA Agent)
  - Command: `@bmad/bmm/agents/tea` then `*test-design`
  - Defines test strategy for critical paths
  - Especially important for financial accuracy (liquidity calculations, data validation)

**After Gate Check:**
- 🎬 Start Implementation with Dev Agent
  - Command: `@bmad/bmm/agents/dev` then `*dev-story`
  - Begin with Story 1.1: Project Initialization & Build Setup

---

## 📋 Key Architectural Decisions (Quick Reference)

**Technology Stack:**
```yaml
Framework: Vite + React 18+ + TypeScript 5+ (strict mode)
State: Zustand 4.x (high-frequency updates)
Rendering: Custom Canvas API (full control, <100ms latency)
WebSocket: Native browser API (direct Tradovate connection)
Styling: CSS Modules (zero runtime overhead)
Testing: Vitest + React Testing Library + Playwright
Date/Time: date-fns 4.1.0 (12-hour format requirement)
Code Quality: Prettier + ESLint
```

**Performance Pattern:**
- **Data Pipeline:** Immediate Zustand state update + batched 60fps Canvas render
- **Order Book:** Map<price, volume> for O(1) lookups
- **Heatmap History:** Circular Buffer (fixed memory, 30min window)

**Project Structure:**
```
src/
├── components/      # React UI (minimal DOM)
├── stores/          # Zustand state (6 domain stores)
├── services/        # Tradovate WebSocket integration
├── rendering/       # Canvas drawing engines
├── utils/           # Shared utilities (circular buffer, formatters)
├── types/           # TypeScript definitions
└── hooks/           # Custom React hooks
```

---

## 🎨 The Key Feature (Remember This!)

**Horizontal Liquidity Lines (Yellow/Orange/Red):**
- This is THE feature that makes the tool valuable
- Everything else exists to support these lines
- Auto-detect thresholds based on ticker's average volume:
  - Yellow = 2x average (medium liquidity)
  - Orange = 5x average (bigger liquidity)
  - Red = 10x average (huge liquidity walls)
- These lines must be instantly visible from 2-3 feet away
- Epic 4 (6 stories) is dedicated to this feature

---

## 📊 Epic Implementation Order

**MUST implement in order (dependencies):**

1. **Epic 1: Foundation** (Stories 1.1-1.6)
   - Project setup, Tradovate auth, WebSocket, reconnection, data parsing
   - **Why first:** Everything depends on this infrastructure

2. **Epic 2: Price Chart** (Stories 2.1-2.8)
   - Candlestick rendering, pan/zoom, timeframe selector, crosshair
   - **Why second:** Provides price context for heatmap and lines

3. **Epic 3: Order Book Heatmap** (Stories 3.1-3.5)
   - Canvas layer, volume-to-color conversion, fixed time window, real-time updates
   - **Why third:** Foundation for liquidity line detection

4. **Epic 4: Liquidity Lines** (Stories 4.1-4.6) ⭐ **KEY FEATURE**
   - Volume sampling, threshold calculation, detection, rendering, labels
   - **Why fourth:** Depends on working heatmap and order book data

5. **Epic 5: Connection Status** (Stories 5.1-5.5)
   - Status indicator, stale data overlay, validation, error handling
   - **Why fifth:** Safety layer on top of working visualizations

6. **Epic 6: Instrument Selection** (Stories 6.1-6.4)
   - Search UI, instrument switching, state isolation
   - **Why last:** Adds flexibility to working single-instrument app

---

## 🔍 Critical Non-Functional Requirements

**Performance (Must Meet):**
- NFR1: Data updates display within **100ms** of receiving Level 2 feed
- NFR2: UI interactions respond within **50ms**
- NFR3: Handle **100+ updates/second** without visible lag
- NFR4: Memory stable during **8+ hour** trading sessions

**Accuracy (Financial Data - Zero Tolerance):**
- NFR11: Order book data must accurately reflect Tradovate feed (no transformation errors)
- NFR12: Liquidity threshold calculations must be mathematically correct
- NFR13: Price levels display with tick-accurate precision

**Reliability:**
- NFR6: Auto-reconnect within **3 seconds** of connection loss
- NFR7: Display last known data during reconnection (don't clear screen)
- NFR8: Handle malformed data without crashing

---

## 🛠️ Implementation Patterns (Must Follow)

**Naming Conventions:**
- Components: `PascalCase.tsx` (e.g., `ChartCanvas.tsx`)
- Hooks: `camelCase.ts` with `use` prefix (e.g., `useWebSocket.ts`)
- Stores: `camelCase.ts` with `Store` suffix (e.g., `orderBookStore.ts`)
- CSS Modules: `ComponentName.module.css`
- Variables: `camelCase`, Boolean: `is/has/should` prefix

**Error Handling:**
```typescript
try {
  // risky operation
} catch (error) {
  console.error('[TAG] Description', error);
  // Continue processing - never crash
}
```

**Canvas Setup:**
```typescript
const ctx = canvas.getContext('2d', {
  alpha: false,        // Faster
  desynchronized: true // Better perf
});
```

**State Updates (Zustand):**
```typescript
// Immutable updates
set((state) => ({
  data: new Map(state.data).set(key, value)
}));
```

**WebSocket Pattern:**
```typescript
wsSocket.onmessage = (event) => {
  try {
    const msg = JSON.parse(event.data);
    if (!isValid(msg)) return; // Discard invalid
    
    useStore.getState().update(msg); // Immediate
    scheduleRender(); // Batched at 60fps
  } catch (error) {
    console.error('[WS] Parse error', error);
  }
};
```

---

## 🧪 Testing Strategy

**Unit Tests (Vitest):**
- Liquidity threshold calculations (Story 4.1, 4.2) - **Math must be correct**
- Order book data parsing (Story 1.5) - **Financial accuracy**
- Data validation logic (Story 5.4) - **Prevent bad data**
- Coverage: **90%+** for critical paths

**Component Tests (React Testing Library):**
- Connection status indicator updates
- Timeframe selector state management
- Instrument search functionality
- Coverage: **70%+** for UI components

**E2E Tests (Playwright):**
- WebSocket connection flow (mock Tradovate server)
- Full data pipeline (WebSocket → State → Rendering)
- Reconnection logic (exponential backoff validation)
- Performance benchmarks (<100ms latency check)

---

## 🚨 Common Pitfalls to Avoid

1. **Don't use charting libraries** - We chose custom Canvas for maximum control
2. **Don't use Redux** - We chose Zustand for performance
3. **Don't use Socket.IO** - Tradovate uses native WebSocket
4. **Don't throw errors in:** rendering loops, WebSocket handlers, state updates
5. **Don't skip validation** - Financial data errors can cause trading losses
6. **Don't ignore the fixed time window** - Heatmap must NOT zoom with chart (safety feature)
7. **Don't skip TypeScript strict mode** - Accuracy is critical
8. **Don't forget the 60fps throttle** - Process all data, render at 60fps

---

## 📞 Getting Help

**If you're stuck:**

1. **Re-read the architecture document** - All patterns are documented
2. **Check the epic stories** - Detailed acceptance criteria for each feature
3. **Review ADRs** - Understand why decisions were made
4. **Check PRD NFRs** - Performance/accuracy requirements explain constraints

**Key documents for specific topics:**
- **WebSocket issues:** Architecture > API Contracts > WebSocket API
- **Canvas rendering:** Architecture > Performance Considerations
- **State management:** Architecture > Data Architecture
- **Testing:** Architecture > Development Environment
- **Error handling:** Architecture > Implementation Patterns

---

## 🎬 Starting Implementation (Step-by-Step)

**When you're ready to code:**

1. **Verify solutioning gate check passed**
   - If not, run: `@bmad/bmm/agents/architect` → `*solutioning-gate-check`

2. **Switch to Dev Agent:**
   ```
   @bmad/bmm/agents/dev
   ```

3. **Start Story 1.1:**
   ```
   *dev-story
   ```
   - Agent will prompt for epic/story number
   - Enter: Epic 1, Story 1.1
   - Follow the story acceptance criteria exactly

4. **Work through stories in order:**
   - Complete all of Epic 1 before starting Epic 2
   - Mark stories complete in workflow status as you go
   - Run tests for each story before marking complete

---

## 📝 Workflow Commands Reference

**Architect Agent:**
```bash
@bmad/bmm/agents/architect

*workflow-status          # Check current progress
*create-architecture      # Create/update architecture (DONE)
*validate-architecture    # Validate architecture completeness (optional)
*solutioning-gate-check   # Required before implementation
```

**Dev Agent:**
```bash
@bmad/bmm/agents/dev

*dev-story               # Implement a story
*code-review             # Review completed code
*correct-course          # Fix issues or change direction
```

**Scrum Master Agent:**
```bash
@bmad/bmm/agents/sm

*sprint-planning         # Plan implementation sprint
*retrospective           # Review completed sprint
```

**TEA (Test Engineer) Agent:**
```bash
@bmad/bmm/agents/tea

*test-design             # Design test strategy (recommended before implementation)
```

---

## 🎯 Success Criteria Reminder

**You'll know the project is successful when:**

1. **Instant liquidity visibility** - Yellow/orange/red lines are clearly visible and accurate
2. **Data trust** - Connection status is always clear (green dot = live, red = stale)
3. **Performance meets needs** - Updates fast enough (<100ms) that tool never lags
4. **Universal contract support** - Works with ES, NQ, or any futures contract
5. **Daily usage** - Tool runs on second monitor during every trading session

**Ultimate Success:** User makes better trading decisions because they can see order flow patterns that were previously invisible.

---

## 🔄 Session Restart Protocol

**If you're starting a fresh session (new context window):**

1. **Read this document first** (you're already doing it! ✅)
2. **Read the 4 essential documents** (brainstorming, PRD, epics, architecture)
3. **Check workflow status** (`docs/bmm-workflow-status.yaml`)
4. **Review recent git commits** (see what's been implemented)
5. **Check current epic/story** (where you left off)
6. **Load appropriate agent** (probably Dev Agent if implementing)
7. **Continue from where you left off**

**Quick catch-up prompt:**
```
I'm continuing work on BackTestingHeatMap. I've read DEVELOPER_ONBOARDING.md, 
PRD.md, epics.md, and architecture.md. 

Current status: [Epic X, Story Y]
Last completed: [Previous story]

Please help me continue implementation from here.
```

---

## 📊 Project Metrics (Track Progress)

**Epic Completion:**
- [ ] Epic 1: Foundation & Infrastructure (0/6 stories)
- [ ] Epic 2: Price Chart Visualization (0/8 stories)
- [ ] Epic 3: Order Book Heatmap Display (0/5 stories)
- [ ] Epic 4: Horizontal Liquidity Lines (0/6 stories) ⭐
- [ ] Epic 5: Connection Status & Data Trust (0/5 stories)
- [ ] Epic 6: Instrument Selection & Management (0/4 stories)

**Total Progress:** 0/34 stories (0%)

**Estimated Completion:** ~2-4 weeks (8-16 full coding sessions)

---

## 🎓 Learning Resources

**If you need background on technologies:**

- **Vite:** https://vitejs.dev/guide/
- **React 18:** https://react.dev/learn
- **TypeScript:** https://www.typescriptlang.org/docs/
- **Zustand:** https://docs.pmnd.rs/zustand/getting-started/introduction
- **Canvas API:** https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API
- **WebSocket API:** https://developer.mozilla.org/en-US/docs/Web/API/WebSocket
- **date-fns:** https://date-fns.org/docs/Getting-Started
- **Vitest:** https://vitest.dev/guide/
- **Playwright:** https://playwright.dev/docs/intro

**Trading Concepts:**
- **Order Book:** Bids (buy orders) and Asks (sell orders) at different price levels
- **Level 2 Data:** Full order book depth (vs Level 1 which is just best bid/ask)
- **Liquidity:** Resting orders waiting to be filled
- **Bookmap:** Visual representation of order book over time

---

## 🏁 You're Ready!

You now have everything you need to:
- ✅ Understand the project vision and priorities
- ✅ Know the complete technical architecture
- ✅ Follow the implementation patterns consistently
- ✅ Build each story with confidence
- ✅ Meet all performance and accuracy requirements

**Remember:** The liquidity lines (yellow/orange/red) are THE feature. Everything else supports making those lines visible, trustworthy, and actionable.

**Good luck, and happy coding! 🚀**

---

_Last Updated: 2025-11-15_  
_Generated for: Gat_  
_Next Update: After solutioning gate check or first story completion_

