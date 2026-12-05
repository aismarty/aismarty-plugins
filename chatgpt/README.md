# AI Smarty for ChatGPT

The `aismarty` folder is the plugin package for the ChatGPT plugin directory. Zip the contents of
the folder (so `plugin.json` sits at the root of the ZIP) and upload it at
https://platform.openai.com/plugins.

- `plugin.json`: listing, review test cases and release notes under `extensions.com.openai`.
- `mcp.json`: the AI Smarty MCP server, `https://aismarty.com/api/mcp`, signed in with OAuth.
- `assets/`: the square icon and logo.
- `skills/`: the same three skills as the Claude plugin.

Reviewer login details are entered in the OpenAI dashboard, never in this repository.
