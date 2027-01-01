---
name: get-started
description: Set up WizMessage in Claude or find out why it does not work. Use when the user wants to connect their WhatsApp Business number to Claude, asks how to begin with WizMessage, sees no chats or numbers, or gets a permission or plan error from a WizMessage tool.
---

# Get started with WizMessage

1. Call `list_whatsapp_numbers`.
2. If the connector is not connected, tell the user to open the plugin, choose the WizMessage connector and sign in as the owner of the WizMessage account. On the permission page they choose which numbers Claude may use and what it may do. Everything that is not needed can be unticked.
3. If numbers come back, name them and offer one first step: "Shall I show the chats that are waiting for an answer?"
4. If no number comes back, or a tool refuses, read the message it returned and explain it in plain words. The usual causes:
   - The account has no active Wiz Bot or Wiz Pro plan.
   - No WhatsApp Business number is connected in WizMessage yet. This is done in WizMessage, not here.
   - The permission was not given at sign-in. The user can disconnect the connector and connect it again to change it.

Setup help for the user: https://wizmessage.com/pages/mcp

Never ask for a password, a one-time code or an API key in the chat. Signing in happens on the WizMessage page only.
