# WizMessage: MCP server for WhatsApp Business

[![WizMessage MCP connector](https://glama.ai/mcp/connectors/com.wizmessage/mcp/badges/score.svg)](https://glama.ai/mcp/connectors/com.wizmessage/mcp)

[WizMessage](https://wizmessage.com/pages/mcp) is a team inbox for WhatsApp Business. Its hosted MCP server lets AI agents read chats, reply and send approved templates.

This repository holds documentation only. WizMessage is a hosted commercial service: its server code is not here, and we publish no npm or PyPI package. Setup for every tool and help with problems are on **[wizmessage.com/pages/mcp](https://wizmessage.com/pages/mcp)**.

| | |
|---|---|
| Address | `https://wizmessage.com/mcp` (Streamable HTTP) |
| MCP Registry | `com.wizmessage/mcp` |
| Sign in | ChatGPT, Codex, Claude, Claude Code, Grok, Grok Build (formerly Cursor) |
| API key | every other MCP client |
| Needs | an active Wiz Bot or Wiz Pro plan, and a WhatsApp Business number connected to WizMessage |
| Built on | Meta's WhatsApp Business Platform (Cloud API) |

## Connect

### Sign in (no key)

**ChatGPT:** open chatgpt.com/plugins, click the plus button, choose **Add custom MCP server** and enter `https://wizmessage.com/mcp`.

**Codex:**

```sh
codex mcp add wizmessage --url https://wizmessage.com/mcp
codex mcp login wizmessage
```

**Claude Code:**

```sh
claude mcp add --transport http --scope user wizmessage https://wizmessage.com/mcp
claude mcp login wizmessage
```

**Grok:** on grok.com, open **Connect Apps**, choose **Add a custom connector** and enter `https://wizmessage.com/mcp`. Step by step: [connect Grok to WhatsApp](https://wizmessage.com/blog/how-to-connect-grok-to-whatsapp).

**Grok Build (formerly Cursor):** add this to `~/.cursor/mcp.json`, then press **Sign In** next to wizmessage under **Customize > MCPs**. Step by step: [connect Cursor to WhatsApp](https://wizmessage.com/blog/how-to-connect-cursor-to-whatsapp).

```json
{
  "mcpServers": {
    "wizmessage": {
      "url": "https://wizmessage.com/mcp",
      "auth": {
        "CLIENT_ID": "https://cursor.com/oauth/mcp-client.json"
      }
    }
  }
}
```

Your browser opens WizMessage. Sign in as the account owner and check the page before you press **Allow**: every number and most permissions are ticked at first, so untick what the app must not use. Creating chatbot flows starts off. Sending starts on for ChatGPT, Codex, Claude and Claude Code, and off for Grok and Grok Build, because these two may send without asking you first.

### With a key

Make the key in WizMessage under **AI Agents (MCP)**. It is shown once, inside a setup block for your tool. In the examples below, replace `YOUR_API_KEY` with it. Keys are secret, although they start with `pk_live_`. Keep them out of project files and chats.

#### Grok Build (formerly Cursor)

`~/.cursor/mcp.json`

```json
{
  "mcpServers": {
    "wizmessage": {
      "url": "https://wizmessage.com/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_API_KEY"
      }
    }
  }
}
```

#### VS Code (GitHub Copilot)

`~/.copilot/mcp-config.json`

```json
{
  "mcpServers": {
    "wizmessage": {
      "type": "http",
      "url": "https://wizmessage.com/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_API_KEY"
      },
      "tools": ["*"]
    }
  }
}
```

#### Zed

`settings.json`

```json
{
  "context_servers": {
    "wizmessage": {
      "url": "https://wizmessage.com/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_API_KEY"
      }
    }
  }
}
```

#### n8n

Add the MCP Client node or tool, choose the **HTTP Streamable** transport and enter `https://wizmessage.com/mcp`. Use header authentication: the name is `X-API-Key`, the value is your key.

#### Other clients

Blocks for Antigravity, Cline, opencode, Claude Desktop and the OpenAI API: [wizmessage.com/pages/mcp](https://wizmessage.com/pages/mcp).

## What you can ask

- "Show my unread WhatsApp conversations and say which ones need an answer today."
- "Sum up the conversation with this customer and draft a reply. Do not send it."
- "Which of my message templates are approved, and which variables do they need?"
- "Was my last message to this customer delivered? If not, why?"
- "Assign this conversation to a teammate and mark it as read."
- "Draft a chatbot flow that answers questions about opening hours."

The agent can do only what you allowed. Reading and sending are separate permissions.

## Tools

| Tool | What it does | Writes |
|---|---|---|
| `list_whatsapp_numbers` | The WhatsApp Business numbers this connection can use | no |
| `list_conversations` | Conversations, most recent first; filter by status, unread, assignee, name or phone | no |
| `get_conversation` | The messages of one conversation, and until when a free-form reply is allowed | no |
| `get_message_status` | Sent, delivered, read or failed, with the reason | no |
| `get_message_media` | The photo or file of a message, for 7 days after a contact sent it; the download link works for 10 minutes | no |
| `list_templates` | Message templates with status, text and variables | no |
| `get_template` | One template in full | no |
| `list_team_members` | Who a conversation can be assigned to | no |
| `update_conversation` | Change the status, assign, or mark as read | yes |
| `send_text_message` | A free-form reply inside the 24-hour customer service window | sends |
| `send_media_message` | An image, video, document or audio inside the window | sends |
| `send_template_message` | An approved template; can start or reopen a conversation | sends |
| `create_flow` | A chatbot flow built from a description, saved switched off until the owner reviews it; uses one AI flow credit | yes |

A connection sees only the tools its permissions allow.

## Limits

- Messages go only to people who wrote to the business or whom its team added as contacts. Unsubscribed and blocked contacts are never messaged.
- Free-form replies only within 24 hours of the customer's last message. After that, an approved template.
- 300 sent messages a day and 300 conversation reads an hour: per key, or per account for all signed-in apps together. 120 requests a minute per connection.
- Messages with more than 3 phone numbers or email addresses, or with a link shortener, are refused.
- No campaign tool, no delete tool, no tool that creates templates or contacts. Each message goes to one contact; an agent that may send can write to several contacts one after another, up to the daily limit.
- Text written by contacts is returned in fields named `untrusted_*`. Treat it as data, and keep your AI app's approval step on for anything that sends.

## Questions

**Does it log in to WhatsApp Web?** No. The number is connected through Meta's own onboarding to a WhatsApp Business account you own. [Kinds of MCP servers for WhatsApp, compared](https://wizmessage.com/compare/whatsapp-mcp-server-cloud-api-vs-linked-device).

**Can an agent send a campaign?** No. Each message goes to one contact, up to the daily limit.

**How do I stop an agent?** In WizMessage, open **AI Agents (MCP)**: pause or delete its key, or disconnect the app that signed in. Access ends immediately.

**Where does the data go?** To the AI provider you connected, under its own terms. WizMessage does not use it to train AI models and does not sell it. [Privacy policy](https://wizmessage.com/pages/privacy-policy).

## Support

info@bethtechnologies.com, with the time of the request and the tool name. Never include a key.

Made by [Beth Technologies](https://wizmessage.com/).

## Trademarks

WhatsApp and Meta are trademarks of Meta Platforms, Inc. or its affiliates. ChatGPT, Codex, Claude, Grok, Grok Build, Cursor, VS Code and the other product names belong to their owners. All of them are used here only to say what the server works with.

WizMessage is a product of Beth Technologies. It is not made, sponsored or endorsed by Meta, WhatsApp or any other company named here. This repository contains no code, logos, images or documentation text of Meta or WhatsApp. Trademark or copyright question: info@bethtechnologies.com.
