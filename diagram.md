# Prompt Security diagram

How a Cursor agent asks the local plugin to check untrusted text, a tool result, or a workspace file. The checker returns a decision and rule ids. The checked material stays in the caller.

```mermaid
flowchart TD
  agent[Cursor agent]
  skill[check-untrusted skill]
  plugin[agale-local-check plugin]
  server[agale-local-check stdio]
  text[check_text]
  tool[check_tool_result]
  file[check_file]
  jail[Workspace root]
  checker[Checker]
  verdict[allow warn or block]

  agent --> skill
  skill --> plugin
  plugin --> server
  server --> text
  server --> tool
  server --> file
  text --> checker
  tool --> checker
  file --> jail
  jail --> checker
  checker --> verdict
```

## Check path

1. Cursor loads `.cursor-plugin/plugin.json` and starts the server from `mcp.json`.
2. The skill tells the agent which tool matches the material it is about to use.
3. `check_text` and `check_tool_result` scan the string in memory.
4. `check_file` resolves the path and reads it only when the resolved file stays inside the root.
5. A high finding blocks. A low finding warns. No finding allows.
6. The tool result lists rule ids. It does not include the checked text or the path.
