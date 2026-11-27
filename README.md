# InsightJet MCP server

InsightJet lets your AI coding agent check your web app the way a tester would. It can find UI bugs, verify that a fix works on the live app, run Playwright tests, and keep tickets in step with GitHub, Jira and Linear.

This is a hosted server, so there is nothing to install. This repository holds its public listing (`server.json`) and this setup guide. The service itself is closed source.

- **Server address:** `https://insightjet.ai/mcp` (Streamable HTTP)
- **Sign-in:** through your browser (OAuth), or with an API key
- **Official MCP Registry:** [`ai.insightjet/insightjet`](https://registry.modelcontextprotocol.io/v0.1/servers?search=insightjet)
- **Website:** https://insightjet.ai

You need an InsightJet account. Start at https://insightjet.ai.

## Connect

Most clients open a browser window to sign in the first time you use InsightJet. Approve it and you're connected.

### Claude Code

```sh
claude mcp add --transport http insightjet https://insightjet.ai/mcp
```

### Claude (desktop and web)

Go to **Settings → Connectors → Add custom connector** and enter `https://insightjet.ai/mcp`.

### Cursor

Add this to `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "insightjet": { "url": "https://insightjet.ai/mcp" }
  }
}
```

### VS Code

Add this to `.vscode/mcp.json`:

```json
{
  "servers": {
    "insightjet": { "type": "http", "url": "https://insightjet.ai/mcp" }
  }
}
```

### With an API key instead

For a client that can't sign in through the browser, such as a CI job, create a key in InsightJet under **Settings → MCP Integration** and send it as a header:

```json
{
  "mcpServers": {
    "insightjet": {
      "url": "https://insightjet.ai/mcp",
      "headers": { "Authorization": "Bearer <your API key>" }
    }
  }
}
```

Treat the key like a password. You can revoke it on the same Settings page.

## What your agent can do

- **Crawls:** read the stored map of your app's pages and controls.
- **Tests:** list test cases and their history, run a test, and read results and run history.
- **Page-object suites:** read, run and reconcile them, and publish them to GitHub.
- **Tickets:** list, create and update tickets, change a ticket's status, start, re-run and stop ticket runs, and read their results.
- **Integrations:** read your team's GitHub, Jira and Linear connections and what InsightJet writes back to them.

Tools that change something (start a run, edit a ticket, publish) tell your agent to ask you first.

## Support

Open an issue in this repository, or contact us through https://insightjet.ai.
