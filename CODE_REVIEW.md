# Nanobrowser - Comprehensive Code Review and Documentation

## Executive Summary

Nanobrowser is a well-engineered open-source AI web automation Chrome/Edge extension built with modern web technologies. It implements a multi-agent system architecture that enables sophisticated web automation tasks through natural language instructions.

**Version:** 0.1.7
**License:** Apache-2.0
**Repository:** github.com/nanobrowser/nanobrowser

---

## 1. Project Overview

### What is Nanobrowser?

Nanobrowser is a free alternative to OpenAI Operator that:
- Runs entirely locally in your browser (privacy-focused)
- Supports multiple LLM providers (OpenAI, Anthropic, Gemini, Ollama, Groq, Cerebras, XAI, DeepSeek)
- Uses a multi-agent system for complex web automation
- Provides an interactive side panel chat interface

### Key Features
- **Multi-Agent System**: Three specialized AI agents collaborate on tasks
- **Interactive Side Panel**: Real-time chat interface with task progress
- **Task Automation**: Natural language web automation
- **Follow-up Questions**: Contextual conversation within sessions
- **Conversation History**: Persistent chat history management
- **Multiple LLM Support**: Flexible provider/model assignment per agent

---

## 2. Architecture Overview

### 2.1 Monorepo Structure

```
nanobrowser/
├── chrome-extension/          # Core extension (background service worker)
│   ├── src/
│   │   ├── background/        # Main logic
│   │   │   ├── agent/         # Multi-agent system
│   │   │   ├── browser/       # Browser automation
│   │   │   ├── dom/           # DOM manipulation
│   │   │   ├── task/          # Task management
│   │   │   └── services/      # Additional services
│   │   └── assets/            # Icons & resources
│   └── manifest.js            # Chrome Manifest V3
│
├── pages/                     # UI Pages (React)
│   ├── side-panel/           # Main chat interface
│   ├── options/              # Settings page
│   └── content/              # Content script
│
├── packages/                  # Shared packages
│   ├── shared/               # Common utilities
│   ├── storage/              # Chrome storage abstraction
│   ├── ui/                   # UI component library
│   ├── i18n/                 # Internationalization
│   ├── schema-utils/         # Zod schema utilities
│   └── [build-tools]/        # Vite, TypeScript configs
│
└── [config files]            # turbo.json, package.json, etc.
```

### 2.2 Technology Stack

| Category | Technologies |
|----------|-------------|
| **Core** | TypeScript 5.5.4, React 18.3.1, Vite 6.3.5 |
| **AI/LLM** | LangChain (OpenAI, Anthropic, Google, Ollama, Groq, etc.) |
| **Browser** | Puppeteer Core 24.8.2, Chrome Extension Manifest V3 |
| **Validation** | Zod 3.25.58 |
| **Styling** | Tailwind CSS 3.4.17 |
| **Build** | Turbo 2.5.3 (monorepo), pnpm 9.15.1 |

---

## 3. Core Components Deep Dive

### 3.1 Multi-Agent System

The agent system (`chrome-extension/src/background/agent/`) is the heart of Nanobrowser:

#### Agent Types

| Agent | File | Purpose |
|-------|------|---------|
| **Navigator** | `agents/navigator.ts` | Executes web interactions (click, type, scroll, navigate) |
| **Planner** | `agents/planner.ts` | Creates task strategy and next steps |
| **Validator** | `agents/validator.ts` | Validates if task objectives were achieved |

#### Agent Inheritance

```
BaseAgent (abstract)
├── NavigatorAgent
├── PlannerAgent
└── ValidatorAgent
```

**BaseAgent** (`agents/base.ts:33-170`):
- Generic class with Zod schema for type-safe outputs
- Handles LLM invocation with structured output
- Supports both native structured output and manual JSON extraction
- AbortController integration for task cancellation

#### Executor (`executor.ts`)

The `Executor` class orchestrates the multi-agent workflow:

```typescript
// Simplified execution flow
1. Initialize agents with LLMs
2. Main loop (max steps):
   a. Run Planner (at planning intervals)
   b. Execute Navigator actions
   c. Run Validator (if task seems complete)
3. Handle pause/resume/cancel
4. Emit completion events
```

Key execution flow (`executor.ts:113-221`):
- Manages task lifecycle (start, fail, cancel, pause)
- Coordinates agent execution order
- Handles follow-up tasks within same session
- Implements failure recovery with retry limits

### 3.2 Action System

Actions (`agent/actions/`) define what the Navigator can do:

