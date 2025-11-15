# Quick Reference - BackTestingHeatMap

**Owner:** Gat | **Status:** Architecture Complete | **Date:** 2025-11-15

---

## 🚀 Quick Resume Commands

```bash
# To catch up and continue
"Read docs/DEVELOPER_ONBOARDING.md and help me continue from where we left off."

# To run gate check (next step)
@bmad/bmm/agents/architect
*solutioning-gate-check

# To start implementation (after gate check)
@bmad/bmm/agents/dev
*dev-story
# Then: Epic 1, Story 1.1
```

---

## 📚 Essential Docs (Read in Order)

1. `docs/DEVELOPER_ONBOARDING.md` ⭐ **START HERE**
2. `docs/PRD.md` - 38 FRs, 21 NFRs
3. `docs/epics.md` - 34 stories
4. `docs/architecture.md` - All tech decisions

---

## 🎯 The Project in 30 Seconds

**What:** Real-time order book visualization for futures trading  
**Key Feature:** Horizontal liquidity lines (yellow/orange/red)  
**Performance:** <100ms latency, 100+ updates/sec  
**Tech:** Vite + React + TypeScript + Zustand + Canvas  

**Current Status:** Architecture done, ready for gate check

---

## 📊 Progress

- ✅ Brainstorming
- ✅ PRD  
- ✅ Epics (34 stories)
- ✅ Architecture
- ⏳ Gate Check (next)
- 🎬 Implementation (after gate check)

**Stories Complete:** 0/34 (0%)

---

## 🛠️ Tech Stack Quick Ref

```yaml
Framework: Vite + React 18+ + TypeScript 5+ (strict)
State: Zustand 4.x
Rendering: Custom Canvas API
WebSocket: Native browser API
Styling: CSS Modules
Testing: Vitest + RTL + Playwright
Date/Time: date-fns 4.1.0
```

---

## 🎨 The Key Feature

**Horizontal Liquidity Lines:**
- Yellow = 2x avg volume (medium)
- Orange = 5x avg volume (bigger)
- Red = 10x avg volume (huge walls)
- Auto-detect, adapt per instrument
- THE reason this tool exists

---

## 📋 Epic Order (Must Follow)

1. Foundation (6 stories) - WebSocket, auth, data
2. Chart (8 stories) - Candlesticks, pan/zoom
3. Heatmap (5 stories) - Blue intensity
4. **Liquidity Lines (6 stories)** ⭐ THE KEY FEATURE
5. Connection Status (5 stories) - Safety
6. Instrument Selection (4 stories) - Flexibility

---

## ⚡ Performance Rules

- Process ALL data immediately (Zustand)
- Render at 60fps only (requestAnimationFrame)
- Use Map for order book (O(1) lookups)
- Circular buffer for heatmap (fixed memory)
- Canvas: `{alpha: false, desynchronized: true}`

---

## 🚨 Critical Patterns

**Naming:**
- Components: `PascalCase.tsx`
- Hooks: `useCamelCase.ts`
- Stores: `camelCaseStore.ts`

**Error Handling:**
```typescript
try { ... } 
catch (error) {
  console.error('[TAG]', error);
  // Never crash, continue
}
```

**Canvas:**
```typescript
const ctx = canvas.getContext('2d', {
  alpha: false,
  desynchronized: true
});
```

---

## 🎯 NFRs to Remember

- NFR1: <100ms data latency
- NFR3: Handle 100+ updates/sec
- NFR11: Financial data accuracy (zero tolerance)
- NFR6: Reconnect within 3 seconds

---

## 🔄 Next Session Checklist

- [ ] Read DEVELOPER_ONBOARDING.md
- [ ] Review architecture.md patterns
- [ ] Check bmm-workflow-status.yaml
- [ ] Load appropriate agent
- [ ] Continue from last story

---

## 📞 Stuck? Quick Help

- **WebSocket:** architecture.md > API Contracts
- **Canvas:** architecture.md > Performance
- **State:** architecture.md > Data Architecture
- **Patterns:** architecture.md > Implementation Patterns

---

## 🎓 Key Insights

1. Liquidity lines are THE feature
2. Custom Canvas for max performance
3. Hybrid pipeline: all data, 60fps render
4. Safety-first (prevent bad trades)
5. Financial accuracy = zero tolerance

---

**Next Step:** Run `*solutioning-gate-check` then start Story 1.1

_Quick Ref v1.0 | 2025-11-15_

