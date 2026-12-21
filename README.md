# Walla Plugin

Connect [Walla](https://walla.my/) to your AI assistant through the hosted Walla MCP server and task-specific `walla` skill.

## What's included

- **Remote MCP Server (`https://app.walla.my/api/mcp`)**: Connects over Streamable HTTP with OAuth 2.1 + PKCE sign-in.
- **`walla` Skill (`skills/walla/SKILL.md`)**: Guides discovery, form editing, response analysis, custom fields, and webhook automations, with on-demand reference docs in `skills/walla/references/`.

## Prerequisites & Sign-in

- A Walla account ([walla.my](https://walla.my/)).
- On first connection, your client opens a browser window for OAuth 2.1 + PKCE sign-in. No API key is required.
- Walla supports both Client ID Metadata Documents (CIMD) for local Antigravity surfaces and open Dynamic Client Registration (RFC 7591) for local and remote agents.
- On Enterprise plans, team administrators can restrict or disable MCP access and individual capabilities in team security settings.

## Key capabilities

- **Discover resources**: List teams, workspaces, and forms.
- **Create & edit forms**: Build new forms, add or modify fields, configure conditional branching logic, customize appearance, organize pages/groups, and publish forms separately when requested.
- **Analyze responses**: Read submitted form responses (respecting configured PII masking; file values are returned as placeholders).
- **Custom fields**: List, scaffold, build, preview, approve, and attach reusable custom field types.
- **Webhook automations**: Inspect, create (inactive by default), and update simple single-route webhooks.

## Example prompts

- "Create a customer feedback form in Walla and prepare it for review."
- "Summarize the latest responses to my Walla form."
- "Add conditional logic to an existing Walla form."

## Installation

### Antigravity

```bash
agy plugin install https://github.com/teamPaprika/walla-skills
```

### Claude Code / Codex

This repository also ships manifests for Claude Code (`.claude-plugin/plugin.json`, `.mcp.json`) and Codex (`.codex-plugin/plugin.json`, `.mcp.json`). Follow the [Walla MCP installation guide](https://docs.walla.my/) for client-specific instructions.

## Links

- **Documentation**: [https://docs.walla.my/](https://docs.walla.my/)
- **Privacy Policy**: [https://home.walla.my/policy/privacy-latest](https://home.walla.my/policy/privacy-latest)
- **Terms of Service**: [https://home.walla.my/policy/terms-of-use-latest](https://home.walla.my/policy/terms-of-use-latest)
- **Support**: [cs@walla.my](mailto:cs@walla.my)
- **License**: [MIT](./LICENSE)
