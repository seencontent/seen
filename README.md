# SEEN

Create and edit photos, videos, voiceovers and music with SEEN, and search licensed Arabic stock content. Every creation shows its price in credits first and runs only after you confirm it.

| App | How to connect |
|---|---|
| Claude | Add `https://mcp.seencontent.com/mcp` as a remote MCP server |
| ChatGPT | Add `https://mcp.seencontent.com/mcp` as a remote MCP server |
| Cursor | Add the server to `~/.cursor/mcp.json` |
| Claude Code | `claude mcp add --transport http seen https://mcp.seencontent.com/mcp` |
| Codex | `codex mcp add seen --url https://mcp.seencontent.com/mcp` |
| Gemini CLI | `gemini mcp add --transport http seen https://mcp.seencontent.com/mcp` |
| VS Code · GitHub Copilot | Add the server to `.vscode/mcp.json` |
| Any MCP app | Add `https://mcp.seencontent.com/mcp` as a remote MCP server |

Gemini CLI can also install this repository as an extension:

```bash
gemini extensions install https://github.com/seencontent/seen
```

Skills: copy the `skills/` folder into your agent's skills folder, or install this repository as a plugin.

Creating needs a SEEN account. You sign in on seencontent.com and approve the connection there.

- Privacy: https://mcp.seencontent.com/privacy
- Support and security reports: info@seencontent.com

Published by Seen Content LLC.

## License

The connection files and skills in this repository are under the MIT License. It does not cover the SEEN platform, the SEEN name or logo, or licensed stock content.
