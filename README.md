# SocialMCP

<img src="https://getsocialmcp.com/apple-touch-icon.png" alt="SocialMCP" width="64" height="64">

[SocialMCP](https://getsocialmcp.com) is a social media calendar for X and LinkedIn with a hosted [Model Context Protocol](https://modelcontextprotocol.io/) server. Connect it to GitHub Copilot, or any AI agent, and ask it to post what you shipped today, turn a changelog into an X thread, or plan next week's posts. It writes a version for each network, checks it fits, and schedules it. Every post lands on your SocialMCP calendar, where you can review, edit or cancel it before it goes out.

- **Server URL:** `https://getsocialmcp.com/mcp` (Streamable HTTP)
- **Sign-in:** OAuth. No API key or client ID to set up.
- **Registry name:** `com.getsocialmcp/socialmcp`

This repo holds the server's listing and docs. The server itself is hosted by SocialMCP, so there's nothing to install or run.

## Set up in VS Code (GitHub Copilot)

1. Open the Command Palette and run **MCP: Add Server**, choose **HTTP**, and enter `https://getsocialmcp.com/mcp`. Name it `socialmcp`.

   Or add it to your `mcp.json` yourself:

   ```json
   {
     "servers": {
       "socialmcp": {
         "type": "http",
         "url": "https://getsocialmcp.com/mcp"
       }
     }
   }
   ```

2. Start the server. VS Code opens SocialMCP's sign-in page. Sign in, then click **Allow**.
3. In Copilot Chat, switch to **Agent** mode and ask it to post or schedule something.

## Other agents

SocialMCP works with Claude, ChatGPT, Codex, Cursor, Gemini CLI, OpenClaw, Hermes Agent and any MCP client that supports remote servers with OAuth. Add a remote server named `socialmcp` with the URL above. Step-by-step guides for each agent: [getsocialmcp.com/docs/mcp](https://getsocialmcp.com/docs/mcp).

## Before you connect

You need a SocialMCP account ([start free](https://getsocialmcp.com/signup), no card needed) with your X account or LinkedIn profile connected. SocialMCP posts through the official X and LinkedIn APIs: you sign in to each network on its own page, and SocialMCP never sees your passwords. You can disconnect an agent at any time on the **Agents** page of your SocialMCP dashboard.

## Tools

| Tool | What it does |
| --- | --- |
| `get_account` | Your connected accounts with their posting slots, your plan's limits and usage, your settings, and the current time in your timezone |
| `check_post` | A dry run: how the post looks on each network, character counts, and whether it fits your plan, without posting |
| `create_post` | Publish now, schedule for a time, or add the post to your next open posting slot. Threads on X, full posts on LinkedIn, images |
| `list_posts` | Posts by date range or status (scheduled, published, failed), page by page |
| `get_post` | One post with its result on each network, including live links |
| `update_post` | Edit the text or time of a post that hasn't gone out |
| `cancel_post` | Stop a scheduled post |
| `retry_post` | Post again to the networks where a post failed |
| `delete_post` | Remove a post from SocialMCP (not from the networks) |
| `upload_image` | Store an image from a URL or base64 to attach to posts |
| `set_posting_times` | Set each account's recurring posting slots |
| `update_settings` | Change your timezone, default networks and posting options |
| `connect_account` | A link to connect another X or LinkedIn account |
| `open_dashboard` | A signed-in link to your calendar or one post |

Publishing now can't be undone from SocialMCP: the post goes live on each network straight away. Scheduled posts can be edited or cancelled until they go out.

## Example prompts

- "Post what I shipped today to X and LinkedIn, tomorrow at 9am."
- "Turn the changelog in CHANGELOG.md into an X thread for Monday at 10am."
- "What do I have scheduled this week?"
- "Move my next post to Friday afternoon."

## Support

- Docs: [getsocialmcp.com/docs/mcp](https://getsocialmcp.com/docs/mcp)
- Email: [hello@getsocialmcp.com](mailto:hello@getsocialmcp.com)
- [Privacy](https://getsocialmcp.com/privacy) · [Terms](https://getsocialmcp.com/terms)

## License

[MIT](LICENSE)
