# Moono skills

Agent skills for designing crypto and web3 apps with [Moono](https://onmoono.com), a library of screens, flows and marketing sites from real crypto apps, with a glossary written from the side of the person holding the money.

## moono-design

One skill, three workflows, each built on the Moono MCP:

- **Design a crypto flow.** Compare how real apps do the same job, open the strongest flows, pull the terms and principles they touch, then build and check the result.
- **Review a screen.** Measure a screenshot, frame or component against the glossary's principles, and show a real app screen for each thing that's missing.
- **Explain a term to users.** Write labels, helper lines and warnings for a crypto word from the person's own question about it.

It's for crypto and web3 UI only.

## What you need

The Moono MCP, on an account with Moono Pro. Pro covers 3,000 calls and 500 images a month. Set it up at https://onmoono.com/mcp/setup. The server URL is `https://onmoono.com/mcp`.

## Install

### Claude Code

```
/plugin marketplace add onmoono/skills
/plugin install moono@onmoono
```

The plugin adds the skill and the Moono MCP. Then sign in once:

1. In Claude Code, type `/mcp`.
2. Pick moono from the list, then Authenticate.
3. Your browser opens Moono. Sign in and allow Claude Code.

Run the skill with `/moono:moono-design`, or just ask for crypto design work.

### Codex, Cursor and other agents

With the [skills](https://skills.sh) CLI:

```
npx skills add onmoono/skills
```

Or copy `plugins/moono/skills/moono-design` into your agent's skills folder by hand.

Then add the MCP server `https://onmoono.com/mcp` in your agent's MCP settings and follow its sign-in prompt. Steps for each app are at https://onmoono.com/mcp/setup.

## License

MIT. See [LICENSE](LICENSE).
