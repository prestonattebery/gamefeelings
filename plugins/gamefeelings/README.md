# GameFeelings

Real game UI and gameplay references for your AI agent. GameFeelings is a library of clips from shipped games: shops, battle passes, results screens, HUDs, onboarding and more. This plugin connects your agent to it, so it can search the library and look at the actual frames before it builds your game's UI.

## Install

In Claude Code:

```sh
claude plugin marketplace add prestonattebery/gamefeelings
claude plugin install gamefeelings@gamefeelings
```

Then run `/mcp`, pick **gamefeelings** and choose **Authenticate**. Setup for other clients is in the [repository README](https://github.com/prestonattebery/gamefeelings#readme).

## What your agent can do

- **Find the screen**: search clips by words, game, platform or UI tag (`search_clips`, `list_games`).
- **Look at it**: get a clip's poster and frames, or a premium clip's frame sheet, as images (`get_clip`, `get_implementation_brief`).
- **Know your taste**: read your saves, collections and timestamped notes, and add to them (`list_saved_clips`, `get_collection`, `list_notes`, `add_note`, `save_clip`).
- **Follow a playbook**: load the skills you saved, such as the guides for shipping to Discord, Poki, CrazyGames and Snapchat (`list_skills`, `get_skill`).

Reads cover public clips and skills plus your own saves, collections and notes. Writes only touch your notes, your saves and the web games you deploy.

## Sign-in

The server is `https://gamefeelings.web.app/mcp` (Streamable HTTP). Sign-in uses OAuth with your GameFeelings account. The first time your agent connects, your browser opens GameFeelings and you click Allow. There's no API key to paste.

## Try asking

- "Find 5 shop screens from shipped mobile games on GameFeelings, look at their frames, and summarize how they present currency, bundles and discounts."
- "Read my GameFeelings notes on the battle pass clips I saved and turn them into a one-page UI spec with states and transitions."
- "Show me level-up popups from classic games on GameFeelings, then save the two best ones to my 'Juice' collection with a note on why."

More: https://www.gamefeelings.net/connect