| Action | Description |
|--------|-------------|
| `done` | Mark task as complete |
| `search_google` | Perform Google search |
| `go_to_url` | Navigate to URL |
| `go_back` | Browser back |
| `click_element` | Click interactive element by index |
| `input_text` | Type text into input field |
| `switch_tab` | Switch to tab by ID |
| `open_tab` / `close_tab` | Tab management |
| `scroll_up` / `scroll_down` | Page scrolling |
| `scroll_to_text` | Find and scroll to text |
| `send_keys` | Keyboard input |
| `cache_content` | Store findings in memory |
| `get_dropdown_options` | Get select options |
| `select_dropdown_option` | Select dropdown value |
| `wait` | Wait for seconds |

**Action Implementation** (`builder.ts:40-106`):
- Each action has a Zod schema for validation
- Actions emit events for UI feedback
- Error handling with retry logic
- Index-based element targeting

### 3.3 Browser Automation Layer

#### BrowserContext (`browser/context.ts`)

Manages browser tab lifecycle and navigation:

```typescript
class BrowserContext {
  _attachedPages: Map<number, Page>  // Tab ID -> Page mapping
  _currentTabId: number | null

  // Key methods:
  getCurrentPage(): Page
  navigateTo(url: string): void
  openTab(url: string): Page
  switchTab(tabId: number): Page
  closeTab(tabId: number): void
  getState(useVision: boolean): BrowserState
}
```

**Features:**
- Chrome Debugger Protocol integration via Puppeteer
- URL firewall (allowlist/denylist)
- Tab event waiting with timeout
- Page attachment/detachment lifecycle
- Highlight management for visual feedback

#### Page Class (`browser/page.ts`)

Represents a single browser tab:
- DOM state retrieval
- Element interaction (click, type, scroll)
- Screenshot capture
- Viewport management
- Selector map for indexed element access

### 3.4 DOM Services

| Service | Purpose |
|---------|---------|
| `DOMService` | DOM tree building and state extraction |
| `ClickableService` | Interactive element detection |
| `HistoryService` | DOM state history tracking |
| `ViewService` | Viewport and scroll management |

**Element Indexing**: The system assigns numeric indices to interactive elements, allowing the AI to reference them in actions (e.g., "click element 5").

### 3.5 Message Management

**MessageManager** (`messages/service.ts`):
- Maintains conversation history for context
- Token management for context windows
- State message injection/removal
- Plan and model output tracking

### 3.6 Event System

**EventManager** (`event/manager.ts`):
- Pub/sub pattern for execution events
- Real-time status updates to UI
- Event types: TASK_START, STEP_OK, ACT_START, etc.

---

## 4. UI Components

### 4.1 Side Panel (`pages/side-panel/`)

**Main Component**: `SidePanel.tsx` (~1055 lines)

Key features:
- Real-time message streaming
- Task state management
- Speech-to-text recording
- Chat history management
- Favorite prompts (bookmarks)
- Dark mode support
- Model configuration checks

**Communication**: Uses `chrome.runtime.Port` for long-lived connection to background service worker with heartbeat mechanism.

### 4.2 Options Page (`pages/options/`)

Four settings tabs:
1. **General Settings**: Max steps, failures, wait times, vision mode
2. **Model Settings**: LLM provider and model configuration per agent
3. **Firewall Settings**: URL allowlist/denylist
4. **Help**: Documentation links

### 4.3 UI Component Library (`packages/ui/`)

- shadcn/ui based components
- Tailwind CSS styling
- Global CSS variables for theming

---

## 5. Storage System

### 5.1 Storage Modules (`packages/storage/`)

| Store | Purpose |
|-------|---------|
| `agentModelStore` | Maps agents to LLM models |
| `llmProviderStore` | API keys and provider configs |
| `chatHistoryStore` | Conversation persistence |
| `firewallStore` | URL rules |
| `generalSettingsStore` | User preferences |
| `speechToTextStore` | STT provider settings |
| `favoritesStorage` | Saved prompt templates |

### 5.2 Storage Pattern

Uses Chrome extension storage API with type-safe abstractions:

```typescript
// Base pattern
class StorageBase<T> {
  async get(): Promise<T>
  async set(value: T): Promise<void>
  subscribe(callback: (value: T) => void): void
}
```

---

## 6. Code Quality Analysis

### 6.1 Strengths

1. **Type Safety**: Extensive TypeScript usage with Zod for runtime validation
2. **Modular Architecture**: Clean separation of concerns
3. **Modern Tooling**: Turbo, pnpm workspaces, Vite
4. **Error Handling**: Comprehensive error types and recovery
5. **Event-Driven**: Real-time updates via event system
6. **Privacy-First**: All processing runs locally
7. **LLM Agnostic**: LangChain abstraction for provider flexibility
8. **Testing Infrastructure**: E2E testing setup
9. **Code Quality Tools**: ESLint, Prettier, Husky hooks

