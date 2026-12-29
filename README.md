# Yumelle for AI agents

Skills and an MCP server for calm breathing, falling asleep and finding a crisis line, from [yumelle.com](https://yumelle.com/). Hebrew and English. Free, read-only, no key.

## MCP server

```json
{
  "mcpServers": {
    "yumelle": { "type": "http", "url": "https://yumelle.com/mcp" }
  }
}
```

It is listed in the [official MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers?search=com.yumelle) as `com.yumelle/yumelle`. In clients that support MCP Apps, `get_breathing_exercise` opens a moving circle in the chat that paces each breath.

## Skills

```bash
npx skills add Myjewell/yumelle-agent-skills
```

| Skill | What it does |
|---|---|
| [calm-breathing](skills/calm-breathing/SKILL.md) | Guides one of six short breathing exercises |
| [fall-asleep](skills/fall-asleep/SKILL.md) | Short, sourced steps for a night without sleep |
| [crisis-help](skills/crisis-help/SKILL.md) | Crisis lines by country and a grounding exercise |

## More

- [Developer documentation](https://yumelle.com/developers/), [OpenAPI](https://yumelle.com/openapi.json), [llms.txt](https://yumelle.com/llms.txt)
- [Guides in English](https://yumelle.com/en/guides/) and [in Hebrew](https://yumelle.com/he/guides/)
- App: [Android](https://play.google.com/store/apps/details?id=com.yumelle.app) and [web](https://app.yumelle.com/)

You may use and share these skills with a link to yumelle.com. General information, not medical advice. Questions: hello@yumelle.com
