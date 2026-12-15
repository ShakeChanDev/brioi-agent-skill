# Brioi Multimodal AI API Agent Skill

[![skills.sh](https://www.skills.sh/b/ShakeChanDev/brioi-agent-skill)](https://www.skills.sh/shakechandev/brioi-agent-skill/brioi-multimodal-api)

Open-source Agent Skill (`SKILL.md`) for Claude Code, Cursor, Codex, and MCP-compatible coding agents to query live [Brioi](https://brioi.com/en/) multimodal AI API pricing, estimate token/video/image budgets, and wire up OpenAI, Anthropic (`/v1/messages` with prompt caching), Gemini, and unified `/v1/videos` endpoints accurately.

## Installation

### Option 1: Skills CLI

```bash
npx skills add ShakeChanDev/brioi-agent-skill
```

### Option 2: Manual Copy

Copy `SKILL.md` into your agent's skills directory:

- **Project-level (Codex / OpenCode / Antigravity / Cursor):** `.agents/skills/brioi-multimodal-api/SKILL.md`
- **Claude Code (global):** `~/.claude/skills/brioi-multimodal-api/SKILL.md`

## What This Skill Covers

- Reading live USD/CNY pricing from `https://brioi.com/pricing/data.json` without an API key
- Configuring `OPENAI_BASE_URL` and `ANTHROPIC_BASE_URL` (preserving native prompt caching)
- Calling Brioi's unified async video API (`POST /v1/videos`) with accurate Seedance 2.5 `resolution`, `aspect_ratio`, and `ref` media parameters
- Pairing with the zero-dependency [`brioi-mcp-server`](https://github.com/ShakeChanDev/brioi-mcp-server)

## Links

- Live Pricing JSON: https://brioi.com/pricing/data.json
- Live Pricing Table: https://brioi.com/en/pricing/
- API Documentation: https://brioi.com/en/docs/
- APIs.json Discovery: https://brioi.com/apis.json

## License

MIT
