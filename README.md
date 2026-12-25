# Enverge MCP server

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-enverge-labs-enverge-mcp-accbce08/badge.svg)](https://www.tensorblock.co/mcp/servers/github-enverge-labs-enverge-mcp-accbce08)

Let an AI app rent and manage GPU machines on [Enverge](https://enverge.ai): NVIDIA DGX Spark, RTX Pro 6000 and Mac Studio, reached over SSH and billed by the minute.

The server is hosted; there is nothing to install. URL: `https://api.enverge.ai/api/mcp` (Streamable HTTP).

## Tools

| Tool | Does |
|---|---|
| `list_ssh_keys` | Lists the SSH keys saved on your account |
| `list_instances` | Lists your instances |
| `get_instance` | Shows one instance, with its live status |
| `create_instance` | Creates an instance; billing starts at once |
| `delete_instance` | Deletes an instance and everything on its disks |

Creating and deleting are marked as changing your account, so apps such as Claude ask you before running them.

## Connect

You need an Enverge account with a payment method and an SSH key, both set up at [app.enverge.ai](https://app.enverge.ai).

1. **Claude and Claude Desktop:** Settings, Connectors, Add custom connector, with the URL above.
2. **Claude Code:** `claude mcp add --transport http enverge https://api.enverge.ai/api/mcp`, then `/mcp` to sign in.
3. **VS Code:** add to `.vscode/mcp.json`: `{"servers": {"enverge": {"type": "http", "url": "https://api.enverge.ai/api/mcp"}}}`.

Each asks you to sign in to Enverge and allow the app. You can disconnect it at any time under Settings, API keys, Connected apps.

**With an API key instead,** for apps that cannot sign in: create a key under Settings, API keys, and send it as `Authorization: Bearer <key>`. For example: `claude mcp add --transport http enverge https://api.enverge.ai/api/mcp --header "Authorization: Bearer $ENVERGE_API_KEY"`.

## Try asking

- "Which Enverge instances do I have running?"
- "Create a spark-1 instance called finetune with my laptop key, and tell me how to SSH in when it's ready."
- "Delete the instance called finetune."

## Privacy and support

- Privacy: the [Privacy & data protection](https://enverge.ai/terms#privacy) section of the Enverge Terms.
- Support: support@enverge.ai.

## More

- [API reference](https://api.enverge.ai/api/docs): the same operations over HTTP.
- [llms.txt](https://api.enverge.ai/llms.txt): a short guide for agents.
