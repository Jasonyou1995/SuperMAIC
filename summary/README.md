Done. Here's what I created for you:

**Branch:** `docs/architecture-summary`  
**File:** `summary/index.html` (1,080 lines, fully self-contained)

The document is a comprehensive, private architecture specification that captures SuperMAIC's entire under-the-hood mechanism in a single offline-readable HTML file with dark theme styling, sidebar navigation, and collapsible sections.

### What's Inside

| Section | Coverage |
|---|---|
| **Overview & Tech Stack** | Next.js 16, React 19, TypeScript 5, Tailwind 4, LangGraph, Zustand, dependencies |
| **Architecture** | MPA/SPA hybrid structure, App Router routes, middleware (HMAC access code), state management (7 Zustand stores) |
| **Frontend** | Component hierarchy, 4 scene renderers (slide/quiz/interactive/PBL), PPTist fork details, chat & roundtable, agent UI |
| **Backend** | All ~30 API endpoints with methods & purposes, SSRF protection, model resolution, unified response format |
| **Core Logic** | 2-stage generation pipeline → LangGraph director graph → Playback state machine → Action engine → AI layer → TTS/ASR → Media generation → Export system |
| **Data Models** | Complete TypeScript reference for `Stage`, `Scene`, `Action` (20 types), `PPTElement` (10 types), `WidgetConfig` (5 types) |
| **Data Flows** | ASCII diagrams showing generation → playback → live discussion flows |
| **Configuration** | All 13 config files (animations, charts, shapes, themes, hotkeys, etc.) |
| **Integrations** | 18+ LLM providers, 9 TTS, 4 ASR, 7 image, 7 video, 2 search, PDF parsers, OpenClaw |
| **Security** | Access code, SSRF, path traversal, CSP, local network guards |
| **Deployment** | Vercel, Docker, complete env var catalog |
| **Testing** | Vitest suite, Playwright E2E, LLM eval harness (outline-language, whiteboard-layout) |
| **Patterns** | 9 key design patterns with file references |
| **Appendix** | Complete directory map with descriptions |

You can open `summary/index.html` in any browser to study the architecture for your rebuild and private packaging effort.