### 6.2 Areas for Improvement

#### Code Complexity
- `SidePanel.tsx` is 1055 lines - could benefit from component extraction
- `executor.ts` execution loop has nested complexity

#### Documentation
- Inline code comments are sparse in complex areas
- API documentation for public interfaces would help contributors

#### Error Handling
- Some `any` type usage could be replaced with proper types
- Console error logging could be more structured

#### Performance Considerations
- 1-second wait after each action (`navigator.ts:349`) is noted as TODO
- Token management could be optimized for large conversations

#### Test Coverage
- Unit tests not visible in repository structure
- E2E tests exist but coverage unclear

### 6.3 Security Considerations

**Positive:**
- URL firewall for navigation control
- API keys stored in Chrome secure storage
- Untrusted content wrapped before injection (`wrapUntrustedContent`)

**Recommendations:**
- Consider CSP headers for injected scripts
- Validate all user inputs from side panel
- Rate limiting for API calls

---

## 7. Data Flow

### 7.1 Task Execution Flow

```
User Input (Side Panel)
    ↓
chrome.runtime.Port message
    ↓
Background Service Worker (index.ts)
    ↓
setupExecutor() - Load settings, create LLMs
    ↓
Executor.execute()
    ↓
Loop until done/max_steps:
    ├── PlannerAgent.execute()
    │   └── LLM call → plan + next_steps
    ├── NavigatorAgent.execute()
    │   ├── Get browser state
    │   ├── LLM call → actions
    │   └── Execute actions via BrowserContext
    └── ValidatorAgent.execute()
        └── LLM call → validation
    ↓
EventManager → Side Panel UI updates
```

### 7.2 Message Flow

```
SidePanel → Port.postMessage({type: 'new_task', task, tabId})
    ↓
Background → Executor created, events subscribed
    ↓
Background → Port.postMessage(AgentEvent)
    ↓
SidePanel → handleTaskState() → UI update
```

---

## 8. Build and Deployment

### 8.1 Build Commands

```bash
pnpm install          # Install dependencies
pnpm dev              # Development with HMR
pnpm build            # Production build
pnpm build:firefox    # Firefox variant
pnpm zip              # Package for distribution
pnpm e2e              # End-to-end tests
pnpm lint             # Code linting
pnpm type-check       # TypeScript validation
```

### 8.2 Output Structure

```
dist/
├── background.iife.js      # Service worker
├── buildDomTree.js         # DOM utilities
├── side-panel/             # Chat UI
├── options/                # Settings UI
├── content/                # Content script
├── manifest.json           # Generated manifest
└── [assets]
```

---

## 9. Key Files Reference

| File | Purpose | Lines |
|------|---------|-------|
| `background/index.ts` | Extension entry point | 347 |
| `agent/executor.ts` | Task orchestration | 307 |
| `agent/agents/navigator.ts` | Web navigation agent | 379 |
| `agent/agents/planner.ts` | Planning agent | 109 |
| `agent/agents/validator.ts` | Validation agent | 109 |
| `agent/agents/base.ts` | Abstract agent class | 171 |
| `agent/actions/builder.ts` | Action definitions | 587 |
| `browser/context.ts` | Browser management | 341 |
| `SidePanel.tsx` | Main UI | 1055 |

---

## 10. Contributing Guidelines

### Setup Development Environment

1. Node.js >= 22.12.0
2. pnpm >= 9.15.1
3. Clone and install: `git clone && pnpm install`
4. Run dev server: `pnpm dev`
5. Load `dist/` folder in Chrome extensions

### Code Standards

- TypeScript strict mode
- ESLint + Prettier formatting
- Commit hooks via Husky
- Zod schemas for data validation

### Architecture Principles

1. Keep agents focused on single responsibility
2. Use event system for cross-component communication
3. Validate all LLM outputs with Zod schemas
4. Wrap untrusted content before injection
5. Maintain type safety throughout

---

## 11. Conclusion

Nanobrowser demonstrates solid software engineering practices for a complex browser extension with AI capabilities. The multi-agent architecture is well-designed, the codebase is modular, and modern tooling ensures maintainability.

**Key Recommendations for Future Development:**
1. Add unit test coverage
2. Split large components into smaller pieces
3. Enhance inline documentation
4. Consider structured logging
5. Profile and optimize action wait times

---

*Review conducted: 2025-11-29*
*Codebase version: 0.1.7 (commit f5b4106)*
