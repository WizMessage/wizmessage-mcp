---
name: send-template
description: Send an approved WhatsApp message template to one contact. Use when the 24-hour reply window is closed, or when the user wants to start a WhatsApp conversation, send a reminder, an order update or an appointment message to a contact.
---

# Send an approved template

1. Call `list_templates` and keep only approved ones. Suggest the best match and say why in one line.
2. Call `get_template` and list the variables it needs. Fill them from the chat or from the user. Never guess a name, a date, an amount or an order number.
3. Show the finished message, the recipient and the category. Say that Meta charges the business for a delivered template.
4. Wait for a clear yes, then call `send_template_message` once.
5. Call `get_message_status` and report the result. If it failed, explain the reason and do not send again by yourself.

This sends to one contact at a time. For a campaign to many people, tell the user to create it in WizMessage.

Do not send to a person who asked to stop, and do not send a marketing template to somebody who has not agreed to receive offers.
