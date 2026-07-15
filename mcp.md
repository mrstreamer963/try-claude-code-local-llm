Add to your Claude Code MCP settings:

{
  "mcpServers": {
    "godot": {
      "command": "node",
      "args": ["~/restore/godot-mcp/build/index.js"],
      "env": {
        "GODOT_PATH": "~/Programs/Godot_mono",
        "DEBUG": "true"
      }
    }
  }
}