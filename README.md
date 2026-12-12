# Facebook MCP Server

Post to a Facebook Page, schedule posts with photos or a video, read the comments and reply to them, answer Messenger conversations, and pull the insights, from Claude, ChatGPT, Cursor or any client that speaks the Model Context Protocol.

```
You: post these three photos on our Facebook Page tomorrow at 10, with a short caption
Claude: [upload_facebook_media] [schedule_facebook_post] Scheduled for Dec 2, 10:00.
```

The post goes out through the Facebook Graph API on a connected Page. Nothing has to be confirmed in the Facebook app afterwards.

## Install

The server runs over stdio and needs one environment variable: a Breakreach API key, which is what holds your connected Facebook Page. Sign up at [breakreach.com](https://www.breakreach.com), start the trial, connect your Facebook Page, then take the key from **Settings → API & MCP**. Breakreach is a paid service: without an active trial or plan the API answers 402.

**Claude Code**

```bash
claude mcp add facebook --env BREAKREACH_API_KEY=br_your_key -- npx -y @breakreach/facebook-mcp
```

**Claude Desktop** — `claude_desktop_config.json`

```json
{
  "mcpServers": {
    "facebook": {
      "command": "npx",
      "args": ["-y", "@breakreach/facebook-mcp"],
      "env": { "BREAKREACH_API_KEY": "br_your_key" }
    }
  }
}
```

**Cursor** — `~/.cursor/mcp.json`, same block as above.

**ChatGPT, and anything that wants a remote server**: ChatGPT connectors cannot run a local command, so point it at the hosted Breakreach server instead, `https://api.breakreach.com/mcp`, which covers Facebook and 20 other networks behind OAuth. Setup per client: [breakreach.com/agents](https://www.breakreach.com/agents).

## Tools

| Tool | What it does |
| --- | --- |
| `list_facebook_accounts` | The connected Facebook Pages and their ids. Call it first. |
| `post_to_facebook` | Publish now on a Page: text alone, up to 10 photos, or one video. |
| `schedule_facebook_post` | Put it on the calendar at a time, at the next free slot, or as a draft. |
| `get_next_facebook_slot` | The next free slot in the posting schedule. |
| `upload_facebook_media` | A local file to an https URL Facebook can fetch. |
| `list_facebook_posts` | Drafts, scheduled, published and failed, with their ids. |
| `get_facebook_post_metrics` | Views, reactions, comments, shares. |
| `get_facebook_insights` | Reach, reactions by type, clicks and video watch time for one post, on Facebook alone. |
| `get_facebook_account_stats` | Followers per Page. |
| `list_facebook_comments` | Recent comments on your posts, with the ids needed to reply. |
| `reply_to_facebook_comment` | A public reply under a comment. |
| `list_facebook_conversations` | The Page's Messenger inbox. |
| `get_facebook_conversation` | The messages of one conversation. |
| `send_facebook_dm` | Reply to a Messenger conversation. |

Every tool is named after the network, so an assistant reaches for the right one without being told which server to use. Set `BREAKREACH_WORKSPACE` if the account has several workspaces and you want one of them by default.

## What Facebook allows, and what this does about it

These are the platform's rules, not ours, and they are the part that usually breaks a home-made integration:

- **Pages only.** Facebook does not let any app post to a personal profile. You choose which Pages to connect, and you have to be an admin of them.
- **Photos and video.** Up to 10 photos go out together in one post, or one video. When both are sent, the video goes out.
- **Messenger** can be answered inside 24 hours of the person's last message. After that the window is closed and the send fails. A Page cannot write first.
- **Comments** are read up to 500 per post, with their replies. On a post with more, the rest is only on Facebook.
- **Each comment belongs to one Page.** A reply has to name the Page the comment was made on (`accountId`), or Facebook answers that it cannot find it.
- **No groups.** Facebook closed its Groups API to third parties in 2024.

## Why a single-network server

An assistant handed two dozen tools spread over twenty-one networks spends its first turn working out which one it wants. Handed `post_to_facebook`, it posts. If you do want every network in one place (Facebook, Instagram, TikTok, LinkedIn, X, YouTube, Threads, Pinterest, Bluesky, Reddit, Telegram, Discord, Slack, Mastodon, Pixelfed, WordPress, Ghost, Dev.to, Hashnode, Tumblr, Google Business Profile), that is the hosted server at `https://api.breakreach.com/mcp`.

Sister servers, same shape: [instagram-mcp](https://github.com/Breakreach/instagram-mcp), [linkedin-mcp](https://github.com/Breakreach/linkedin-mcp), [tiktok-mcp](https://github.com/Breakreach/tiktok-mcp), [youtube-mcp](https://github.com/Breakreach/youtube-mcp), [twitter-mcp](https://github.com/Breakreach/twitter-mcp), [threads-mcp](https://github.com/Breakreach/threads-mcp), [pinterest-mcp](https://github.com/Breakreach/pinterest-mcp).

## Questions people actually ask

**Is it free?** This server is MIT licensed, and free to use and change. It talks to Breakreach, which is paid: plans start at $29 a month and there is a 7-day trial. The key needs one of the two, for reading as well as publishing.

**Does it post without me confirming?** Yes. It is a direct publish on the connected Page.

**Can it post to my personal profile or to a group?** No. Facebook allows neither through its API.

**Does it read my messages?** Only when you call the inbox tools, and only on the Pages you connected.

**Can it run without Breakreach?** No. The Meta-reviewed app and its permissions, the Page tokens and the photo and video upload flows live there. A Facebook integration is mostly that work, not the HTTP call.

## Build it yourself

```bash
npm install
npm run build
node scripts/smoke.mjs   # MCP handshake, then the tool list
```

MIT licensed. Issues and pull requests welcome.
