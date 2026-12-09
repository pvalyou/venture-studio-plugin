# Venture Studio plugin

Venture Studio by Pvalyou for Claude Code and Cowork: companies, markets, competitors, investors, funding, exits, founders, jobs and patents worldwide, each fact sourced.

The plugin adds two things:

- The Venture Studio connector, a remote MCP server at https://studio.pvalyou.com/mcp with two read only tools, `ask` and `fact_check`.
- A short skill that tells Claude what the studio is best for and how to show its cards alongside web search and other tools.

You sign in with a free Venture Studio account when you first connect. What the connector reads and keeps is described at https://studio.pvalyou.com/connector, and the privacy policy is at https://studio.pvalyou.com/privacy.

Support: val@pvalyou.com

## Other assistants

The connector is a standard remote MCP server, so it works beyond Claude:

- ChatGPT and Codex: this repository is also an OpenAI plugin package (`plugin.json`, `mcp.json`, `assets/` and `skills/` at the root), the one submitted to the ChatGPT plugin directory. `.claude-plugin/` holds the Claude manifest beside it.
- Other MCP clients: add a remote MCP server or custom connector with the address https://studio.pvalyou.com/mcp and sign in.
- The skill in `skills/venture-studio/SKILL.md` uses the open Agent Skills format, so assistants that read skills can load it as is.

## What the tools can do

The server lists two tools, `ask` and `fact_check`, and both only read. They never send messages, publish, delete, pay or change anyone's access. `fact_check` keeps claims the web contradicts for the studio team to review, and changes nothing a user sees.

## People in the catalogue

The catalogue holds people publicly tied to companies, such as founders, leaders and investors: their name, role, career and public profile links. It is gathered from company websites, official registries, news, job posts and public professional profiles, directly or through data providers. We hold it under our legitimate interest in helping members research markets, as the privacy policy at https://studio.pvalyou.com/privacy sets out. Anyone listed can ask to see, correct or remove their entry by writing to val@pvalyou.com. No account is needed.
