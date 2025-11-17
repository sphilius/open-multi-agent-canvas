# AI Assistant Guide - Open Multi-Agent Canvas

**Purpose:** This document provides comprehensive guidance for AI assistants (like Claude, GPT, etc.) working with this codebase. It explains the architecture, conventions, workflows, and critical patterns to follow.

**Last Updated:** November 17, 2025

---

## Table of Contents

1. [Quick Start for AI Assistants](#quick-start-for-ai-assistants)
2. [Project Architecture](#project-architecture)
3. [Codebase Structure](#codebase-structure)
4. [Key Conventions](#key-conventions)
5. [Development Workflows](#development-workflows)
6. [Common Tasks](#common-tasks)
7. [Critical Patterns](#critical-patterns)
8. [What NOT to Do](#what-not-to-do)
9. [Testing Guidelines](#testing-guidelines)
10. [Troubleshooting](#troubleshooting)

---

## Quick Start for AI Assistants

### What This Project Is

Open Multi-Agent Canvas is a **split-screen chat interface** that orchestrates three specialized AI agents:
- **Travel Agent** - Trip planning with map visualization
- **Research Agent** - In-depth research with progress logging
- **MCP Agent** - General-purpose agent with configurable tool servers

**Tech Stack:**
- **Frontend:** Next.js 15 + React 19 + TypeScript + CopilotKit + Tailwind
- **Backend:** Python 3.10-3.12 + LangGraph + LangChain + OpenAI

### Before You Start

1. **Read the main README.md** for setup instructions
2. **Understand the split architecture:** Frontend (Next.js) + Backend (Python/LangGraph)
3. **Know the three agents:** Each has its own state, UI component, and backend
4. **Familiarize with CopilotKit:** It handles agent orchestration and state management

### Where to Start Exploring

```bash
# Core UI orchestrator
frontend/src/components/canvas.tsx

# Agent definitions
frontend/src/lib/available-agents.ts
frontend/src/components/agents/

# Python agent (MCP)
agent/mcp-agent/agent.py

# Configuration
frontend/src/lib/mcp-config-types.ts
agent/langgraph.json
```

---

## Project Architecture

### High-Level Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                     User Interface (Browser)                 │
│  ┌─────────────────────────────────────────────────────┐   │
│  │  Next.js Frontend (localhost:3000)                  │   │
│  │  ┌──────────────┐  ┌──────────────────────────┐   │   │
│  │  │ Chat Window  │  │  Agent Visualization     │   │   │
│  │  │ (4 cols)     │  │  (8 cols)                │   │   │
│  │  │              │  │  - Map (Travel)          │   │   │
│  │  │ CopilotKit   │  │  - Logs (Research)       │   │   │
│  │  │ Chat UI      │  │  - MCP Output (MCP)      │   │   │
│  │  └──────────────┘  └──────────────────────────┘   │   │
│  └─────────────────────────────────────────────────────┘   │
└────────────────────────┬────────────────────────────────────┘
                         │
                         │ CopilotKit API
                         │
┌────────────────────────▼────────────────────────────────────┐
│              CopilotKit Cloud (Agent Router)                 │
│  Routes requests to appropriate agent endpoints              │
└────────────────────────┬────────────────────────────────────┘
                         │
        ┌────────────────┼────────────────┐
        │                │                │
        ▼                ▼                ▼
┌───────────┐   ┌───────────┐   ┌────────────────┐
│  Travel   │   │ Research  │   │   MCP Agent    │
│  Agent    │   │  Agent    │   │  (localhost:   │
│ (External)│   │ (External)│   │   8123)        │
│           │   │           │   │                │
│ GitHub:   │   │ GitHub:   │   │ This Repo:     │
│ CopilotKit│   │ CopilotKit│   │ agent/mcp-agent│
│ /examples │   │ /examples │   │ /agent.py      │
└───────────┘   └───────────┘   └────────────────┘
```

### Data Flow

1. **User sends message** in chat window
2. **CopilotKit routes** to appropriate agent based on context
3. **Agent executes** (LangGraph workflow)
4. **Tools are called** via MCP protocol (for MCP agent)
5. **Response streams back** through CopilotKit
6. **UI updates** with agent-specific visualization

### State Management

```typescript
// Frontend state hierarchy
CopilotKitProvider
  └─ CoAgentsProvider (custom context)
       └─ useCoAgent hooks (one per agent)
            └─ Agent-specific state
                 ├─ running: boolean
                 ├─ name: string
                 ├─ nodeName: string
                 └─ custom fields (e.g., mcp_config, logs)
```

---

## Codebase Structure

### Frontend (`frontend/`)

```
frontend/
├── src/
│   ├── app/
│   │   ├── layout.tsx                 # Root layout, wraps with Providers
│   │   ├── globals.css                # Global Tailwind styles
│   │   └── (canvas-pages)/
│   │       ├── layout.tsx             # Canvas-specific layout
│   │       └── page.tsx               # Main page (renders Canvas)
│   │
│   ├── components/
│   │   ├── canvas.tsx                 # 🔥 MAIN ORCHESTRATOR
│   │   │                              # Manages 3 agents, shows current running agent
│   │   │
│   │   ├── chat-window.tsx            # CopilotKit chat interface
│   │   │                              # Sends messages, receives responses
│   │   │
│   │   ├── coagents-provider.tsx      # Context provider for agent state
│   │   │                              # Wraps app, enables useCoAgent hooks
│   │   │
│   │   ├── agents/                    # Agent-specific UI components
│   │   │   ├── travel.tsx             # Shows map when Travel agent active
│   │   │   ├── researcher.tsx         # Shows logs when Research agent active
│   │   │   └── mcp-agent.tsx          # Shows output when MCP agent active
│   │   │
│   │   ├── mcp-config-modal.tsx       # 🔥 MCP SERVER CONFIGURATION
│   │   │                              # Modal to add/remove MCP servers
│   │   │                              # Persists to localStorage
│   │   │
│   │   ├── map-container.tsx          # Wrapper for Leaflet map
│   │   ├── map.tsx                    # Leaflet map implementation
│   │   ├── research-logs.tsx          # Research progress display
│   │   ├── app-sidebar.tsx            # Navigation sidebar
│   │   │
│   │   ├── ui/                        # shadcn/ui components
│   │   │   ├── button.tsx             # Radix Button
│   │   │   ├── dialog.tsx             # Radix Dialog
│   │   │   ├── input.tsx              # Styled input
│   │   │   └── ...                    # Other Radix primitives
│   │   │
│   │   └── skeletons/
│   │       └── index.tsx              # Loading skeletons
│   │
│   ├── hooks/
│   │   ├── use-local-storage.tsx      # 🔥 PERSISTENCE HOOK
│   │   │                              # Syncs state to localStorage
│   │   └── use-mobile.tsx             # Mobile detection
│   │
│   ├── lib/
│   │   ├── available-agents.ts        # 🔥 AGENT ENUM
│   │   │                              # Defines: TRAVEL_AGENT, RESEARCH_AGENT, MCP_AGENT
│   │   ├── mcp-config-types.ts        # 🔥 TYPE DEFINITIONS
│   │   │                              # StdioConnection, SSEConnection types
│   │   └── utils.ts                   # cn() utility for className merging
│   │
│   └── providers/
│       └── Providers.tsx              # Global providers (CopilotKit, ReactQuery)
│
├── public/
│   └── map-overlay.png                # Map overlay image (7MB)
│
├── package.json                       # Dependencies (pnpm)
├── tsconfig.json                      # TypeScript config (strict mode)
├── tailwind.config.ts                 # Tailwind customization
├── components.json                    # shadcn/ui config
└── next.config.ts                     # Next.js config
```

### Backend (`agent/`)

```
agent/
├── mcp-agent/
│   ├── __init__.py                    # Package init
│   └── agent.py                       # 🔥🔥🔥 MAIN AGENT GRAPH
│                                      # LangGraph workflow
│                                      # - AgentState (inherits CopilotKitState)
│                                      # - chat_node (ReAct agent)
│                                      # - MultiServerMCPClient integration
│                                      # - Tool loading and execution
│
├── math_server.py                     # 🔥 EXAMPLE MCP SERVER
│                                      # FastMCP server with add() and multiply()
│                                      # Demonstrates stdio transport
│
├── demo/                              # Demo assets (GIFs)
├── .vscode/                           # VS Code settings
├── example.env                        # Environment template
├── langgraph.json                     # 🔥 LANGGRAPH CONFIG
│                                      # Specifies graph location, Python version
├── poetry.lock                        # Locked dependencies
└── pyproject.toml                     # Poetry config, dependencies
```

### Configuration Files

| File | Purpose | When to Edit |
|------|---------|--------------|
| `frontend/package.json` | Frontend dependencies | Adding npm packages |
| `agent/pyproject.toml` | Python dependencies | Adding Python packages |
| `frontend/tsconfig.json` | TypeScript settings | Changing compiler options |
| `frontend/tailwind.config.ts` | Tailwind theme | Adding custom colors/styles |
| `frontend/components.json` | shadcn/ui config | Adding UI components |
| `agent/langgraph.json` | LangGraph graph location | Changing graph entry point |
| `.gitignore` | Ignored files | Adding new ignore patterns |
| `renovate.json` | Dependency updates | Changing update strategy |

---

## Key Conventions

### TypeScript Conventions

1. **Strict Mode Enabled**
   ```typescript
   // tsconfig.json has "strict": true
   // All types must be explicit, no implicit any
   ```

2. **File Naming**
   - Components: `kebab-case.tsx` (e.g., `chat-window.tsx`)
   - Utilities: `kebab-case.ts` (e.g., `available-agents.ts`)
   - Types: Defined inline or in `*-types.ts` files

3. **Import Aliases**
   ```typescript
   // Use @/* for absolute imports
   import { AvailableAgents } from "@/lib/available-agents";
   import { Canvas } from "@/components/canvas";
   ```

4. **Component Structure**
   ```typescript
   "use client"; // For client components (most components)

   import { ... } from "...";

   export function ComponentName() {
     // Hooks first
     const { state, setState } = useCoAgent({ ... });
     const [localState, setLocalState] = useState();

     // Event handlers
     const handleClick = () => { ... };

     // Render
     return <div>...</div>;
   }
   ```

### Python Conventions

1. **Type Hints Required**
   ```python
   async def chat_node(state: AgentState, config: RunnableConfig) -> Command[Literal["__end__"]]:
       ...
   ```

2. **Async/Await for I/O**
   ```python
   # Use async for network calls, tool execution
   async with MultiServerMCPClient(mcp_config) as mcp_client:
       tools = mcp_client.get_tools()
   ```

3. **LangGraph Patterns**
   ```python
   # Always return Command for state transitions
   return Command(
       goto=END,
       update={"messages": updated_messages}
   )
   ```

### State Management Conventions

1. **Agent State Structure**
   ```typescript
   // Each agent has:
   {
     running: boolean,        // Is agent currently executing?
     name: string,            // Agent name (from AvailableAgents enum)
     nodeName: string | null, // Current LangGraph node being executed
     // ... custom fields
   }
   ```

2. **MCP Config Persistence**
   ```typescript
   // MCP configs stored in THREE places (intentional):
   // 1. useCoAgent state (runtime)
   // 2. localStorage (persistence)
   // 3. useRef (avoid re-render issues)
   ```

3. **CopilotKit State**
   ```python
   # Python backend inherits from CopilotKitState
   class AgentState(CopilotKitState):
       mcp_config: Optional[MCPConfig]
   ```

### Styling Conventions

1. **Tailwind Classes**
   ```typescript
   // Use cn() utility for conditional classes
   import { cn } from "@/lib/utils";

   <div className={cn(
     "base-classes",
     condition && "conditional-classes"
   )} />
   ```

2. **shadcn/ui Components**
   ```bash
   # Components are in src/components/ui/
   # Customized from Radix UI primitives
   # "new-york" style variant
   ```

3. **Responsive Design**
   ```typescript
   // Mobile-first approach
   <div className="grid grid-cols-1 md:grid-cols-12">
     {/* 1 column on mobile, 12 on desktop */}
   </div>
   ```

---

## Development Workflows

### Setting Up Development Environment

```bash
# 1. Clone repository
git clone <repo-url>
cd open-multi-agent-canvas

# 2. Set up frontend
cd frontend
cp example.env .env
# Edit .env and add NEXT_PUBLIC_CPK_PUBLIC_API_KEY
pnpm install
pnpm run dev  # Runs on localhost:3000

# 3. Set up backend (in new terminal)
cd ../agent
cp example.env .env
# Edit .env and add OPENAI_API_KEY and LANGSMITH_API_KEY
poetry install
poetry run langgraph dev --host localhost --port 8123 --no-browser

# 4. Set up tunnel (for connecting frontend to backend)
# Follow instructions in README to set up LangGraph tunnel
```

### Making Changes

#### Adding a New UI Component

```bash
# 1. Create component file
cd frontend/src/components
touch my-component.tsx

# 2. Write component
# Use "use client" if it has state/events
# Use shadcn/ui components for consistency

# 3. Import and use in canvas.tsx or other parent
```

#### Adding a shadcn/ui Component

```bash
cd frontend
npx shadcn-ui@latest add <component-name>
# e.g., npx shadcn-ui@latest add alert-dialog
```

#### Modifying Agent State

```typescript
// 1. Update type in components/coagents-provider.tsx
export interface AgentState {
  // Add your field here
  newField: string;
}

// 2. Update initialState in useCoAgent call
const { state, setState } = useCoAgent({
  name: AvailableAgents.MCP_AGENT,
  initialState: {
    newField: "default value",
    // ... other fields
  }
});

// 3. Update Python backend state (agent/mcp-agent/agent.py)
class AgentState(CopilotKitState):
    new_field: Optional[str]  # Note: snake_case in Python
```

#### Adding a New MCP Tool

```python
# 1. Create new MCP server (like math_server.py)
from fastmcp import FastMCP

mcp = FastMCP("My Server")

@mcp.tool()
def my_tool(arg: str) -> str:
    """Tool description for LLM."""
    return f"Result: {arg}"

# 2. Configure in frontend MCP modal
# - Add as stdio server
# - Command: python
# - Args: path/to/my_server.py

# 3. Agent will automatically load tools
```

### Testing Locally

```bash
# Frontend
cd frontend
pnpm run lint          # ESLint
pnpm run build         # Production build test
# No test command yet - testing not set up

# Backend
cd agent
poetry run python -m mcp-agent.agent  # Test import
# No pytest command yet - testing not set up
```

### Git Workflow

```bash
# 1. Create feature branch
git checkout -b feature/my-feature

# 2. Make changes
# Edit files...

# 3. Commit with descriptive message
git add .
git commit -m "Add feature: description"

# 4. Push to remote
git push origin feature/my-feature

# 5. Create pull request on GitHub
```

---

## Common Tasks

### Task 1: Adding a New Agent

**Frontend:**

```typescript
// 1. Add to AvailableAgents enum (lib/available-agents.ts)
export enum AvailableAgents {
  TRAVEL_AGENT = "travel",
  RESEARCH_AGENT = "research_agent",
  MCP_AGENT = "mcp-agent",
  MY_NEW_AGENT = "my-agent",  // Add this
}

// 2. Create agent component (components/agents/my-agent.tsx)
"use client";
import { useCoAgent } from "@copilotkit/react-core";
import { AvailableAgents } from "@/lib/available-agents";

export function MyNewAgent() {
  const { state } = useCoAgent({ name: AvailableAgents.MY_NEW_AGENT });

  if (!state) return null;

  return (
    <div>
      {/* Your agent UI */}
    </div>
  );
}

// 3. Export from agents/index.tsx
export { MyNewAgent } from "./my-agent";

// 4. Add to canvas.tsx
import * as Agents from "@/components/agents";

const { running, name, nodeName } = useCoAgent({
  name: AvailableAgents.MY_NEW_AGENT,
});

// In render:
<Agents.MyNewAgent />
```

**Backend:**

```python
# Create new agent graph (agent/my-agent/agent.py)
# Similar structure to mcp-agent/agent.py
# Update langgraph.json to include new graph
```

### Task 2: Modifying MCP Configuration UI

```typescript
// File: components/mcp-config-modal.tsx

// Add new field to ServerConfig type (lib/mcp-config-types.ts)
export interface StdioConnection {
  command: string;
  args: string[];
  transport: "stdio";
  myNewField?: string;  // Add this
}

// Update form in mcp-config-modal.tsx
<input
  type="text"
  value={myNewField}
  onChange={(e) => setMyNewField(e.target.value)}
  placeholder="New field"
/>

// Include in config object
const newConfig = {
  command,
  args: args.split(" "),
  transport: "stdio" as const,
  myNewField,  // Add this
};
```

### Task 3: Updating Dependencies

```bash
# Frontend
cd frontend
pnpm update                  # Update all
pnpm update <package>        # Update specific

# Backend
cd agent
poetry update                # Update all
poetry update <package>      # Update specific

# Check for outdated
pnpm outdated
poetry show --outdated
```

### Task 4: Debugging Agent Execution

```typescript
// Frontend: Add console logs in chat-window.tsx
useEffect(() => {
  console.log("Agent state:", state);
}, [state]);

// Backend: Logs are printed to LangGraph dev server
# In agent.py
print(f"Tool results: {results}")

# LangSmith: Check traces at https://smith.langchain.com
# Requires LANGSMITH_API_KEY in .env
```

### Task 5: Styling Changes

```typescript
// Global styles: app/globals.css
@layer base {
  :root {
    --my-color: 220 100% 50%;
  }
}

// Tailwind config: tailwind.config.ts
export default {
  theme: {
    extend: {
      colors: {
        myColor: "hsl(var(--my-color))",
      },
    },
  },
};

// Use in component
<div className="bg-myColor">...</div>
```

---

## Critical Patterns

### Pattern 1: Agent State Synchronization

**Problem:** MCP config needs to sync between localStorage, React state, and Python backend.

**Solution:** Three-layer approach

```typescript
// 1. localStorage (persistence)
const [savedConfigs, setSavedConfigs] = useLocalStorage(MCP_STORAGE_KEY, {});

// 2. useRef (avoid re-renders)
const configsRef = useRef<Record<string, ServerConfig>>({});

// 3. useCoAgent state (runtime)
const { state, setState } = useCoAgent({
  initialState: { mcp_config: configsRef.current }
});

// Update all three on change
const setConfigs = (newConfigs) => {
  setAgentState(prev => ({ ...prev, mcp_config: newConfigs }));
  setSavedConfigs(newConfigs);
  configsRef.current = newConfigs;
};
```

### Pattern 2: Conditional Agent Rendering

**Problem:** Only show agent UI when agent is active.

**Solution:** Conditional rendering based on state existence

```typescript
export function MyAgent() {
  const { state } = useCoAgent({ name: AvailableAgents.MY_AGENT });

  // Don't render if agent hasn't been used yet
  if (!state) return null;

  // Don't render if agent has no data
  if (!state.someRequiredField) return null;

  return <div>{/* Agent UI */}</div>;
}
```

### Pattern 3: Dynamic Tool Loading

**Problem:** MCP tools need to be loaded dynamically based on user config.

**Solution:** LangGraph async context manager

```python
async def chat_node(state: AgentState, config: RunnableConfig):
    # Get config from state (or use default)
    mcp_config = state.get("mcp_config", DEFAULT_MCP_CONFIG)

    # Create client with config
    async with MultiServerMCPClient(mcp_config) as mcp_client:
        # Tools are available only within this context
        tools = mcp_client.get_tools()

        # Create agent with tools
        agent = create_react_agent(model, tools)

        # Execute
        response = await agent.ainvoke({"messages": state["messages"]})

    # Client automatically cleaned up
    return Command(goto=END, update={"messages": response["messages"]})
```

### Pattern 4: Real-Time Status Indicator

**Problem:** Show which agent is currently running.

**Solution:** Track running state for all agents

```typescript
const currentlyRunningAgent = getCurrentlyRunningAgent([
  { status: travelAgentRunning, name: travelAgentName, ... },
  { status: researchAgentRunning, name: researchAgentName, ... },
  { status: mcpAgentRunning, name: mcpAgentName, ... },
]);

// Show indicator when any agent is running
{currentlyRunningAgent?.status && (
  <div className="fixed top-4 right-4 bg-green-600 animate-pulse">
    {currentlyRunningAgent.name} executing {currentlyRunningAgent.nodeName}
  </div>
)}
```

### Pattern 5: Type-Safe Agent Names

**Problem:** Avoid typos in agent names.

**Solution:** Use enum for all agent references

```typescript
// ❌ BAD
const { state } = useCoAgent({ name: "mcp-agent" });

// ✅ GOOD
import { AvailableAgents } from "@/lib/available-agents";
const { state } = useCoAgent({ name: AvailableAgents.MCP_AGENT });
```

---

## What NOT to Do

### DON'Ts for Frontend

1. ❌ **Don't import from node_modules directly in client components**
   ```typescript
   // ❌ BAD
   import fs from "fs";  // Node.js APIs don't work in browser

   // ✅ GOOD
   // Use browser APIs or server components
   ```

2. ❌ **Don't forget "use client" directive**
   ```typescript
   // ❌ BAD (if component uses hooks/state)
   import { useState } from "react";
   export function MyComponent() { ... }

   // ✅ GOOD
   "use client";
   import { useState } from "react";
   export function MyComponent() { ... }
   ```

3. ❌ **Don't mutate state directly**
   ```typescript
   // ❌ BAD
   state.messages.push(newMessage);

   // ✅ GOOD
   setState(prev => ({
     ...prev,
     messages: [...prev.messages, newMessage]
   }));
   ```

4. ❌ **Don't use relative imports for components**
   ```typescript
   // ❌ BAD
   import { Canvas } from "../../components/canvas";

   // ✅ GOOD
   import { Canvas } from "@/components/canvas";
   ```

5. ❌ **Don't hardcode colors**
   ```typescript
   // ❌ BAD
   <div className="bg-[#3b82f6]">

   // ✅ GOOD
   <div className="bg-blue-500">  // Use Tailwind classes
   ```

### DON'Ts for Backend

1. ❌ **Don't forget async/await for I/O operations**
   ```python
   # ❌ BAD
   def chat_node(state, config):
       response = agent.invoke(...)  # Blocking

   # ✅ GOOD
   async def chat_node(state, config):
       response = await agent.ainvoke(...)  # Non-blocking
   ```

2. ❌ **Don't modify state in-place**
   ```python
   # ❌ BAD
   state["messages"].append(new_message)
   return state

   # ✅ GOOD
   return Command(
       goto=END,
       update={"messages": state["messages"] + [new_message]}
   )
   ```

3. ❌ **Don't forget type hints**
   ```python
   # ❌ BAD
   async def chat_node(state, config):

   # ✅ GOOD
   async def chat_node(state: AgentState, config: RunnableConfig) -> Command:
   ```

4. ❌ **Don't leak MCP client outside async context**
   ```python
   # ❌ BAD
   mcp_client = MultiServerMCPClient(config)
   tools = mcp_client.get_tools()  # Client not initialized

   # ✅ GOOD
   async with MultiServerMCPClient(config) as mcp_client:
       tools = mcp_client.get_tools()  # Client active
   ```

5. ❌ **Don't hardcode API keys**
   ```python
   # ❌ BAD
   model = ChatOpenAI(api_key="sk-...")

   # ✅ GOOD
   # In .env: OPENAI_API_KEY=sk-...
   model = ChatOpenAI()  # Reads from environment
   ```

### General DON'Ts

1. ❌ **Don't commit .env files**
   ```bash
   # ❌ BAD
   git add .env

   # ✅ GOOD
   # .env is in .gitignore
   # Commit example.env instead
   ```

2. ❌ **Don't skip error handling**
   ```typescript
   // ❌ BAD
   const data = await fetchData();  // No try-catch

   // ✅ GOOD
   try {
     const data = await fetchData();
   } catch (error) {
     console.error("Fetch failed:", error);
     // Show user-friendly error
   }
   ```

3. ❌ **Don't ignore TypeScript errors**
   ```bash
   # ❌ BAD
   pnpm run build  # TypeScript errors ignored

   # ✅ GOOD
   # Fix all TypeScript errors before committing
   ```

4. ❌ **Don't make breaking changes without updating docs**
   ```typescript
   // ❌ BAD
   // Change agent name from "mcp-agent" to "mcp"
   // Don't update README

   // ✅ GOOD
   // Update AvailableAgents enum
   // Update README
   // Update this guide
   ```

---

## Testing Guidelines

### Current State

⚠️ **No testing infrastructure is currently set up.**

### Recommended Testing Strategy

When implementing tests, follow this structure:

#### Frontend Testing

```bash
# Install testing dependencies
pnpm add -D vitest @testing-library/react @testing-library/jest-dom @testing-library/user-event happy-dom
```

```typescript
// Example test: components/__tests__/canvas.test.tsx
import { describe, it, expect } from 'vitest';
import { render, screen } from '@testing-library/react';
import Canvas from '../canvas';

describe('Canvas', () => {
  it('renders chat window and content area', () => {
    render(<Canvas />);
    expect(screen.getByText(/Multi-Agent/i)).toBeInTheDocument();
  });

  it('shows running indicator when agent is active', () => {
    // Mock useCoAgent to return running: true
    // Assert indicator is visible
  });
});
```

**What to Test:**
- ✅ Component rendering
- ✅ User interactions (button clicks, form submissions)
- ✅ State updates
- ✅ Conditional rendering logic
- ✅ localStorage persistence (use-local-storage hook)

#### Backend Testing

```bash
# Install testing dependencies
poetry add --group dev pytest pytest-asyncio
```

```python
# Example test: agent/tests/test_agent.py
import pytest
from mcp_agent.agent import chat_node, AgentState

@pytest.mark.asyncio
async def test_chat_node_execution():
    state = AgentState(
        messages=[{"role": "user", "content": "Hello"}],
        mcp_config=None
    )

    result = await chat_node(state, {})

    assert "messages" in result.update
    assert len(result.update["messages"]) > 0
```

**What to Test:**
- ✅ Agent graph execution
- ✅ Tool loading from MCP config
- ✅ State transitions
- ✅ Error handling
- ✅ MCP client connections

#### Integration Testing

```typescript
// Test full agent workflow
it('completes MCP agent task end-to-end', async () => {
  // 1. Configure MCP server
  // 2. Send message to agent
  // 3. Wait for response
  // 4. Verify tool was called
  // 5. Verify UI updated
});
```

### Testing Best Practices

1. **Test user behavior, not implementation**
   ```typescript
   // ❌ BAD
   expect(component.state.isOpen).toBe(true);

   // ✅ GOOD
   expect(screen.getByRole('dialog')).toBeVisible();
   ```

2. **Use data-testid sparingly**
   ```typescript
   // ❌ BAD
   <div data-testid="my-div">

   // ✅ GOOD
   <button aria-label="Close">  // Use semantic HTML
   ```

3. **Mock external dependencies**
   ```typescript
   // Mock CopilotKit hooks
   vi.mock('@copilotkit/react-core', () => ({
     useCoAgent: vi.fn(() => ({
       state: mockState,
       setState: vi.fn(),
     })),
   }));
   ```

4. **Test error states**
   ```typescript
   it('shows error when MCP server connection fails', () => {
     // Simulate failed connection
     // Assert error message is displayed
   });
   ```

---

## Troubleshooting

### Common Issues

#### Issue 1: "Module not found" errors

**Symptoms:**
```
Error: Cannot find module '@/components/canvas'
```

**Solutions:**
1. Check import path uses `@/` prefix
2. Verify file exists at expected location
3. Restart Next.js dev server
4. Check `tsconfig.json` has path mapping:
   ```json
   {
     "compilerOptions": {
       "paths": {
         "@/*": ["./src/*"]
       }
     }
   }
   ```

#### Issue 2: Agent not receiving messages

**Symptoms:**
- Messages sent in chat but agent doesn't respond
- No logs in LangGraph dev server

**Solutions:**
1. Verify backend is running on port 8123
2. Check tunnel is configured correctly
3. Verify CopilotKit API key is set
4. Check browser console for network errors
5. Verify agent endpoint in CopilotKit Cloud dashboard

#### Issue 3: MCP configuration not persisting

**Symptoms:**
- Add MCP server, but it disappears on refresh

**Solutions:**
1. Check browser localStorage:
   ```javascript
   // In browser console
   localStorage.getItem('mcp-servers');
   ```
2. Verify `useLocalStorage` hook is called correctly
3. Check if localStorage is disabled in browser
4. Verify `setSavedConfigs` is being called in `setConfigs`

#### Issue 4: TypeScript errors in build

**Symptoms:**
```
Type 'X' is not assignable to type 'Y'
```

**Solutions:**
1. Run `pnpm run build` to see all errors
2. Fix type definitions in `lib/mcp-config-types.ts`
3. Add explicit type annotations
4. Use type guards for optional fields:
   ```typescript
   if (!state) return null;  // Type guard
   ```

#### Issue 5: LangGraph agent not loading tools

**Symptoms:**
- Agent responds but doesn't use tools
- "No tools available" in logs

**Solutions:**
1. Verify MCP config is passed to agent state
2. Check MCP server is running (for stdio)
3. Verify URL is correct (for SSE)
4. Add debug logging:
   ```python
   print(f"MCP config: {mcp_config}")
   print(f"Tools loaded: {[t.name for t in mcp_tools]}")
   ```

#### Issue 6: Map not displaying

**Symptoms:**
- Travel agent UI shows but map is blank

**Solutions:**
1. Verify Leaflet CSS is imported in `layout.tsx`
2. Check browser console for Leaflet errors
3. Verify `map-container.tsx` has correct height
4. Check if CSP (Content Security Policy) is blocking Leaflet

#### Issue 7: Poetry install fails

**Symptoms:**
```
SolverProblemError: Because package X depends on Y...
```

**Solutions:**
1. Verify Python version is 3.10-3.12:
   ```bash
   python --version
   ```
2. Try updating Poetry:
   ```bash
   poetry self update
   ```
3. Clear Poetry cache:
   ```bash
   poetry cache clear . --all
   ```
4. Delete `poetry.lock` and reinstall:
   ```bash
   rm poetry.lock
   poetry install
   ```

### Debugging Tools

1. **Frontend:**
   - React DevTools (browser extension)
   - Network tab (check CopilotKit requests)
   - Console (check for errors/warnings)
   - Sources tab (set breakpoints)

2. **Backend:**
   - LangSmith dashboard (trace agent execution)
   - LangGraph dev server logs (tool calls, errors)
   - Python debugger:
     ```python
     import pdb; pdb.set_trace()
     ```

3. **State Inspection:**
   ```typescript
   // Add to canvas.tsx
   useEffect(() => {
     console.log("MCP Agent State:", mcpAgentState);
   }, [mcpAgentState]);
   ```

---

## Additional Resources

### External Documentation

- **CopilotKit:** https://docs.copilotkit.ai/coagents
- **LangGraph:** https://langchain-ai.github.io/langgraph/
- **LangChain:** https://python.langchain.com/
- **Next.js:** https://nextjs.org/docs
- **shadcn/ui:** https://ui.shadcn.com/
- **Tailwind CSS:** https://tailwindcss.com/docs
- **Model Context Protocol:** https://github.com/langchain-ai/langgraph/tree/main/examples/mcp

### Related Repositories

- **CopilotKit Travel Agent:** https://github.com/CopilotKit/CopilotKit/tree/main/examples/coagents-travel
- **CopilotKit AI Researcher:** https://github.com/CopilotKit/CopilotKit/tree/main/examples/coagents-ai-researcher
- **FastMCP:** https://github.com/jlowin/fastmcp

### Learning Resources

- **LangGraph Tutorial:** Build multi-agent systems
- **CopilotKit Quickstart:** Integrate AI into React apps
- **MCP Specification:** Understand tool protocol

---

## Contributing

### For AI Assistants

When helping with this codebase:

1. **Always read this guide first** before making changes
2. **Follow established conventions** (file naming, imports, state management)
3. **Maintain type safety** - no `any` types
4. **Update documentation** when changing behavior
5. **Test locally** before suggesting changes
6. **Explain your reasoning** when proposing solutions
7. **Consider existing patterns** before introducing new approaches
8. **Prioritize consistency** over cleverness

### Code Review Checklist

Before submitting changes:

- [ ] TypeScript builds without errors
- [ ] ESLint passes
- [ ] No console errors in browser
- [ ] Mobile responsive (test in DevTools)
- [ ] Works with all three agents
- [ ] Documentation updated (if needed)
- [ ] No hardcoded API keys or secrets
- [ ] Follows existing code style
- [ ] Types are explicit (no `any`)
- [ ] Error handling implemented

---

## Version History

- **v1.0.0** (Nov 17, 2025) - Initial comprehensive guide

---

**Questions or Improvements?**

If you're an AI assistant and something in this guide is unclear or could be improved, please:
1. Note it in your response to the user
2. Suggest an update to this document
3. Help keep this guide accurate and useful

This is a living document - keep it updated as the codebase evolves!
