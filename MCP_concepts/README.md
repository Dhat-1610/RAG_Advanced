# Model Context Protocol (MCP) Servers

A collection of custom **Model Context Protocol (MCP)** servers built with Python (`FastMCP`) to extend AI assistants like Claude Desktop and VS Code with deterministic local tools and persistent data storage.

---

## What is MCP?

The **Model Context Protocol (MCP)** is an open standard introduced by Anthropic that standardizes how AI applications connect to external data sources, APIs, and local tools. Instead of building custom integrations for every AI client, MCP acts like a **"USB-C port for AI"**—allowing any MCP-compatible client to discover and execute tools exposed by an MCP server.

### Core Architecture
* **MCP Host / Client:** The AI application the user interacts with (e.g., Claude Desktop, VS Code, Cursor).
* **MCP Server:** A lightweight program (written in Python, TypeScript, etc.) that exposes specific capabilities to the client.
* **Transport Layer:** How the client and server communicate—typically **`stdio`** (Standard Input/Output) for local scripts or **HTTP / SSE** for remote services.

### Key MCP Primitives
1. **Tools:** Executable functions that the LLM can invoke to perform actions or compute exact results (e.g., math calculations, database updates, file operations).
2. **Resources:** Read-only data sources exposed to the model for context (e.g., local files, logs, database records).
3. **Prompts:** Reusable prompt templates defined by the server to guide user workflows.

---

## Prerequisites

* **Python 3.10+**
* **MCP Python SDK (`mcp[cli]`)**
* An MCP-compatible client such as **Claude Desktop** or **VS Code**

---

## Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com
   cd your-repo-name
   ```

2. **Install dependencies:**
   ```bash
   pip install "mcp[cli]"
   ```

---

## Configuration (Claude Desktop)

To connect a local Python MCP server to **Claude Desktop**, add its definition to your `claude_desktop_config.json` file:

* **Windows:** `%APPDATA%\Claude\claude_desktop_config.json`
* **macOS:** `~/Library/Application Support/Claude/claude_desktop_config.json`

```json
{
  "mcpServers": {
    "my-mcp-server": {
      "command": "/path/to/your/python",
      "args": [
        "/path/to/your/server.py"
      ]
    }
  }
}
```

Restart Claude Desktop after saving the configuration file to load the tools.

---

## License

This project is open-source and available under the [MIT License](LICENSE).
