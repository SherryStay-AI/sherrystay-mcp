<p align="center"><img src="assets/logo-400.png" width="160" alt="SherryStay logo: a gold S on a globe"></p>

# SherryStay MCP server

Search, compare and price hotels worldwide from your AI assistant, then book on [SherryStay.com](https://sherrystay.com).

This is a hosted (remote) MCP server. There is nothing to install or build, and no account or API key is needed. This repository holds documentation only.

- **Endpoint:** `https://mcp.sherrystay.com/mcp`
- **Transport:** Streamable HTTP
- **Authentication:** none
- **Official MCP Registry:** `com.sherrystay/sherrystay`
- **Full documentation:** https://sherrystay.com/en/ai-assistants

## Connect

### Claude (claude.ai and Claude Desktop)
Open Settings, then Connectors, and add a custom connector with this URL:

```
https://mcp.sherrystay.com/claude/mcp
```

### Claude Code

```bash
claude mcp add --transport http sherrystay https://mcp.sherrystay.com/mcp
```

### ChatGPT
Open [SherryStay in ChatGPT](https://chatgpt.com/plugins/plugin_asdk_app_6aef8462763c8191b73aca96540e2a35) and add it, or search for SherryStay in the ChatGPT app directory.

### Cline
In the Cline panel, open **MCP Servers**, then the **Remote Servers** tab. Enter the name `sherrystay`, the URL `https://mcp.sherrystay.com/mcp`, choose **Streamable HTTP**, and click **Add Server**.

Or add this to `cline_mcp_settings.json`:

```json
{
  "mcpServers": {
    "sherrystay": {
      "type": "streamableHttp",
      "url": "https://mcp.sherrystay.com/mcp",
      "disabled": false,
      "autoApprove": []
    }
  }
}
```

### Any other MCP client
Add a remote MCP server with the URL `https://mcp.sherrystay.com/mcp` (Streamable HTTP, no authentication).

## What you can ask

- "Find me a hotel in Eilat for 2 adults for three nights next month, under $250 a night."
- "Hotels in Paris for 2 adults and kids aged 4 and 9, 4 stars or more."
- "Compare the first and third option."
- "Show room options for the second hotel."
- "Give me the link to that hotel."

## Tools

All tools are read-only.

| Tool | What it does |
| --- | --- |
| `search_destinations` | Finds cities, regions, landmarks and hotels by name. |
| `search_hotels` | Searches availability for a destination, dates and guests, with optional budget and star filters. |
| `get_more_results` | Re-reads an earlier search: waits for prices still loading, or applies a different filter, sort or count. |
| `compare_hotels` | Compares 2 to 4 hotels from an earlier search: price, stars, guest score and distance to the centre. |
| `get_hotel_details` | Stars, guest score, address, check-in and check-out times and a photo. No prices. |
| `get_room_offers` | Room options for one hotel and stay: room name, meal plan, refundability, free-cancellation deadline and a live total price quote. |
| `get_hotel_page_link` | A link to the hotel page on SherryStay.com with dates and guests filled in. |

## How booking works

Nothing is booked or paid inside the assistant. To book, open the hotel's page on SherryStay.com, where your dates and guests are already filled in. The final price is confirmed there before you pay.

## Limits

Up to 30 nights per stay, 5 rooms, 8 adults and 6 children (aged 0 to 17) per room, and check-in up to 500 days ahead.

## Privacy and support

Section 15 of the [Privacy Policy](https://sherrystay.com/en/legal/privacy) explains what we receive through an AI assistant and how long it is kept.
Help: office@1000-2000.com or https://sherrystay.com/en/contact
