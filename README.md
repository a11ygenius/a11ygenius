<div align="center">

<img src="https://github.com/a11ygenius.png?size=192" width="88" height="88" alt="">

# A11yGenius

**Find accessibility issues, trace them to your code, and check that your fixes work.**

[Visit A11yGenius](https://a11ygenius.com) · [CLI on npm](https://www.npmjs.com/package/@a11ygenius/cli) · [MCP on npm](https://www.npmjs.com/package/@a11ygenius/mcp)

</div>

## Check your code

Run this from a project with Node.js 22 or later. Source checks run locally for free, without an API key.

```sh
npx -y @a11ygenius/cli audit ./src
```

| Tool | What you can do |
| --- | --- |
| [Command line](https://github.com/a11ygenius/cli) | Find issues in source files, export JSON and set severity thresholds. |
| [GitHub Action](https://github.com/a11ygenius/accessibility-action) | Compare pull requests with the base branch and flag new findings on affected lines. |
| [Agent plugins](https://github.com/a11ygenius/agent-plugins) | Connect Claude Code, Codex, Gemini CLI or Antigravity to A11yGenius. |
| [Local MCP server](https://www.npmjs.com/package/@a11ygenius/mcp) | Ask a coding agent to check source files or just your Git changes. |

## Verify a fix

Run a browser audit in [A11yGenius](https://a11ygenius.com), review the affected elements, then repeat the audit after your changes. Test keyboard navigation and screen reader behavior, too.

Hosted audits need an A11yGenius account. Free includes 25 pages a month. Pro raises that to 250 and adds AI fix suggestions and the full MCP toolset.

---

Made by Blue Beacon Creative in New York.
