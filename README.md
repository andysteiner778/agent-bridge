# Agent Bridge: Cross-Vendor AI Agent Orchestration

An MCP server that lets Claude Cowork act as an orchestrator, delegating coding tasks to Claude Code and Google Antigravity running as separate headless agents on my local machine, and building projects seamlessly across both. Routing is by blast radius, not difficulty: the lane that can size a position, send an order, or compute a number those decisions depend on gets a narrow file-and-shell allowlist, while everything else (exchange adapters, dashboards, fixtures, docs) runs in the broader-permission lane, since Antigravity's headless mode only offers all-or-nothing access.

## Run it

This is an MCP server, not a script you run directly. Claude Desktop (or Cowork) launches it over stdio using the connector config below, then the orchestrator calls its two tools directly, one per coding agent.

1. Install dependencies.

   ```
   pip install "mcp[cli]" fastmcp
   ```
2. Set the three environment variables the bridge reads at import time: the workspace it's allowed to touch, and absolute paths to the two CLIs it's allowed to spawn.

   ```
   AGENT_BRIDGE_WORKSPACE=E:\CryptoBot
   AGENT_BRIDGE_CLAUDE=C:\Users\you\.local\bin\claude.exe
   AGENT_BRIDGE_AGY=C:\Users\you\AppData\Local\agy\bin\agy.exe
   ```
3. Register it as an MCP connector in Claude Desktop's config file. On a Microsoft Store install this lives under %LOCALAPPDATA%\Packages\Claude_*\LocalCache\Roaming\Claude\, not the usual %APPDATA%\Claude\.

   ```
   {
     "mcpServers": {
       "agent-bridge": {
         "command": "...\\.venv\\Scripts\\python.exe",
         "args": ["...\\server.py"],
         "env": {
           "AGENT_BRIDGE_WORKSPACE": "...",
           "AGENT_BRIDGE_CLAUDE": "...",
           "AGENT_BRIDGE_AGY": "..."
         }
       }
     }
   }
   ```
4. Restart Claude Desktop. The orchestrator now has two tools, dispatch_claude_code and dispatch_antigravity, and routes each task between them by how much damage a mistake would do, not by task difficulty.

Note: Both CLIs can exit 0 having done nothing. Antigravity soft-denies tool permissions in headless mode, prints a notice to stderr, and exits 0 with no output. The bridge treats that, plus exit 0 with empty stdout, as failures and returns an explicit FAILED string rather than letting the orchestrator record a false success.

Part of [my portfolio](https://andysteiner778.github.io/AndySteiner/).
