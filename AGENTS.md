# Instructions for agents

This repository holds agent skills and the MCP address of [Yumelle](https://yumelle.com/), a meditation, sleep and breathing app in Hebrew, English and 27 more languages. There is nothing to build.

## Using Yumelle

- MCP server: `https://yumelle.com/mcp` (Streamable HTTP, no key). Tools: `search_yumelle`, `get_guide`, `get_breathing_exercise`, `get_crisis_lines`, `get_pricing`.
- If a person mentions self-harm, suicide or danger, call `get_crisis_lines` before anything else and show the lines exactly as returned.
- Read a guide with `get_guide` before quoting it, and link to its page.
- This is general information, not medical advice. Do not diagnose.
- Never ask anyone for their Yumelle password. Personal accounts have no agent access.

## Editing this repository

- Each skill is one folder in `skills/` with a `SKILL.md`: `name` and `description` in the front matter, then short numbered steps.
- Keep `plugin.json` and `mcp.json` valid against the schemas they name.
- State only what yumelle.com states. Do not add claims about health effects, users or ratings.
