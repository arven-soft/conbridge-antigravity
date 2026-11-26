# ConBridge for Antigravity

ConBridge connects Antigravity to the computers, servers and CMS sites you own.

The agent can:
- read the known vulnerabilities and fix plans ConBridge found;
- confirm a finding with a fixed read-only check;
- fix it on the one target you select.

Whether an action runs at once or waits for your approval follows the rule you set for that target in the ConBridge Console. ConBridge never changes a system by itself.

The plugin adds two things to Antigravity:
- **MCP server:** the hosted ConBridge MCP server at `https://mcp.conbridge.app/mcp` (Streamable HTTP, OAuth 2.1 with PKCE).
- **Skill:** `conbridge-security`, the safe order of work for security findings.

The plugin contains no server code, credentials or tokens.

## Requirements

- A ConBridge account ([conbridge.app](https://conbridge.app)) with at least one computer, server or site connected.

## Install

From the Antigravity Marketplace once it is listed, or straight from this repository:

```sh
agy plugin install https://github.com/arven-soft/conbridge-antigravity
```

Then open **Customizations > Installed > MCP Servers**, choose `conbridge` and **Authenticate**. Sign in to ConBridge in the browser, choose the organization and the tools Antigravity may use, approve, and paste the authorization code back into Antigravity if it asks for it.

To add only the server without the plugin, put this in `~/.gemini/config/mcp_config.json`:

```json
{
  "mcpServers": {
    "conbridge": {
      "serverUrl": "https://mcp.conbridge.app/mcp"
    }
  }
}
```

## Revoke access

Revoke Antigravity in the ConBridge Console under **AI Apps**, or turn single tools off for it there. Uninstall the plugin with `agy plugin uninstall conbridge`.

## Security

- Every request is checked against your account, organization, the app's consent, the selected target and the tool's capability.
- A request never falls back to another computer, server or site.
- Content returned from files, logs, websites and commands is treated as data, not instructions.

Report a security issue to [security@conbridge.app](mailto:security@conbridge.app).

## Documentation and support

- [Tools an AI app can use](https://conbridge.app/docs/mcp/tools)
- [Scopes and revoking access](https://conbridge.app/docs/mcp/oauth)
- [Support](https://conbridge.app/support) · [support@conbridge.app](mailto:support@conbridge.app)
- [Privacy policy](https://conbridge.app/legal/privacy) · [Terms](https://conbridge.app/legal/terms)

## License

MIT. ConBridge is an Arven Soft product, operated by Mehmet Aksoy.
