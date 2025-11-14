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

