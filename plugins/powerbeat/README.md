# Powerbeat

Powerbeat connects your solar system, home battery, EV charger, and grid
connection into one home energy view. This plugin connects your AI assistant to
the Powerbeat MCP server and adds skills that teach it to answer questions about
your home with live data, control your devices when you ask for it, and build
the 3D House that Powerbeat shows for your home.

## What it does

- Reads live Power flow (kW), Energy totals for today, past days, and months
  (kWh), devices and their status, the solar forecast, rules, manual overrides,
  and recent device commands.
- Starts or stops charging, sets the charging current, switches relays, sets the
  battery reserve, and clears manual overrides. The assistant asks you to
  confirm each device change, and your role on the site still applies.
- Guides House authoring for site owners and members: with the Powerbeat House
  toolkit on your computer, the assistant builds and checks a 3D House of your
  home and uploads it as a private revision. A person reviews it and publishes
  it in Powerbeat.

## How to use it

1. Install the plugin:
   - Claude (chat, Cowork, and Claude Code): install Powerbeat from the Claude
     directory and enable the Powerbeat connector.
   - Claude Code from this repository: run
     `/plugin marketplace add Powerbeat/Powerbeat-Skills`, then
     `/plugin install powerbeat@powerbeat`.
   - Codex and the ChatGPT desktop app: run
     `codex plugin marketplace add Powerbeat/Powerbeat-Skills`, then install
     Powerbeat from that marketplace in the Plugins Directory.
   - Other assistants that read Agent Skills: add the skills with
     `npx skills add Powerbeat/Powerbeat-Skills` and add
     `https://mcp.powerbeat.ai/mcp` as a remote MCP server. The skills need its
     tools.
2. Sign in with your Powerbeat account when the assistant asks, and review the
   access on the Powerbeat consent screen.
3. Ask, for example, "What is my home using right now?", "Set the charger to
   10 A", or "Build a 3D House of my home".

## What data it sends

The assistant sends your requests to the Powerbeat MCP server at
`mcp.powerbeat.ai` together with an OAuth access token for your account.
Powerbeat returns the Power, Energy, device, forecast, rule, command, and House
data the tools request, and records each tool call on your site for audit.

House authoring runs on your computer. The assistant runs the Powerbeat House
toolkit with Bun, downloaded from `powerbeat.ai` in the exact version that
Powerbeat names, together with your own Blender. Your source models, plans, and
photos stay on your computer. Only the finished House package, its build
recipe, and its view images are uploaded to Powerbeat, as a private revision
of your site.

You can disconnect the assistant at any time in Powerbeat under Account and
Connected apps. See the [Powerbeat privacy notice](https://powerbeat.ai/en/privacy/).

## License

The plugin manifests and skills are licensed under the Apache License 2.0 (see
`LICENSE`). The Powerbeat service, API, and apps are not covered by this license.
Powerbeat and the Powerbeat logo are trademarks and are not licensed for other
use.
