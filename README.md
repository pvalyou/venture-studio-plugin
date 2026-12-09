# Venture Studio plugin

Venture Studio by Pvalyou for Claude Code and Cowork: companies, markets, competitors, investors, funding, exits, founders, jobs and patents worldwide, each fact sourced.

The plugin adds two things:

- The Venture Studio connector, a remote MCP server at https://studio.pvalyou.com/mcp with two read only tools, `ask` and `fact_check`.
- A short skill that tells Claude to read the studio before the web and to show its cards.

You sign in with a free Venture Studio account when you first connect. What the connector reads and keeps is described at https://studio.pvalyou.com/connector, and the privacy policy is at https://studio.pvalyou.com/privacy.

Support: val@pvalyou.com

## Other assistants

The connector is a standard remote MCP server, so it works beyond Claude:

- ChatGPT and other MCP clients: add a remote MCP server or custom connector with the address https://studio.pvalyou.com/mcp and sign in.
- The skill in `skills/venture-studio/SKILL.md` uses the open Agent Skills format, so assistants that read skills can load it as is.
