# GameFeelings MCP

Connect your AI agents directly to [GameFeelings](https://www.gamefeelings.net), a library of real game UI and gameplay clips. Your agent searches the library, looks at the actual frames, and works from your saves and notes before it builds your game's UI.

- **Server:** `https://gamefeelings.web.app/mcp` (Streamable HTTP)
- **Sign-in:** OAuth with your GameFeelings account. The first time your client connects, your browser opens GameFeelings and you click Allow. No API key to paste.
- **Plan:** the MCP is part of the free plan. Usage resets every 5 hours.

## Connect your tool

### Claude Code

Install the plugin from this repo:

```sh
claude plugin marketplace add prestonattebery/gamefeelings
claude plugin install gamefeelings@gamefeelings
```

Or add the server directly:

```sh
claude mcp add -s user --transport http gamefeelings https://gamefeelings.web.app/mcp
```

Then start `claude`, run `/mcp`, pick **gamefeelings** and choose **Authenticate**.

### Claude (web and desktop)

Open **Settings → Connectors**, choose **Add custom connector**, name it GameFeelings and paste `https://gamefeelings.web.app/mcp`. Click **Connect** and approve in your browser.

### Cursor

Paste this into `~/.cursor/mcp.json`, then in **Cursor Settings → MCP** click **Needs login** next to gamefeelings:

```json
{ "mcpServers": { "gamefeelings": { "url": "https://gamefeelings.web.app/mcp" } } }
```

### Codex

```sh
codex mcp add gamefeelings --url https://gamefeelings.web.app/mcp
codex mcp login gamefeelings
```

### ChatGPT

In ChatGPT's settings, open **Apps → Advanced settings** and turn on **Developer mode**. Choose **Create**, name it GameFeelings, pick **OAuth** and paste `https://gamefeelings.web.app/mcp`.

### VS Code

Run **MCP: Add Server**, choose **HTTP** and paste `https://gamefeelings.web.app/mcp`. When the server starts in Copilot Chat's Agent mode, VS Code asks you to sign in.

### Gemini CLI

Install the extension from this repo:

```sh
gemini extensions install https://github.com/prestonattebery/gamefeelings
```

Or add the server directly:

```sh
gemini mcp add --transport http gamefeelings https://gamefeelings.web.app/mcp
```

Then start `gemini` and run `/mcp auth gamefeelings`.

### Cline

Add this to `cline_mcp_settings.json`, then connect and sign in when Cline asks. [llms-install.md](llms-install.md) has the details.

```json
{ "mcpServers": { "gamefeelings": { "type": "streamableHttp", "url": "https://gamefeelings.web.app/mcp" } } }
```

### Zed

In **Settings → AI → MCP Servers**, choose **Add Server → Add Remote Server** and paste the URL, or add this to `settings.json`. Zed asks you to sign in when it connects.

```json
{ "context_servers": { "gamefeelings": { "url": "https://gamefeelings.web.app/mcp" } } }
```

### opencode

```sh
opencode mcp add gamefeelings --url https://gamefeelings.web.app/mcp --global
opencode mcp auth gamefeelings
```

### Devin

In Devin, open **Customize → MCPs** and click **+ → New MCP** (admins can choose **Add custom MCP** to add it for the whole organization). Name it GameFeelings, pick **HTTP** as the transport, paste `https://gamefeelings.web.app/mcp` as the server URL and leave **Authentication** on **Automatic**. Click **Add**, then **Connect** and approve in your browser. **Test tools** checks the connection.

### Perplexity

Open **Plugins**, choose **Add custom → Add MCP connector → Remote**, name it GameFeelings and paste `https://gamefeelings.web.app/mcp`. Under **Advanced**, set **Authentication** to **OAuth** and **Transport** to **Streamable HTTP**, tick the acknowledgement and click **Add as plugin**, then sign in. Organization admins can add it for everyone under **Organization settings → Connectors → Custom connector**.

### Any other MCP client

Any client that supports remote servers over Streamable HTTP with OAuth works. Point it at `https://gamefeelings.web.app/mcp`. The server answers `401` with OAuth metadata, and the client opens the sign-in. Clients without OAuth can use a personal token from [Settings](https://www.gamefeelings.net/settings) as an `Authorization: Bearer` header.

## What your agent can do

| Tool | Does |
|---|---|
| `search_clips` | Search clips by words, game, platform, UI tag, art style, theme, vibe or color |
| `get_clip` | A clip's details, your notes on it, and its frames (or a premium clip's frame sheet) as images |
| `get_implementation_brief` | A reference package for building from several clips: frames, notes and a checklist |
| `list_games` | Every game in the library, with clip counts |
| `list_saved_clips`, `list_collections`, `get_collection` | Your saves and collections |
| `list_notes`, `add_note` | Your timestamped notes on clips |
| `save_clip` | Save a clip, optionally into a collection |
| `list_skills`, `get_skill` | Skills you saved, such as the guides for shipping to Discord, Poki, CrazyGames and Snapchat |
| `list_assets` | Shared UI kits, icons, sprites and audio |
| `deploy_web_game` and related tools | Put your web game online at a private or shareable link |

Reads cover public clips and skills plus your own saves, collections and notes. Writes only touch your notes, your saves and the web games you deploy. You can disconnect an app at any time in [Settings](https://www.gamefeelings.net/settings).

## Try asking

- "Find 5 shop screens from shipped mobile games on GameFeelings, look at their frames, and summarize how they present currency, bundles and discounts."
- "Read my GameFeelings notes on the battle pass clips I saved and turn them into a one-page UI spec with states and transitions."
- "Show me level-up popups from classic games on GameFeelings, then save the two best ones to my 'Juice' collection with a note on why."

## Links

[Support](https://www.gamefeelings.net/support) · [Privacy](https://www.gamefeelings.net/privacy) · [Terms](https://www.gamefeelings.net/terms)
