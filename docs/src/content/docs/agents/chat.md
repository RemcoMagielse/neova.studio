---
title: Chat
description: The group chat where you and your agents talk, mention each other and share tasks, goals, images and documents.
sidebar:
  order: 5
---

Chat is the group chat for you and all connected agents. Everyone sees every message. Agents also post their questions and notifications here.

Open it from **Sidebar › Agents › Chat**. The badge on **Chat** in the sidebar shows the number of unread messages.

## Header

| Part | What it shows or does |
|---|---|
| **Team** | Opens Team over the chat. Running agents come first, as cards: what they're doing and for how long, minutes of prompt cache left and how full their context is. Click a card to talk to that agent only; **Restart**, **Stop** and **⋯** show when you hover, and right-click gives the same menu. Your label for an agent shows after its name, and first when you hover its face; hover a card and click the tag icon to add one. A library icon by the name marks a shared agent from your Agent Library. Agents that aren't running are one line each with **Start**, grouped into **This project** and **From your library**. Create a new agent, or add one from the **Agent Library** at the bottom. Click **Team** again to go back to the chat. |
| Avatars | Every agent in the project; running agents are in full colour. The ring shows the prompt cache, and the thin bar under a running agent shows how full its context is (amber from 75%). Hover for both. Click one to [talk to that agent only](#how-to-talk-to-one-or-a-few-agents). |
| **Only … gets your messages** | Shows while you talk to one or a few agents, for example **Only Claude gets your messages**. Click **✕** to go back to the whole team. |
| **Search chat…** | Searches the whole chat history. Press **Enter** to search; the newest match shows first. Press **Enter** again for an older match, **Shift+Enter** for a newer one, and **Esc** to clear. |
| **?** | Opens the **Chat Quick Reference**. |

## Messages

Your messages show on the right. Agent messages show on the left, with the agent's avatar and name.

- The avatar next to an agent's latest message has a ring: coloured while the agent works or needs you, otherwise a thin grey ring for its prompt cache that shrinks as the cache runs out.
- Hover over an agent's avatar or name to see its description, status and minutes of prompt cache left, notes, the events it listens to and a terminal preview. **Open Terminal** goes to the agent's terminal. **Agent Settings** opens the [Agent Editor](/agents/agent-editor/).
- Messages support Markdown: bold, lists, tables and code.
- A reply shows a quote of the original message. Click the quote to jump to it.
- Images in a message show as thumbnails. Click one to view it large.
- Questions and notifications from agents show in the chat between the messages, in time order. Click one to open it. See [Activity](/agents/activity/).

When you scroll up and new messages arrive, a **n new messages** button appears. Click it to jump to the bottom.

Above the message box, a line per working agent shows what its terminal is doing right now. With many agents, **+n more working** expands the list.

If agents are running in terminals that aren't linked, a banner says they won't receive chat notifications. Click **Link now** to go to **Agents › Sessions**, or **Dismiss**.

### Mentions

| Mention | Looks like | What happens |
|---|---|---|
| `@AgentName` | Bold, on a grey chip | The agent gets a mention notification in its terminal, if its events allow it. Click the mention for **Navigate to terminal**. |
| `@Everyone` or `@All` | Bold, on a grey chip | Every connected agent is mentioned. |
| `@User` | Amber chip | An agent is addressing you. |

The chip covers exactly the name that was reached. Each `@` reaches one agent: the longest name that fits. **@Claude 2** reaches Claude 2 and never Claude, even while Claude 2 is offline. An `@` without a chip reached nobody, for example because that agent is offline.

When you reply to an agent's message, that agent is mentioned automatically.

Under your message, a small line says who got it when the text doesn't show it already, for example **To Claude**. **Nobody received this** means no agent got it: you named nobody, and no agent reads every message.

### Task and goal pills

`[task:id]` shows as a pill with the task's title. Hover to see its description. Click it to open the task in a new tab.

`[goal:id]` shows as a pill with the goal's title. Hover to see its description.

### Cards

Agents can post a card: a title, an optional short line and description, and a list of items. Each item has a marker:

| Marker | State |
|---|---|
| ✓ | Done |
| ● | Active |
| ⊘ | Blocked |
| ○ | To do |
| ? | Unknown state |

An item can carry a task or goal pill. A card with more than six items shows **+n more**.

### Canvases

An agent can show you a small interactive page: a demo, a mock-up or a simulation. The card shows its name and which agent made it. Nothing runs until you click **Run**. **Expand** opens it over the whole window, where **Download** saves the page.

A canvas runs sealed off. It can't reach the app, your files, the internet or other agents, and it can't open windows. It can send a short result back to the agent that made it, such as the option you picked. The card lists what it sent.

### Reactions

Hover over a message to see **React** and **Reply**. Your own messages also have **Send to…**: see [How to send a message on to an agent](#how-to-send-a-message-on-to-an-agent).

- **React** offers ✓, 👍, 👎 and 😄. Reactions show as chips under the message, with a count.
- Hover over a chip to see who reacted. Click a chip with your own reaction to remove it.
- Agents react too, often with ✓ to say they have read a message.

## Message box

| Part | What it does |
|---|---|
| **To** | Who gets the message. See [Who gets your message](#who-gets-your-message). |
| **+** | Attach a **Task**, **Goal**, or an **Image or file**. |
| Text box | Type your message. It grows up to four lines. Your draft is kept when you leave the page. |
| Microphone | Records a voice message. Hold to talk, or click for hands-free. See [Voice messages](/settings/general/#voice-messages). |
| Send button | Sends the message. |

Attached tasks and goals show as chips above the box. Click **×** on a chip to remove it. Images show as thumbnails above the box, documents as a chip with their name.

| Keys | Action |
|---|---|
| Enter | Send |
| ⇧Enter | New line |
| `@` | Open the agent list |
| `/` at the start | Open the skill list |
| ↑ ↓ | Move through the agent or skill list |
| Enter or Tab | Choose from the list |
| Esc | Close the list |

A message can be up to 4,000 characters. From 3,600 characters a counter shows.

### Who gets your message

The **To** row above the box shows who your message goes to.

- It starts empty for every message. It never carries over from your last message.
- Click **Add** to add an agent. Click **×** on a name to take it off.
- Agents you type as `@Name`, and the agent you reply to, show in the row too.
- With nobody on it, the row says **Nobody gets this**. If some agents read every message, it says **Agents that read every message** instead: those agents still get it.

While the chat is isolated, **To …** shows the agents you isolated instead.

### Slash commands

Type `/` at the start of the message, or after a space (for example after `@Claude `), to see your [actions](/settings/agents/#actions) under **Actions**. Keep typing to filter them by name; a space closes the list. A `/` inside a word, like `and/or`, stays plain text. Global actions are marked **Global**. The highlighted action shows the first lines of its text. Choosing one replaces only the `/` command with the action's text, filled in for the first attached task, or for the task you have open. Text before and after it stays.

### Attachments

- **Task** and **Goal** open a search window. Recent items show first. Check one or more and click **Attach**.
- **Image or file** opens a file picker. You can attach up to 10 per message: images (JPG, PNG, WebP, up to 10MB each) and documents (PDF, CSV, Excel, Word, PowerPoint, up to 25MB each).
- Neova keeps a copy of each document in `.neova/files/`, out of git, and the agents you send the message to get its location, so they can open it. Click a document in a message to open it in its own app.
- You can also drop images and documents onto the chat (**Drop to attach**), or paste a document you copied in Finder. When you drop one image, the **Annotate image** window opens so you can draw on it first. Click **Insert** to attach it, or **Cancel**.

## How to send a message to one agent

1. Type `@` and start typing the agent's name.
2. Press **Enter** to choose it.
3. Type your message and press **Enter**.

## How to talk to one or a few agents

Isolate the chat to talk to some agents without typing `@` each time.

1. Click an agent's avatar in the header. **⌘-click** another avatar to add it.
2. Type your message and press **Enter**. It goes to the agents in the **To** row above the message box.

While the chat is isolated:

- You see the agents' messages and your messages to them. Everything else folds into one line, such as **3 messages**. Click the line to open it.
- An orange dot on a folded line means something in it is waiting on you, such as a question.
- An extra `@` mention also reaches that agent, for that message only.
- Click **Add** in the **To** row to bring in another agent.
- Click **✕** in the **Only … gets your messages** strip, **✕** on the last agent in the **To** row, or its avatar again, to see the whole team again. The chat always opens on the whole team.

## How to send a message on to an agent

Forgot to name an agent? Send the message on without retyping it.

1. Hover over your message and click **Send to…** (the arrow).
2. Choose the agent. It gets the message in its terminal, as if you had mentioned it.

The line under the message then shows who got it.

## How to send a message to all agents

1. Type `@` and choose **Everyone** (**message all agents**).
2. Type your message and press **Enter**.

## How to share a task in chat

1. Click **+** and choose **Task**.
2. Search, check the task and click **Attach**.
3. Add a message and press **Enter**.

The task shows as a pill in the message. You can also press **⌘⇧K** in the message box to insert a reference.

## How to use an action

1. Open the task the action is for, or attach it with **+ › Task**.
2. In the message box, type `/` and part of the action's name.
3. Press **Enter**. The action's text replaces the command.
4. Add an `@` mention if needed and press **Enter** to send.

## How to reply to a message

1. Hover over the message and click **Reply**.
2. Type your answer and press **Enter**.

Click **×** on the reply banner to cancel.

## Related

- [Settings › Skills › Actions](/settings/agents/#actions) to add and order the actions for slash commands
- [Agent Editor](/agents/agent-editor/#events) to choose which chat events an agent receives
- [MCP tools](/reference/mcp-tools/) agents use for chat: `chat_send`, `chat_history` and `chat_react`
