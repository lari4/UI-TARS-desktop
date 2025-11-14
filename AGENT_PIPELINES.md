# Agent Pipelines Documentation

This document describes all agent execution pipelines in the UI-TARS application, including workflow diagrams, prompt usage, data flow, and examples.

## Table of Contents

1. [Core Agent Loop (Tarko Framework)](#1-core-agent-loop-tarko-framework)
2. [Agent TARS Pipeline](#2-agent-tars-pipeline)
3. [Omni-TARS Composable Pipeline](#3-omni-tars-composable-pipeline)
4. [GUI Agent Pipeline](#4-gui-agent-pipeline)
5. [Browser-Use Multi-Agent Pipeline](#5-browser-use-multi-agent-pipeline)
6. [Tool Call Engine Processing](#6-tool-call-engine-processing)

---

## 1. Core Agent Loop (Tarko Framework)

**Location:** `multimodal/tarko/agent/src/agent/runner/loop-executor.ts`

### 1.1 Overview

The Tarko Framework provides the foundational agent loop that all UI-TARS agents extend. It implements an iterative execution model where the agent repeatedly calls the LLM, executes tools, and processes results until the task is complete.

### 1.2 Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                    AGENT LOOP EXECUTOR                          │
│                                                                 │
│  Components:                                                    │
│  ├── LoopExecutor         - Main iteration controller          │
│  ├── LLMProcessor         - LLM request/response handling       │
│  ├── ToolProcessor        - Tool execution orchestration        │
│  ├── ContextManager       - Context awareness (image/token limits)│
│  └── AgentEventStream     - Central data hub                    │
└─────────────────────────────────────────────────────────────────┘
```

### 1.3 Pipeline Flow

```
┌─────────────────────────────────────────────────────────────────┐
│                        INITIALIZATION                            │
│                                                                  │
│  1. Agent Setup                                                  │
│     ├─ Load system prompts                                       │
│     ├─ Register tools                                            │
│     ├─ Initialize tool call engine                               │
│     └─ Create event stream                                       │
│                                                                  │
│  2. User Input                                                   │
│     └─ Create user_message event → Event Stream                  │
└─────────────────────────────────────────────────────────────────┘
         ↓
┌─────────────────────────────────────────────────────────────────┐
│                    ITERATION LOOP (N times)                      │
│                                                                  │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  ITERATION START                                         │   │
│  │  ├─ Check abort signal                                   │   │
│  │  ├─ Check final answer from previous iteration          │   │
│  │  └─ Call onEachAgentLoopStart() hook                     │   │
│  └─────────────────────────────────────────────────────────┘   │
│         ↓                                                        │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  MESSAGE HISTORY CONSTRUCTION                            │   │
│  │  ├─ Retrieve events from event stream                    │   │
│  │  ├─ Convert to LLM messages                              │   │
│  │  │  ├─ user_message → user role                          │   │
│  │  │  ├─ assistant_message → assistant role                │   │
│  │  │  ├─ tool_call → function call format                  │   │
│  │  │  ├─ tool_result → tool response format                │   │
│  │  │  └─ environment_input → user role (images/data)       │   │
│  │  └─ Apply context awareness                              │   │
│  │     ├─ Limit images (default: 5 most recent)             │   │
│  │     └─ Manage token budget                               │   │
│  └─────────────────────────────────────────────────────────┘   │
│         ↓                                                        │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  TOOL PREPARATION                                         │   │
│  │  └─ ToolCallEngine.prepareRequest()                      │   │
│  │     ├─ Native: tools array in request                    │   │
│  │     ├─ Prompt Engineering: inject tool instructions      │   │
│  │     └─ Structured: add JSON schema                       │   │
│  └─────────────────────────────────────────────────────────┘   │
│         ↓                                                        │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  LLM REQUEST                                              │   │
│  │  ├─ Call onLLMRequest() hook                             │   │
│  │  ├─ Send request to LLM provider                         │   │
│  │  │  Messages: [system, user, assistant, ...]            │   │
│  │  │  Tools: [registered tools]                            │   │
│  │  │  Temperature: 0.7 (configurable)                      │   │
│  │  └─ Process response (streaming or non-streaming)        │   │
│  └─────────────────────────────────────────────────────────┘   │
│         ↓                                                        │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  LLM RESPONSE PROCESSING                                  │   │
│  │  ├─ ToolCallEngine.processStreamChunk() (streaming)      │   │
│  │  │  OR                                                    │   │
│  │  ├─ ToolCallEngine.processNonStreamResponse()            │   │
│  │  ├─ Extract tool calls or text response                  │   │
│  │  ├─ Call onLLMResponse() hook                            │   │
│  │  └─ Create assistant_message event → Event Stream        │   │
│  └─────────────────────────────────────────────────────────┘   │
│         ↓                                                        │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  DECISION POINT                                           │   │
│  │  ├─ Tool calls present?                                   │   │
│  │  │  YES → Continue to tool execution                     │   │
│  │  │  NO → Set finalEvent, prepare for termination         │   │
│  └─────────────────────────────────────────────────────────┘   │
│         ↓                                                        │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  TOOL EXECUTION (if tool calls present)                  │   │
│  │                                                           │   │
│  │  For each tool call:                                      │   │
│  │  ├─ Call onBeforeToolCall(toolCall) hook                │   │
│  │  ├─ Execute tool function                                │   │
│  │  │  └─ Tool-specific implementation                      │   │
│  │  ├─ Create tool_call event → Event Stream               │   │
│  │  ├─ Create tool_result event → Event Stream             │   │
│  │  ├─ Call onAfterToolCall(toolCall, result) hook         │   │
│  │  │  └─ Often adds environment_input (screenshots, etc.)  │   │
│  │  └─ Continue to next tool call                           │   │
│  └─────────────────────────────────────────────────────────┘   │
│         ↓                                                        │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  ITERATION END                                            │   │
│  │  ├─ Call onEachAgentLoopEnd() hook                       │   │
│  │  ├─ Check iteration count vs maxIterations               │   │
│  │  └─ Loop back to ITERATION START                         │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
│  Loop continues until:                                           │
│  - No tool calls (text-only response)                           │
│  - Max iterations reached                                       │
│  - Abort signal received                                        │
└─────────────────────────────────────────────────────────────────┘
         ↓
┌─────────────────────────────────────────────────────────────────┐
│                        FINALIZATION                              │
│                                                                  │
│  1. Termination Check                                            │
│     ├─ Call onBeforeLoopTermination(finalEvent)                 │
│     └─ Agent can override termination or continue               │
│                                                                  │
│  2. Cleanup                                                      │
│     ├─ Call onAgentLoopEnd() hook                               │
│     ├─ Cleanup execution tools                                  │
│     └─ Call onDispose() if needed                               │
│                                                                  │
│  3. Return Result                                                │
│     └─ Return final assistant_message to caller                 │
└─────────────────────────────────────────────────────────────────┘
```

### 1.4 Event Stream

The Event Stream is the central data structure connecting all pipeline stages:

```
Event Types:
├─ user_message        User input text/images
├─ assistant_message   LLM responses (text + tool calls)
├─ tool_call          Tool being invoked
├─ tool_result        Tool execution output
├─ environment_input  Screenshots, system state
└─ system             Logging, errors

Flow:
[Event Stream] ←→ [Message History Builder] ←→ [LLM Request]
      ↑                                              ↓
      └──────────── [Tool Execution] ←────── [LLM Response]
```

### 1.5 Prompts Used

**Prompt Source:** Agent-specific system prompts (see PROMPTS_DOCUMENTATION.md)

**Prompt Flow:**
1. **System Prompt:** Injected at request preparation
2. **Tool Instructions:** Added by ToolCallEngine (native or prompt engineering)
3. **Context:** Message history with images and tool results

**Example Request Structure:**
```json
{
  "model": "doubao-1.5-vision",
  "messages": [
    {
      "role": "system",
      "content": "<agent-specific system prompt>"
    },
    {
      "role": "user",
      "content": "User task description"
    },
    {
      "role": "assistant",
      "content": "<tool_call>...</tool_call>"
    },
    {
      "role": "user",
      "content": "Tool result: Success"
    },
    {
      "role": "user",
      "content": [
        {"type": "text", "text": "Screenshot"},
        {"type": "image_url", "image_url": {"url": "data:image/..."}}
      ]
    }
  ],
  "tools": [...],
  "temperature": 0.7
}
```

### 1.6 Data Flow Between Components

```
User Input
    ↓
Event Stream (user_message)
    ↓
LLMProcessor.buildMessageHistory()
    ├─ Read all events
    ├─ Convert to LLM message format
    └─ Apply context awareness
    ↓
ToolCallEngine.prepareRequest()
    ├─ Add system prompt
    ├─ Add tool definitions
    └─ Format for LLM provider
    ↓
LLM API Call
    ↓
LLM Response
    ↓
ToolCallEngine.processResponse()
    ├─ Parse tool calls
    └─ Extract text content
    ↓
Event Stream (assistant_message)
    ↓
ToolProcessor.executeTools()
    ├─ For each tool call:
    │  ├─ Look up tool function
    │  ├─ Execute with arguments
    │  └─ Create tool_result event
    ↓
Event Stream (tool_result, environment_input)
    ↓
Loop continues...
```

### 1.7 Key Configuration

**Max Iterations:** Default 50 (configurable)

**Context Limits:**
- Max images: 5 (most recent kept)
- Token budget: Model-specific

**Hooks:** All lifecycle hooks available for customization

**Termination Conditions:**
- Text-only response (no tool calls)
- Max iterations reached
- Abort signal
- Agent requests termination

---

## 2. Agent TARS Pipeline

**Location:** `multimodal/agent-tars/core/src/agent-tars.ts`

### 2.1 Overview

Agent TARS is the main multimodal AI agent that combines browser automation, filesystem operations, code execution, and web search. It extends the core agent loop with environment-specific capabilities and supports three browser control strategies.

### 2.2 Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                      AGENT TARS                              │
│                                                              │
│  ┌──────────────────────────────────────────────────────┐  │
│  │  Agent Core (extends MCPAgent)                       │  │
│  │  ├─ Event Stream                                     │  │
│  │  ├─ Model Configuration                              │  │
│  │  └─ Tool Registry                                    │  │
│  └──────────────────────────────────────────────────────┘  │
│           ↕                                                  │
│  ┌──────────────────────────────────────────────────────┐  │
│  │  Environment (Local or AIO Sandbox)                  │  │
│  │  ├─ Browser Manager                                  │  │
│  │  ├─ Browser Control Strategy                         │  │
│  │  │  ├─ DOM Strategy                                  │  │
│  │  │  ├─ Visual-Grounding Strategy                     │  │
│  │  │  └─ Hybrid Strategy (both)                        │  │
│  │  ├─ Filesystem Tools                                 │  │
│  │  ├─ Search Tools                                     │  │
│  │  └─ MCP Server Integration                           │  │
│  └──────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
```

### 2.3 Complete Pipeline Flow

```
┌─────────────────────────────────────────────────────────────┐
│  PHASE 1: INITIALIZATION                                     │
│                                                              │
│  1. Configuration                                            │
│     ├─ Model: { provider, id, apiKey }                      │
│     ├─ Browser: { control, headless, width, height }        │
│     ├─ Workspace: directory path                            │
│     └─ Search: { provider, config }                         │
│                                                              │
│  2. Environment Selection                                    │
│     ├─ Local: Direct system access                          │
│     │  ├─ LocalBrowserManager (Puppeteer/Playwright)       │
│     │  ├─ Filesystem tools                                  │
│     │  └─ Local search                                      │
│     └─ AIO: Sandbox environment                             │
│        ├─ AIO browser API                                   │
│        └─ Sandboxed filesystem                              │
│                                                              │
│  3. Browser Strategy Setup                                   │
│     ├─ DOM Mode:                                            │
│     │  └─ Register browser_* DOM tools (15+ tools)          │
│     ├─ Visual-Grounding Mode:                               │
│     │  ├─ Initialize GUIAgent                               │
│     │  └─ Register browser_vision_control tool              │
│     └─ Hybrid Mode:                                         │
│        ├─ Register both tool sets                           │
│        └─ LLM chooses appropriate tool per task             │
│                                                              │
│  4. Prompt Construction                                      │
│     System Prompt = DEFAULT_SYSTEM_PROMPT                    │
│                   + generateBrowserRulesPrompt(control)     │
│                   + workspace_info                           │
│                   + user_instructions                        │
└─────────────────────────────────────────────────────────────┘
         ↓
┌─────────────────────────────────────────────────────────────┐
│  PHASE 2: TASK EXECUTION (Example: "Book hotel in LA")      │
│                                                              │
│  ╔═══════════════════════════════════════════════════════╗ │
│  ║  ITERATION 1: Navigate to booking site                ║ │
│  ╚═══════════════════════════════════════════════════════╝ │
│                                                              │
│  ┌─ Loop Start Hook                                         │
│  │  └─ No screenshot yet (first iteration)                  │
│  │                                                           │
│  ├─ Message History                                          │
│  │  └─ [system, user("Book hotel in LA...")]               │
│  │                                                           │
│  ├─ LLM Request                                              │
│  │  Prompt: Agent TARS system + hybrid browser rules        │
│  │  Tools: [browser_navigate, browser_vision_control, ...]  │
│  │                                                           │
│  ├─ LLM Response                                             │
│  │  Reasoning: "I need to navigate to booking.com first"   │
│  │  Tool Call: browser_navigate(url='https://booking.com')  │
│  │                                                           │
│  ├─ Tool Execution                                           │
│  │  ├─ onBeforeToolCall: Validate URL                       │
│  │  ├─ BrowserManager.navigate(url)                         │
│  │  │  ├─ Open browser page                                 │
│  │  │  ├─ Navigate to URL                                   │
│  │  │  └─ Wait for page load                                │
│  │  ├─ Tool Result: { success: true, url: '...' }          │
│  │  └─ onAfterToolCall: Capture screenshot                  │
│  │     └─ Add environment_input(screenshot) to stream       │
│  │                                                           │
│  └─ Loop End: Continue to next iteration                    │
│                                                              │
│  ╔═══════════════════════════════════════════════════════╗ │
│  ║  ITERATION 2: Enter destination                        ║ │
│  ╚═══════════════════════════════════════════════════════╝ │
│                                                              │
│  ┌─ Loop Start Hook                                         │
│  │  └─ Capture current screenshot                           │
│  │                                                           │
│  ├─ Message History                                          │
│  │  └─ [system, user, assistant(navigate), tool_result,    │
│  │      environment_input(screenshot of booking.com)]       │
│  │                                                           │
│  ├─ LLM Request                                              │
│  │  Context includes: booking.com screenshot                │
│  │                                                           │
│  ├─ LLM Response                                             │
│  │  Reasoning: "I see the search box for destination"      │
│  │  Choice: Use vision-based control for UI interaction     │
│  │  Tool Call: browser_vision_control({                     │
│  │    action: 'click',                                      │
│  │    target: 'destination search box',                     │
│  │    screenshot: <current screenshot>                      │
│  │  })                                                       │
│  │                                                           │
│  ├─ Tool Execution                                           │
│  │  ├─ GUIAgent processes screenshot                        │
│  │  ├─ Identifies element location                          │
│  │  ├─ Executes: page.mouse.click(x, y)                    │
│  │  └─ Captures new screenshot                              │
│  │                                                           │
│  └─ Loop End: Continue                                      │
│                                                              │
│  ╔═══════════════════════════════════════════════════════╗ │
│  ║  ITERATION 3: Type location                            ║ │
│  ╚═══════════════════════════════════════════════════════╝ │
│                                                              │
│  ├─ LLM Response                                             │
│  │  Tool Call: browser_vision_control({                     │
│  │    action: 'type',                                       │
│  │    content: 'Los Angeles Airport'                        │
│  │  })                                                       │
│  │                                                           │
│  ├─ Tool Execution                                           │
│  │  ├─ page.keyboard.type('Los Angeles Airport')           │
│  │  ├─ Dropdown suggestions appear                          │
│  │  └─ Screenshot captured                                  │
│  │                                                           │
│  ╔═══════════════════════════════════════════════════════╗ │
│  ║  ITERATION 4-8: Select dates, apply filters, search    ║ │
│  ╚═══════════════════════════════════════════════════════╝ │
│  │                                                           │
│  │  ... Similar pattern: vision control for UI elements ... │
│  │                                                           │
│  ╔═══════════════════════════════════════════════════════╗ │
│  ║  ITERATION 9: Extract search results                   ║ │
│  ╚═══════════════════════════════════════════════════════╝ │
│                                                              │
│  ├─ LLM Response                                             │
│  │  Reasoning: "Need to extract hotel list for analysis"   │
│  │  Choice: Use DOM-based extraction (more efficient)       │
│  │  Tool Call: browser_get_markdown()                       │
│  │                                                           │
│  ├─ Tool Execution                                           │
│  │  ├─ Extract page content to markdown                     │
│  │  └─ Return structured text with hotel details            │
│  │                                                           │
│  │  Tool Result:                                            │
│  │  "Hotels in Los Angeles:                                │
│  │   1. Ritz-Carlton Marina del Rey - $450/night - 2.5mi   │
│  │   2. Four Seasons Beverly Hills - $520/night - 8mi      │
│  │   3. InterContinental Downtown - $380/night - 12mi      │
│  │   ..."                                                    │
│  │                                                           │
│  ╔═══════════════════════════════════════════════════════╗ │
│  ║  ITERATION 10: Final Analysis                          ║ │
│  ╚═══════════════════════════════════════════════════════╝ │
│                                                              │
│  ├─ Message History                                          │
│  │  └─ [full conversation + all screenshots + markdown]    │
│  │                                                           │
│  ├─ LLM Response (NO TOOL CALLS)                            │
│  │  Text: "I found several Ritz-Carlton options near LAX.  │
│  │        The closest is Marina del Rey, 2.5 miles away.   │
│  │        For 5 nights (Sept 1-6), total: $2,250.          │
│  │        This is well within your $5,000 budget.          │
│  │        The hotel has excellent reviews and offers       │
│  │        airport shuttle service.                          │
│  │                                                           │
│  │        Would you like me to proceed with the booking?"  │
│  │                                                           │
│  └─ Loop Terminates (no tool calls = final answer)          │
└─────────────────────────────────────────────────────────────┘
         ↓
┌─────────────────────────────────────────────────────────────┐
│  PHASE 3: CLEANUP                                            │
│  ├─ onAgentLoopEnd() hook                                   │
│  ├─ Close browser (if configured)                           │
│  ├─ Cleanup workspace                                       │
│  └─ Return final response to caller                         │
└─────────────────────────────────────────────────────────────┘
```

### 2.4 Browser Control Strategies

**Strategy Selection Impact on Pipeline:**

#### **DOM Mode:**
```
Available Tools:
├─ browser_navigate(url)
├─ browser_back() / browser_forward() / browser_refresh()
├─ browser_get_markdown() - Content extraction
├─ browser_get_url() / browser_get_title()
├─ browser_click(selector, index)
├─ browser_type(selector, text)
├─ browser_scroll(direction)
├─ browser_get_clickable_elements()
└─ ... 15+ DOM manipulation tools

Prompt: DOM browser rules (see Section 2.2.2 in PROMPTS_DOCUMENTATION.md)

Tool Selection Logic:
- LLM chooses tools based on CSS selectors
- Precise element targeting required
- No screenshot processing
```

#### **Visual-Grounding Mode:**
```
Available Tools:
├─ browser_navigate(url) - Direct navigation
├─ browser_get_markdown() - Content extraction
└─ browser_vision_control(action, target, screenshot)
   Actions: click, type, scroll, drag, hotkey

Prompt: Visual-grounding browser rules

Tool Selection Logic:
- LLM analyzes screenshots
- Coordinates calculated from vision
- Fallback to browser_get_markdown for content
```

#### **Hybrid Mode (Recommended):**
```
Available Tools: ALL tools from both modes

Prompt: Hybrid browser rules with usage guidelines

Tool Selection Logic:
IF visual UI interaction needed:
  → browser_vision_control
IF content extraction needed:
  → browser_get_markdown
IF form filling with known selectors:
  → browser_type(selector, text)
IF navigation:
  → browser_navigate(url)

Example iteration:
1. browser_navigate('booking.com')
2. browser_vision_control(action='click', target='search')
3. browser_type(selector='#destination', text='LA')
4. browser_vision_control(action='click', target='search button')
5. browser_get_markdown() → extract results
```

### 2.5 Prompts and Data Flow

**Prompts Used (in order):**

1. **DEFAULT_SYSTEM_PROMPT** (from `prompt.ts`)
   - Agent role: "You are Agent TARS"
   - Capabilities listing
   - Agent loop description
   - File/shell/writing rules

2. **generateBrowserRulesPrompt(control)** (from `prompt.ts`)
   - DOM mode rules (if control='dom')
   - Visual-grounding rules (if control='visual-grounding')
   - Hybrid mode rules with workflow (if control='hybrid')

3. **Environment Context**
   - Workspace directory
   - Available tools list
   - MCP server tools (if configured)

4. **User Instructions**
   - Original task description

**Data Flow Example:**

```
User: "Search for AI papers on arXiv"
  ↓
Event: user_message
  ↓
Iteration 1:
  LLM sees: [system prompt, user message]
  LLM outputs: browser_navigate('https://arxiv.org')
  ↓
Event: assistant_message(tool_call)
Event: tool_result("navigated")
Event: environment_input(screenshot of arXiv homepage)
  ↓
Iteration 2:
  LLM sees: [system, user, assistant, tool_result, screenshot]
  LLM analyzes screenshot, sees search box
  LLM outputs: browser_vision_control(action='click', target='search box')
  ↓
Event: tool_result("clicked")
Event: environment_input(new screenshot)
  ↓
Iteration 3:
  LLM outputs: browser_vision_control(action='type', content='artificial intelligence')
  ↓
... continues until task complete ...
```

### 2.6 Tool Execution Details

**Browser Vision Control Tool:**

```
Input from LLM:
{
  "action": "click" | "type" | "scroll" | "drag" | "hotkey",
  "target": "search button",  // description for click
  "content": "text to type",  // for type action
  "screenshot": "<base64>"    // current screenshot
}

Processing:
1. Pass to GUIAgent
2. GUIAgent uses vision model to locate element
3. Convert to coordinates
4. Execute via browser operator
5. Capture new screenshot
6. Return result + add screenshot to event stream

Output:
{
  "success": true,
  "action_performed": "clicked at (350, 200)",
  "screenshot_url": "data:image/..."
}
```

**Browser Get Markdown Tool:**

```
Processing:
1. Execute browser_get_markdown()
2. Extract all text content from page
3. Convert to structured markdown
4. Return to LLM as text

Output:
"# Page Title
## Section 1
Content here...
[Link](url)
..."

Use Case:
- Content extraction after navigation
- Research and information gathering
- Before performing analysis
```

### 2.7 Key Features

**Multi-Strategy Browser Control:**
- Automatic strategy selection based on task
- Hybrid mode combines strengths of both approaches
- Vision for complex UI, DOM for efficiency

**Iterative Refinement:**
- Agent learns from tool results
- Adjusts strategy if stuck
- Handles unexpected UI changes (popups, suggestions)

**Context Awareness:**
- Limits screenshots to 5 most recent
- Manages token budget
- Prioritizes relevant information

**Error Handling:**
- Retry logic for navigation failures
- Alternative approaches if tools fail
- User notification for unsolvable tasks

---

## 3. Omni-TARS Composable Pipeline

**Location:** `multimodal/omni-tars/core/src/ComposableAgent.ts`

### 3.1 Overview

Omni-TARS implements a plugin-based composable architecture that combines three execution environments: Code (bash/files/Jupyter), MCP (search/link reading), and GUI (computer control). The agent dynamically switches between environments based on task needs.

### 3.2 Architecture

```
┌──────────────────────────────────────────────────────────┐
│                 COMPOSABLE AGENT                          │
│                                                           │
│  ┌─────────────────────────────────────────────────┐    │
│  │  Agent Composer                                  │    │
│  │  ├─ Plugin Registry                              │    │
│  │  ├─ Tool Aggregation                             │    │
│  │  └─ ToolCallEngine Selection                     │    │
│  └─────────────────────────────────────────────────┘    │
│                       ↕                                   │
│  ┌────────────┐  ┌────────────┐  ┌────────────┐        │
│  │ Code Plugin │  │ MCP Plugin │  │ GUI Plugin │        │
│  ├────────────┤  ├────────────┤  ├────────────┤        │
│  │ execute_   │  │ Search     │  │ click      │        │
│  │  bash      │  │ LinkReader │  │ type       │        │
│  │ str_       │  │ Custom MCP │  │ scroll     │        │
│  │  replace_  │  │  servers   │  │ drag       │        │
│  │  editor    │  │            │  │ hotkey     │        │
│  │ JupyterCI  │  │            │  │            │        │
│  └────────────┘  └────────────┘  └────────────┘        │
│       ↕                ↕                ↕                │
│  ┌──────────────────────────────────────────────┐       │
│  │   ComposableToolCallEngine                   │       │
│  │   ├─ CodeToolCallEngineProvider (priority:50)│       │
│  │   ├─ McpToolCallEngineProvider (priority:60) │       │
│  │   └─ GuiToolCallEngineProvider (priority:70) │       │
│  └──────────────────────────────────────────────┘       │
└──────────────────────────────────────────────────────────┘
```

### 3.3 Pipeline Flow

```
┌─────────────────────────────────────────────────────────┐
│  INITIALIZATION (Mode Selection)                        │
│                                                          │
│  Mode: 'omni' | 'gui' | 'game'                         │
│    ↓                                                     │
│  createSystemPromptGroup(mode)                          │
│    ├─ PROMPT1: Thinking tags setup                     │
│    ├─ PROMPT2: Task description (mode-specific)        │
│    └─ PROMPT3: Function definitions (mode-specific)    │
│         ├─ omni: MCP + Code + GUI functions           │
│         ├─ gui: GUI functions only                     │
│         └─ game: GUI + thinking modes                  │
└─────────────────────────────────────────────────────────┘
         ↓
┌─────────────────────────────────────────────────────────┐
│  EXAMPLE: Multi-Environment Task                        │
│  Task: "Write Python script to analyze stock data,     │
│         then search for company news"                   │
│                                                          │
│  ╔═══════════════════════════════════════════════════╗ │
│  ║  ITERATION 1: Create Python Script (Code Env)     ║ │
│  ╚═══════════════════════════════════════════════════╝ │
│                                                          │
│  LLM Response:                                          │
│    <thinkt> I need to create a Python script </thinkt> │
│    <code_env>                                           │
│    <function=str_replace_editor>                        │
│    <parameter=command>create</parameter>                │
│    <parameter=path>/workspace/analyze.py</parameter>   │
│    <parameter=file_text>                                │
│    import pandas as pd                                  │
│    # Stock analysis code...                             │
│    </parameter>                                         │
│    </function>                                          │
│    </code_env>                                          │
│                                                          │
│  Tool Call Engine Selection:                            │
│    → CodeToolCallEngineProvider.canHandle() = true      │
│    → Uses CodeToolCallEngine                            │
│    → Parses <function=...> format                       │
│                                                          │
│  Tool Execution:                                        │
│    → str_replace_editor creates file                    │
│    → Result: "File created successfully"               │
│                                                          │
│  ╔═══════════════════════════════════════════════════╗ │
│  ║  ITERATION 2: Run Script (Code Env)                ║ │
│  ╚═══════════════════════════════════════════════════╝ │
│                                                          │
│  LLM Response:                                          │
│    <thinkt> Now execute the script </thinkt>           │
│    <code_env>                                           │
│    <function=execute_bash>                              │
│    <parameter=command>python3 /workspace/analyze.py</parameter>│
│    </function>                                          │
│    </code_env>                                          │
│                                                          │
│  Tool Execution:                                        │
│    → Bash executes Python script                        │
│    → Result: Stock analysis output                      │
│                                                          │
│  ╔═══════════════════════════════════════════════════╗ │
│  ║  ITERATION 3: Search News (MCP Env)                ║ │
│  ╚═══════════════════════════════════════════════════╝ │
│                                                          │
│  LLM Response:                                          │
│    <thinkt> Search for company news </thinkt>          │
│    <mcp_env>                                            │
│    <|FunctionCallBegin|>[{                              │
│      "name": "Search",                                  │
│      "parameters": {"query": "Tesla stock news 2025"}  │
│    }]<|FunctionCallEnd|>                                │
│    </mcp_env>                                           │
│                                                          │
│  Tool Call Engine Selection:                            │
│    → McpToolCallEngineProvider.canHandle() = true       │
│    → Uses McpToolCallEngine                             │
│    → Parses <|FunctionCallBegin|> format                │
│                                                          │
│  Tool Execution:                                        │
│    → Search returns news articles                       │
│                                                          │
│  ╔═══════════════════════════════════════════════════╗ │
│  ║  ITERATION 4: Final Answer                         ║ │
│  ╚═══════════════════════════════════════════════════╝ │
│                                                          │
│  LLM Response:                                          │
│    <answer>                                             │
│    Stock analysis complete. Key findings:               │
│    - Stock shows upward trend...                        │
│    Recent news indicates...                             │
│    </answer>                                            │
│                                                          │
│  Loop Terminates: <answer> tag detected                │
└─────────────────────────────────────────────────────────┘
```

### 3.4 Key Features

**Plugin System:**
- Each plugin provides tools, prompts, and tool call engine
- Plugins can be enabled/disabled independently
- Composable architecture for custom agent creation

**Multi-Format Tool Calling:**
- Code: `<function=name><parameter=key>value</parameter></function>`
- MCP: `<|FunctionCallBegin|>[{...}]<|FunctionCallEnd|>`
- GUI: `Action: click(point='<point>x y</point>')`

**Dynamic Engine Selection:**
- ComposableToolCallEngine routes to correct engine
- Priority-based selection (GUI:70 > MCP:60 > Code:50)
- Automatic format detection

**Thinking Modes (Game Mode):**
- Unrestricted: Unlimited thinking tokens
- Efficient: Concise reasoning
- No think: Direct response
- Budgeted: Token-limited thinking

---

## 4. GUI Agent Pipeline

**Location:** `multimodal/gui-agent/agent-sdk/src/GUIAgent.ts`

### 4.1 Overview

Standalone GUI agent for pure desktop/browser/mobile automation. Operates with vision-based control and screenshot feedback loop.

### 4.2 Pipeline Flow

```
┌─────────────────────────────────────────────────────────┐
│  INITIALIZATION                                          │
│  ├─ Operator Setup (Browser/Computer/Mobile)            │
│  ├─ System Prompt (Thought/Action format)               │
│  └─ GUIAgentToolCallEngine                              │
└─────────────────────────────────────────────────────────┘
         ↓
┌─────────────────────────────────────────────────────────┐
│  ITERATION LOOP                                          │
│                                                          │
│  1. LLM Request                                          │
│     Messages: [system, user, screenshots...]            │
│                                                          │
│  2. LLM Response                                         │
│     Format:                                              │
│       Thought: <reasoning about current state>          │
│       Action: click(point='<point>100 200</point>')     │
│                                                          │
│  3. Action Parsing                                       │
│     ├─ DefaultActionParser.parsePrediction()            │
│     ├─ Extract: { type: 'click', inputs: {x,y} }        │
│     └─ Convert to GUI_ADAPTED_TOOL call                 │
│                                                          │
│  4. Tool Execution                                       │
│     ├─ Normalize coordinates (if needed)                │
│     ├─ Operator.doExecute(action)                       │
│     │  └─ Browser: page.mouse.click(x, y)               │
│     │  └─ Computer: nutjs.mouse.click()                 │
│     └─ Wait for UI settle                               │
│                                                          │
│  5. Screenshot Capture (onAfterToolCall)                │
│     ├─ operator.doScreenshot()                          │
│     ├─ Convert to base64                                │
│     └─ Add environment_input event                      │
│                                                          │
│  6. Loop continues with new screenshot in context       │
└─────────────────────────────────────────────────────────┘
```

### 4.3 Key Characteristics

- **Pure Vision-Based:** No DOM access, only screenshots
- **Coordinate Normalization:** Supports different screen resolutions
- **Multiple Operators:** Browser (Puppeteer), Computer (NutJS), Mobile
- **Simple Format:** Thought/Action pairs instead of complex tool calls

---

## 5. Browser-Use Multi-Agent Pipeline

**Location:** `packages/agent-infra/browser-use/src/agent/`

### 5.1 Overview

Sophisticated browser automation with three coordinating agents: Navigator (execution), Validator (verification), and Planner (strategy).

### 5.2 Pipeline Flow

```
┌─────────────────────────────────────────────────────────┐
│  AGENT COORDINATION                                      │
│                                                          │
│  ┌──────────┐      ┌──────────┐      ┌──────────┐     │
│  │ Planner  │ ───> │Navigator │ ───> │Validator │     │
│  │          │      │          │      │          │     │
│  │ Strategy │      │ Execute  │      │ Verify   │     │
│  │ Suggest  │      │ Actions  │      │ Complete │     │
│  └──────────┘      └──────────┘      └──────────┘     │
│       ↓                  ↓                  ↓           │
│   next_steps         actions           is_valid        │
└─────────────────────────────────────────────────────────┘
         ↓
┌─────────────────────────────────────────────────────────┐
│  ITERATION EXAMPLE                                       │
│                                                          │
│  1. Planner Analysis                                     │
│     Input: Current state + task + history               │
│     Output: {                                            │
│       observation: "On booking.com homepage",           │
│       challenges: "Need to find search form",           │
│       next_steps: "1. Click destination\n2. Enter LA"   │
│       reasoning: "Start with destination input"          │
│     }                                                    │
│                                                          │
│  2. Navigator Execution                                  │
│     Input: Planner suggestions + current page           │
│     Output: {                                            │
│       current_state: {                                   │
│         page_summary: "Booking.com search form visible" │
│         memory: "0 of 1 searches complete",             │
│         next_goal: "Click destination field"            │
│       },                                                 │
│       action: [                                          │
│         { click_element: { index: 5 } }                 │
│       ]                                                  │
│     }                                                    │
│                                                          │
│  3. Validator Check                                      │
│     Input: Task + current page + action results         │
│     Output: {                                            │
│       is_valid: false,  // not done yet                 │
│       reason: "Destination entered but dates missing",   │
│       answer: ""                                         │
│     }                                                    │
│                                                          │
│  4. Loop continues until Validator returns is_valid=true│
│                                                          │
│  Final Validator Output: {                               │
│    is_valid: true,                                       │
│    reason: "Task completed",                             │
│    answer: "✅ Found 3 hotels in LA: Ritz-Carlton..."  │
│  }                                                       │
└─────────────────────────────────────────────────────────┘
```

### 5.3 Key Features

**Three-Agent System:**
- **Planner:** High-level strategy, identifies challenges
- **Navigator:** Low-level execution, JSON action sequences
- **Validator:** Task completion verification, answer formatting

**Sophisticated State Tracking:**
- page_summary: New information
- evaluation_previous_goal: Success/Failed/Unknown
- memory: Progress tracking with counters
- next_goal: Immediate objectives

**Action Sequencing:**
- Multiple actions per iteration
- Sequence interrupted on page changes
- Form filling optimization

---

## 6. Tool Call Engine Processing

### 6.1 Overview

Tool Call Engines handle the conversion between LLM output formats and executable tool calls. Different engines support different LLM capabilities.

### 6.2 Engine Types

**Native Tool Calls:**
```
LLM API supports: tools parameter
Format: Standard OpenAI tool calling
Processing: Direct parsing from response.tool_calls

Example:
{
  "tool_calls": [{
    "id": "call_123",
    "type": "function",
    "function": {
      "name": "browser_navigate",
      "arguments": "{\"url\":\"https://example.com\"}"
    }
  }]
}
```

**Prompt Engineering:**
```
LLM API: Text-only models
Format: XML tags in text
Processing: State machine parser

Example:
<tool_call>
{
  "name": "browser_navigate",
  "parameters": {"url": "https://example.com"}
}
</tool_call>

Stop Sequences: ['</tool_call>']
```

**Structured Output (GUI Agent):**
```
Format: Thought/Action pairs
Processing: Regex parsing

Example:
Thought: I need to click the button
Action: click(point='<point>100 200</point>')

Parser: Extracts action type and coordinates
```

### 6.3 Processing Pipeline

```
┌─────────────────────────────────────────────────────────┐
│  REQUEST PREPARATION                                     │
│                                                          │
│  1. prepareRequest()                                     │
│     ├─ Native: Add tools array to request               │
│     ├─ PE: Inject <tool_instruction> into system        │
│     └─ Structured: Add output format instructions       │
│                                                          │
│  2. preparePrompt() [Prompt Engineering only]           │
│     └─ Append tool definitions with JSON schemas        │
└─────────────────────────────────────────────────────────┘
         ↓
┌─────────────────────────────────────────────────────────┐
│  RESPONSE PROCESSING                                     │
│                                                          │
│  Streaming:                                              │
│  ├─ initializeStreamProcessing()                        │
│  ├─ For each chunk: processStreamChunk()                │
│  │  ├─ Native: Parse delta tool calls                   │
│  │  ├─ PE: State machine through <tool_call> tags       │
│  │  └─ Structured: Buffer until complete                │
│  └─ finalizeStreamProcessing()                          │
│                                                          │
│  Non-Streaming:                                          │
│  └─ processNonStreamResponse()                          │
│     ├─ Extract tool calls from response                  │
│     └─ Parse arguments (JSON or structured)             │
└─────────────────────────────────────────────────────────┘
         ↓
┌─────────────────────────────────────────────────────────┐
│  TOOL CALL RESULT FORMATTING                             │
│                                                          │
│  buildHistoricalToolCallResultMessages()                │
│  ├─ Native: { role: 'tool', content, tool_call_id }    │
│  ├─ PE: { role: 'user', content: "Tool result..." }    │
│  └─ Structured: Custom format per agent                 │
└─────────────────────────────────────────────────────────┘
```

---

## Summary

The UI-TARS application implements multiple agent architectures, each optimized for specific use cases:

1. **Core Agent Loop** - Universal foundation for all agents
2. **Agent TARS** - Multimodal browser automation with hybrid control
3. **Omni-TARS** - Composable multi-environment execution
4. **GUI Agent** - Pure vision-based UI automation
5. **Browser-Use** - Multi-agent coordination for complex web tasks
6. **Tool Call Engines** - Format adaptation layer

All pipelines share common patterns:
- Event stream-based data flow
- Iterative LLM execution
- Tool call → execution → feedback loops
- Lifecycle hooks for customization
- Context-aware message history
- Multi-modal support (text + images)

Key innovations:
- Hybrid browser control (vision + DOM)
- Plugin-based composition
- Multi-agent coordination
- Dynamic tool call engine selection
- Sophisticated state tracking

