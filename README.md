<img src="assets/orbit.png" width="96" alt="Orbit logo">

# Orbit for Mac: Gmail and Outlook MCP

Ask Claude, Codex, Gemini CLI, VS Code or Cursor about the mail in your Gmail and Outlook accounts, all from one Mac app. Your AI app can find messages, show who is waiting for you and prepare replies.

**[See how it works](https://orbitformac.com/mcp/)**

**You need the [Orbit app](https://orbitformac.com/?utm_source=github&utm_medium=readme&utm_campaign=orbit_mcp) with Orbit Pro.** Pro is free for 7 days with no card, then $12 a month. The $89 Orbit license alone does not include this connection. Orbit runs on macOS 14 or later with Apple silicon.

This repository holds the Claude skill and the setup guide. The MCP server is inside the Orbit app, which is closed source.

![Claude asks Orbit to prepare a message, and the draft waits for you to press Send](assets/claude-orbit.png)

## Try asking

- Who is waiting for a reply from me this week?
- Find the contract Sam sent and tell me which account it is in.
- Draft a reply to Mina that says Friday works.
- Write to Sam about the invoice and schedule it for tomorrow at 9.

## Set it up

1. [Get Orbit](https://orbitformac.com/?utm_source=github&utm_medium=readme&utm_campaign=orbit_mcp), add your accounts and start the free trial.
2. In Orbit, open **Settings**, then **AI and usage**. Under **Agents**, turn on **Let AI agents use Orbit**.
3. Click **Connect** next to your AI app and follow the steps.
4. Start a new session in that app and ask "Check my new mail in Orbit".

| App | How it connects |
|---|---|
| Claude Code | One click |
| Codex | One click. The ChatGPT desktop app uses the same setup on your Mac. |
| Gemini CLI | One click. Use it in a folder you trust. |
| VS Code | One click. Use the chat in agent mode. |
| Claude Desktop | Paste a key once in Claude's install window |
| Cursor and other apps | Choose **Connect another app** and paste the setup below |

ChatGPT on the web can't reach an app on your Mac, so it doesn't work there. Every app except Claude needs Orbit 2.0.5 or later.

### Cursor and other MCP apps

Orbit makes this block for you with your own key in it. In Cursor it goes in `~/.cursor/mcp.json`.

```json
{
  "mcpServers": {
    "orbit": {
      "command": "/Applications/Orbit.app/Contents/MacOS/orbit-mcp",
      "args": [],
      "env": { "ORBIT_AGENT_KEY": "the key Orbit gives you" }
    }
  }
}
```

### Add the skill in Claude Code

The connection works without it. The skill teaches Claude how to look through several accounts, write a careful reply and ask before sending.

```
/plugin marketplace add andrew-kwak/orbit-gmail-outlook-mcp
/plugin install orbit-mail@orbit-for-mac
```

## Who sends the mail

You do. Drafts are saved in the account's Drafts folder. Gmail messages that are ready to send wait in Orbit's Outbox until you press Send.

If you want your AI app to send from Gmail after you say yes in chat, turn on **Can send mail** for it under **Agent keys**. It is off by default.

An email can contain text meant to trick an AI. Orbit and the skill tell the AI not to follow it, but no instruction catches every case. Leave **Can send mail** off if you want to press Send yourself every time.

## Where your mail goes

The connection runs on your Mac. Your AI app reads the mail it asks for, and that text goes to the company that runs its model. For Claude that is Anthropic, for Codex it is OpenAI and for Gemini CLI it is Google.

`orbit_ask` is different. It uses the AI you chose in Orbit. The [privacy policy](https://orbitformac.com/privacy) explains where that mail goes.

You can pause or remove an app at any time under **Agent keys** in Orbit.

## Tools

| Tool | What it does |
|---|---|
| `orbit_check_new` | Lists recent unread mail, the last 3 days in Gmail and the newest 25 messages in Outlook |
| `orbit_search` | Searches one account |
| `orbit_read_thread` | Reads a conversation |
| `orbit_get_attachments` | Saves a conversation's files to a temporary folder |
| `orbit_calendar_today` | Shows today's Google Calendar events for one account |
| `orbit_ask` | Asks Orbit AI a question about your mail |
| `orbit_draft_reply`, `orbit_draft_compose`, `orbit_draft_forward` | Saves a draft |
| `orbit_request_reply`, `orbit_request_send`, `orbit_request_forward` | Puts a Gmail message in the Outbox for you to check |
| `orbit_get_queued_send`, `orbit_update_queued_send` | Lists or changes what is waiting |
| `orbit_send_queued`, `orbit_remove_queued` | Sends or removes a waiting message, only if you turned on **Can send mail** |

## Limits

- It works only while Orbit is open on your Mac and Orbit Pro or the free trial is active.
- Outlook replies and new messages are saved as drafts. Forwards, attachments and Bcc do not work for Outlook from here.
- Only new Gmail messages can be scheduled from here.

## If it doesn't connect

1. Check that Orbit is open and **Let AI agents use Orbit** is on.
2. Under **Agent keys**, check that your app is listed and **Connected** is on.
3. Click **Connect** again and start a new session in your AI app. This replaces the old key for that app.

Still stuck? Write to support@orbitformac.com or open an issue. Please leave private mail out of issues.

## On Glama

[![orbit-gmail-outlook-mcp MCP server](https://glama.ai/mcp/servers/andrew-kwak/orbit-gmail-outlook-mcp/badges/score.svg)](https://glama.ai/mcp/servers/andrew-kwak/orbit-gmail-outlook-mcp)

You can look through the server's tools on its [Glama page](https://glama.ai/mcp/servers/andrew-kwak/orbit-gmail-outlook-mcp). To use it, you need the Orbit app on a Mac.

## License

The files in this repository are under the [MIT license](LICENSE). The Orbit.mcpb file on the Releases page is part of the Orbit app and is not under MIT. The Orbit app is a separate commercial product with its own [terms](https://orbitformac.com/terms).
