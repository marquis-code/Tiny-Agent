
# **Tiny Agent**

A lightweight, flexible AI agent framework that supports **tool calling**, **streaming responses**, and **custom hooks** — all with minimal setup.

It is designed for building conversational agents that can reason step-by-step (ReAct-style), call functions dynamically, and manage conversation history easily.

---

## 🚀 **What This Project Does**

Tiny Agent provides:

* A simple way to register Python functions as **AI-invokable tools**
* Automatic **JSON schema generation** for tool signatures
* Robust **streaming support**, so responses arrive in real-time
* A flexible **hook system** (system prompt injection, before/after response hooks)
* Built-in **conversation memory** with export/import
* Support for **sync and async** agent usage
  *(via `Agent` and `AsyncAgent` classes)*

This allows you to build powerful tool-using conversational systems with minimal code.

---

## 🧠 **How It Works (Simplified)**

1. You initialize an agent with a model + system prompt
2. You optionally register functions as tools using decorators
3. The agent runs in a loop:

   * Sends messages to the LLM
   * Reads tool call requests
   * Executes tools in Python
   * Streams back responses
4. Stops when the model sends a normal (non-tool) assistant message.

---

## ✨ **Core Features**

### 🔧 **1. Tool Registration**

* Register tools manually (via constructor)
* Or via decorator: `@agent.tool()`
* Framework automatically converts function signatures into OpenAI-compatible tool schemas.

### 🧩 **2. Dynamic System Prompts**

Use hooks to inject context into the system prompt at runtime.

### 🔥 **3. Streaming Responses**

Receive LLM output in real-time using `.run_stream()`.

### 🔗 **4. Context Injection**

Tools may optionally receive a `ctx` argument (dependency injection).

### 📝 **5. Conversation History Management**

* Agent stores all messages (user, assistant, tool events)
* Easily export/import conversation state

### 🔄 **6. Sync + Async Support**

* `Agent` → Blocking version
* `AsyncAgent` → Fully asynchronous version

---

## 📦 **Installation**

Just make sure you have the OpenAI Python package:

```bash
pip install openai
```

---

## 🧪 **Quick Example**

Here’s a simple agent using a tool to read and write files:

```python
from agent import Agent

SYSTEM_PROMPT = """
You are a helpful AI assistant.
"""

def read_file(file_path: str) -> str:
    """Read and return contents of a file."""
    try:
        with open(file_path, "r") as f:
            return f.read()
    except Exception as exc:
        return f"Error reading file: {exc}"
```

### **Initialize the Agent**

```python
agent = Agent(
    model="gemini-2.5-flash",
    system_prompt=SYSTEM_PROMPT,
    api_key="xxxxxxxxxxxxxxxxxxxx",
    base_url="https://generativelanguage.googleapis.com/v1beta/openai/",
    tools=[read_file]
)
```

### **Register a Tool Using a Decorator**

```python
@agent.tool()
def write_file(file_path: str, content: str) -> str:
    """Write text content to a file."""
    try:
        with open(file_path, "w") as f:
            f.write(content)
        return "File successfully written."
    except Exception as exc:
        return f"Error writing file: {exc}"
```

### **Run the Agent (Streaming)**

```python
for chunk in agent.run_stream("Read the content of 'notes.txt' and summarize it."):
    print(chunk, end="")
```

---

## 🛠️ **Hooks**

Hooks allow custom logic to run at specific moments.

### ✔️ **System Prompt Hook**

Inject dynamic context into the system prompt.

```python
@agent.system_prompt()
def inject_context(ctx):
    return f"Current User ID: {ctx['user_id']}"
```

### ✔️ **Before Response Hook**

```python
@agent.before_agent_response_hook()
def before_response(ctx):
    print("Model is preparing a response...")
```

### ✔️ **After Response Hook**

```python
@agent.after_agent_response_hook()
def after_response(final_text, ctx):
    print("Model finished responding.")
```

---

## 📘 **Conversation Management**

### Export:

```python
history = agent.export_conv()
```

### Load:

```python
agent.load_conv(history)
```

---

## 🧵 **Async Version**

Use `AsyncAgent` for asyncio-based environments or FastAPI.

```python
from async_agent import AsyncAgent
```

Identical APIs, except all calls are `await`-based.

---

## 🧩 **When to Use Tiny Agent**

Use this if you need:

* A fast, minimal agent framework
* Tool calling without LangChain/RAG overhead
* Custom streaming control
* Fine-grained control over LLM state + memory
* Sync or async environments
