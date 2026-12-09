# Powerbeat

Powerbeat connects your solar system, home battery, EV charger, and grid
connection into one home energy view. This plugin connects your AI assistant to
the Powerbeat MCP server and adds skills that teach it to answer questions about
your home with live data and to control your devices when you ask for it.

## What it does

The plugin adds two skills, one for questions about your home's Power and
Energy and one for getting started, and connects your assistant to the
Powerbeat MCP server. The server's tools can:

- Read live Power flow (kW), Energy totals for today, past days, and months
  (kWh), devices and their status, the solar forecast, rules, manual overrides,
  recent device commands, your account's name and email address, and the
  status of a site's 3D House.
- Send commands to your devices: start or stop charging, set the charging
  current, switch a relay, and set the battery reserve. These change real
  equipment. The assistant asks you to confirm each change, and your role on
  the site still applies.
- Remove a manual override, so that automation manages the device again.
- Upload a 3D House and ask to publish it, for site owners and members who
  build a House with the separate Powerbeat House toolkit: the tools accept the
  finished House package and its view images as a private revision, check
  them, and ask for the revision to be published. They cannot publish it
  themselves: a person opens the review link and clicks Publish in Powerbeat.
  This plugin does not install or run the toolkit.
- Grant upload access only for that House upload: a ticket valid for 15
  minutes. No tool changes who can see or control a site, deletes your data,
  or makes payments.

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
3. Ask, for example, "What is my home using right now?", "How much solar
   Energy did I generate today?", or "Set the charger to 10 A".

## What data it sends

The assistant sends your requests to the Powerbeat MCP server at
`mcp.powerbeat.ai` together with an OAuth access token for your account.
Powerbeat returns the Power, Energy, device, forecast, rule, command, and House
data the tools request, and records each tool call on your site for audit.
A House upload sends only the finished House package, its build recipe, and its
view images, as a private revision of your site. The plugin runs no code on
your computer: it holds only its manifest, the MCP server entry, an icon,
skills, this README, and the license.

You can disconnect the assistant at any time in Powerbeat under Account and
Connected apps. See the [Powerbeat privacy notice](https://powerbeat.ai/en/privacy/).

## License

The plugin manifests and skills are licensed under the Apache License 2.0 (see
`LICENSE`). The Powerbeat service, API, and apps are not covered by this license.
Powerbeat and the Powerbeat logo are trademarks and are not licensed for other
use.
