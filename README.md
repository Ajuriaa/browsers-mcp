# browsers-mcp

An MCP server that gives an AI agent a real browser to debug with. It can open pages, click and type, read the console and network traffic, inspect the DOM and styles, check storage and cookies, and take screenshots, all from a chat with Claude or any other MCP client.

Built with TypeScript, Playwright and the official MCP SDK.

## Why

I wanted Claude Code to test my own apps the way I do: open the page, click through the flow, look at the console and the failing request, and tell me what broke. This server exposes the DevTools I use every day as MCP tools.

## Tools

| Area | Tools |
|---|---|
| Session | `browser_launch` (Chrome, Edge or Firefox, headed or headless), `browser_close`, `browser_new_context`, `browser_list_contexts`, `browser_close_context`, `browser_emulate_device` |
| Pages and navigation | `browser_new_page`, `browser_list_pages`, `browser_select_page`, `browser_navigate`, `browser_go_back`, `browser_go_forward`, `browser_reload` |
| Interaction | `browser_click`, `browser_type`, `browser_fill`, `browser_hover`, `browser_press_key`, `browser_select_option` |
| Inspection | `browser_screenshot`, `browser_get_html`, `browser_get_text`, `browser_query_selector`, `browser_get_styles`, `browser_generate_pdf` |
| Network | `browser_network_get_requests`, `browser_network_get_request_detail` |
| Console | `browser_console_get_messages` |
| JavaScript | `browser_evaluate` |
| Storage | `browser_get_cookies`, `browser_set_cookie`, `browser_get_local_storage`, `browser_get_session_storage` |
| Performance | `browser_get_performance_metrics` |

Each browser context keeps its own cookies and storage, so an agent can test two users side by side. Long outputs (HTML, text, response bodies) are trimmed so they don't flood the model's context.

## Setup

```bash
git clone https://github.com/Ajuriaa/browsers-mcp.git
cd browsers-mcp
npm install
npx playwright install   # only needed for Firefox, Chrome uses your installed copy
npm run build
```

Add it to Claude Code:

```bash
claude mcp add browsers -- node /absolute/path/to/browsers-mcp/dist/index.js
```

Or to any MCP client config:

```json
{
  "mcpServers": {
    "browsers": {
      "command": "node",
      "args": ["/absolute/path/to/browsers-mcp/dist/index.js"]
    }
  }
}
```

## Example

> Open localhost:3000, log in with the test user, go to the settings page and tell me why the save button does nothing.

The agent launches Chrome, fills the login form, clicks through, reads the console error and the failed request, and comes back with the cause.

## License

MIT
