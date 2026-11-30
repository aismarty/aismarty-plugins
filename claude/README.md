# AI Smarty for Claude

This plugin connects Claude to your AI Smarty account so you can run the AI agents on your website and WhatsApp from a conversation. It adds one server, `aismarty`, at `https://aismarty.com/api/mcp`, and three skills: set up a support agent, weekly agent report, and install the widget in your codebase.

## Install

In Claude Code:

```
/plugin marketplace add aismarty/aismarty-plugins
/plugin install aismarty@aismarty
```

The source is at https://github.com/aismarty/aismarty-plugins. Setup steps for other assistants are at https://aismarty.com/assistant-plugin.

## Sign in and access

The plugin signs in to AI Smarty with OAuth. You approve it on an AI Smarty consent screen, where you choose the workspace and either read only access or read and change access. Reading chat transcripts is a separate box, Read conversations, which starts unticked. The assistant never asks for, and never sees, your password, tokens or card details. You can disconnect it at any time in AI Smarty under Settings, Connections, and it stops working at once.

## What the tools do

**Set up**
- `get_account_status` shows your email verification and billing state.
- `list_agents` and `get_agent` show your AI agents, which are live, the setup checklist and the next step.
- `create_agent_from_website` creates an AI agent from a website address and starts reading the site.
- `publish_agent` makes an AI agent live, or sets it back to draft.

**Knowledge**
- `add_knowledge` adds a web page, pasted text or an attached document. When no file can be attached, it returns the upload link instead.
- `list_knowledge` lists what the AI agent has learned from, with storage used.
- `remove_knowledge` removes one source.
- `update_instructions` changes the AI agent's instructions.

**Testing**
- `test_agent` asks the AI agent up to three test questions. Nothing is saved to conversations or leads.

**Channels**
- `get_channel_status` shows whether the website chat is live, WhatsApp is connected and healthy, and a calendar is connected.
- `get_whatsapp_connect_link` returns a link to connect a WhatsApp number in the browser, where WhatsApp is available.

**Inbox and leads**
- `list_inbox_needing_reply` lists chats waiting for a person to reply: who, which AI agent, why it is waiting, and whether the WhatsApp reply window is still open. It does not include message text.
- `list_leads` lists leads with masked contacts.
- `get_lead_contact` returns the full contact for one named lead.
- `update_lead_status` marks a lead as new, contacted, won, lost or archived.

**Conversations** (only with Read conversations ticked)
- `search_conversations` finds conversations by a customer's name, email or phone.
- `get_conversation` reads the newest 100 messages of one conversation, with the lead's contact details masked.

**Reporting**
- `get_summary` gives counts for today or the last 7 days.
- `list_unanswered_questions` shows what the AI agent could not answer.
- `answer_unanswered_question` saves your own answer as knowledge.

**Forms**
- `draft_form` drafts a form from one sentence and saves nothing.
- `save_form` saves it.

**Booking**
- `draft_booking_setup` drafts hours and appointment kinds and saves nothing.
- `save_booking_setup` saves them, with the cancel and move rules and reminders.
- `get_calendar_connect_link` returns a link to connect your calendar in the browser.
- `list_bookings` lists upcoming appointments and group sessions with places left, and booking requests waiting for your team.
- `get_group_setup` shows locations with their opening hours, group bookings and classes, and the group booking rules.
- `draft_group_setup` drafts a change to group bookings from one sentence and saves nothing.
- `save_group_setup` saves locations, group bookings and their rules. If a change touches people who already booked, nothing is saved until you answer the question it asks.

**Appearance and install**
- `update_appearance` changes colours, launcher text, welcome message, position and theme.
- `set_avatar` sets the avatar from an attached image, or returns the upload link.
- `check_widget_installed` checks that the widget is on a page of your site.

## What is sent and fetched

The assistant sends the tool inputs to AI Smarty, for example a website address, pasted text or an attached file. `create_agent_from_website` and `add_knowledge` fetch pages of the website you give them. `check_widget_installed` fetches one page of your own allowed domain and returns only whether the widget is present. Text written by customers comes back as plain text, and contacts are masked in lists. Changes ask for your confirmation before they run.

Billing, plan changes, payments, deleting AI agents or leads, and replying to customers are not available here. They stay in the AI Smarty dashboard.

## Help

Setup guides and questions: https://aismarty.com/assistant-plugin. Support: support@aismarty.com.

## Licence

MIT. See the LICENSE file at the root of this repository.
