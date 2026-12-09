# Powerbeat AI Plugin

See and control your home energy from your AI assistant: live Power flow, solar,
battery, and EV charging through [Powerbeat](https://powerbeat.ai/en/). The
plugin connects your assistant to the Powerbeat MCP server and adds skills that
teach it to use your live data.

The plugin lives in `plugins/powerbeat/`. Its README describes what the plugin
does and what data it sends.

## Install

- Claude (chat, Cowork, and Claude Code): install Powerbeat from the Claude
  directory and enable the Powerbeat connector.
- Claude Code from this repository: run
  `/plugin marketplace add Powerbeat/Powerbeat-Skills`, then
  `/plugin install powerbeat@powerbeat`.
- Codex and the ChatGPT desktop app: run
  `codex plugin marketplace add Powerbeat/Powerbeat-Skills`, then install
  Powerbeat from that marketplace in the Plugins Directory.
- GitHub Copilot CLI: run
  `copilot plugin marketplace add Powerbeat/Powerbeat-Skills`, then
  `copilot plugin install powerbeat@powerbeat`.
- GitHub Copilot in VS Code: turn on agent plugins (`chat.plugins.enabled`),
  then run `/plugin marketplace add Powerbeat/Powerbeat-Skills` and
  `/plugin install powerbeat@powerbeat` in chat.
- Muse Code: run
  `muse plugins marketplace add powerbeat Powerbeat/Powerbeat-Skills`, then
  `muse plugins install powerbeat@powerbeat` for the skills. Muse Code does not
  load a plugin's remote MCP server, so add it with
  `muse mcp add powerbeat --url https://mcp.powerbeat.ai/mcp --user` and sign in
  with `muse mcp login powerbeat`.
- Other assistants that read Agent Skills: add the skills with
  `npx skills add Powerbeat/Powerbeat-Skills` and add
  `https://mcp.powerbeat.ai/mcp` as a remote MCP server. The skills need its
  tools.

Sign in with your Powerbeat account when the assistant asks. You can disconnect
it at any time in Powerbeat under Account and Connected apps.

## Repository layout

- `plugins/powerbeat/`: the plugin, with its manifest and icon
  (`.claude-plugin/`), its MCP server entry (`.mcp.json`), and its skills.
  Claude, Codex, GitHub Copilot, and Muse Code all read this format.
- `.claude-plugin/marketplace.json` and `.agents/plugins/marketplace.json`: the
  marketplaces that Claude Code, Codex, GitHub Copilot, and Muse Code read.

Each commit publishes one plugin version, built from Powerbeat's source.

## License

The plugin manifests and skills are licensed under the Apache License 2.0 (see
`LICENSE`). The Powerbeat service, API, and apps are not covered by this license.
Powerbeat and the Powerbeat logo are trademarks and are not licensed for other
use.
