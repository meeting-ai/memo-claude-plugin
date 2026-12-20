# Meeting.ai plugin for Claude

![Meeting.ai in a meeting room, with the Meeting.ai notetaker on the table](assets/banner.webp)

Record, read, and share your meeting notes with Claude.

With meeting notes as context, Claude can get things done accurately from what was decided
in your meetings.

Connect Claude with your Meeting.ai account to get access to your meeting summaries,
transcripts, and visual notes, from in-person meetings and from Zoom, Google Meet, and Teams.

Once connected, ask Claude to...

- Brief me before my 3pm sync, find what we decided about pricing in last week's update
- Send the Meeting.ai notetaker to my Google Meet and take notes
- Summarize the decisions and action items from my last meeting
- Create a slide based on our decision from yesterday's project standup meeting
- Draft the follow-up email for my last client meeting, with decisions, owners and next steps

Claude can only see the meeting notes that your Meeting.ai account can access. Sending the
notetaker to an online meeting requires a subscription plan, coins, or meeting credits.

## Install

Inside Claude Code, add the Meeting.ai marketplace and install the plugin:

```
/plugin marketplace add meeting-ai/memo-claude-plugin
/plugin install meeting-ai@meeting-ai
```

Or from your terminal:

```bash
claude plugin marketplace add meeting-ai/memo-claude-plugin
claude plugin install meeting-ai@meeting-ai
```

> _The plugin is also on its way to the Claude plugin directory. Once listed there, it will be
> installable with one click from Cowork or the directory page._

## Connect your account

The first time Claude reaches for a Meeting.ai tool, it asks you to sign in. Run `/mcp`, pick
`meeting-ai`, and choose **Authenticate**. Your browser opens the Meeting.ai sign-in page.
Sign in with the account you use for the Meeting.ai app and approve the connection.

That is the whole setup. No API key, nothing to paste. The plugin stores nothing on its own;
Meeting.ai's login handles it, and you can revoke the connection any time in the Meeting.ai
web app under Settings › MCP & CLI. If you don't have an account yet, create one at
[meeting.ai](https://meeting.ai).

## Try it

Ask Claude:

> Summarize the decisions and action items from my last meeting.

Once Claude retrieves your meeting from Meeting.ai, you're connected.

## Everything else

Once you are connected, Claude also knows how to tag meetings and Drive files with the tags
you already use, rename files, look up and tidy contacts,
and switch between your workspaces. You do not need to
learn any of that up front. Ask for what you want in plain words, and Claude uses the right
tool or tells you it is done in the web app instead.

Some actions, such as recording or redrawing a meeting's visual note, use your Meeting.ai
subscription or coins. Claude mentions this before doing one. If your account has
no active subscription or coins, Claude tells you and stops.
Exports cost no coins. An export saves a file to your Drive, so a storage-debt limit can
refuse it.

When you ask Claude to share a meeting, it turns on a public link. The link shows the notes
and, by default, the transcript. It has a PIN by default, and Claude gives you the PIN with the
link. It removes the PIN only if you ask.

## What is in this repository

| Path | Purpose |
|---|---|
| `.claude-plugin/plugin.json` | Plugin manifest, including the Meeting.ai MCP server at `https://mcp.meeting.ai/mcp` |
| `.claude-plugin/marketplace.json` | Lets Claude Code install the plugin straight from this repository |
| `skills/` | The guidance Claude follows for recording, editing notes, setup, and everything else |

The MCP server itself is a hosted service operated by Meeting.ai. This repository contains no
server code and no credentials.

## Links

- Connection guide, for Claude and other assistants: https://meeting.ai/mcp
- Website: https://meeting.ai
- Privacy policy: https://meeting.ai/privacy
- Terms of service: https://meeting.ai/terms
- Support: support@meeting.ai

## License

Apache License 2.0. See [LICENSE](LICENSE). The Meeting.ai name, logo, and artwork are trademarks
of Meeting.ai and are not covered by the license; see [NOTICE](NOTICE).
