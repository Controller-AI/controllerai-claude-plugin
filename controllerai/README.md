# Controller AI for Claude

Controller AI is where a company's AI works: the company brain (what the company knows, from its chat, meetings, documents, tasks and data warehouse), the company's skills (how each team does its recurring work), and the workflows, agents and integrations that do that work in the company's apps.

The plugin works in Claude Code, Claude Cowork and Claude chat. It connects to the hosted Controller AI MCP server, which authenticates through Controller AI OAuth with your own account, and bundles fourteen skills that teach Claude the platform:

| Using the workspace | Building |
| --- | --- |
| `controller-ai`: the overview, the order to work in (company skills first, then the brain), and when to confirm | `workflow-build`: flows, steps, triggers, data, AI steps, test runs, publishing |
| `skills`: find, load and follow the company's skills | `agent-build`: instructions, tools, knowledge, memory, testing, publishing |
| `brain`, `metrics`: company questions, catch-ups, documents, tracked numbers | `skill-write`: write and publish a company skill |
| `workflows`: run workflows and read their results | `integration-build`: build an integration from an app's API |
| `integration-actions`, `connections`: act in apps through your own or shared accounts | |
| `agents`, `artifacts`, `sharing`: talk to agents, keep documents, control who can use what | |

Nothing is installed locally.

## Claude Code

From the plugin repository root, test the checkout with:

```bash
claude --plugin-dir ./controllerai
```

To install the checkout through Claude Code's local marketplace flow:

```bash
claude plugin marketplace add . --scope local
claude plugin install controllerai@controllerai-plugin-marketplace --scope local
```

Authenticate the `controllerai` MCP server when Claude Code prompts you. If authentication needs to be renewed, open `/mcp` and authenticate `plugin:controllerai:controllerai` again.

## Claude Cowork

Install the plugin from its GitHub repository. Installing the plugin loads its skills but does not grant access to your Controller AI account by itself. To connect:

1. Open the Controller AI plugin details.
2. Open **Connectors** and select **Connect** for `controllerai`.
3. Complete Controller AI OAuth: sign in to your Controller AI account, or sign up for one, and approve the connection.
4. Start a fresh task and ask Claude to use the Controller AI connector.

## Try it

- `What did we decide about the spring promo, and who owns it?`
- `Run our weekly sales recap the way the team does it.`
- `Build a workflow that posts new Asana tasks tagged urgent to #ops in Slack, test it, and don't publish it yet.`

## Requirements

- Claude Code, Claude Cowork, or Claude chat on a paid plan
- A Controller AI account: sign in, or sign up for one, during MCP authorization
- Network access to `https://mcp.getcontroller.ai/mcp`

Controller AI documentation: <https://docs.getcontroller.ai>

Source: <https://github.com/Controller-AI/controllerai-claude-plugin>

Privacy: <https://getcontroller.ai/privacy-policy>

Terms: <https://getcontroller.ai/terms-of-service>

Support: <https://getcontroller.ai/support> or <hi@getcontroller.ai>

License: [Apache-2.0](./LICENSE)
