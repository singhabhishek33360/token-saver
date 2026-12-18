# Token Saver

Copy-paste instructions that make **Claude, ChatGPT and Gemini** give shorter, more focused answers, so each reply uses fewer tokens and less of your usage limits or API spend.

## Read this first (honest scope)

This repo is a set of **instructions you paste into your AI tool**. It does **not** connect to any AI company's billing, does **not** track or "auto-save" tokens, and cannot change prices. No GitHub repo can do that.

What it does: once imported, the AI follows these rules in every chat, which means shorter replies, fewer unrequested images or tables, fewer web searches, and less repetition. Fewer output tokens per answer is a real saving, especially on paid API usage and on plans with message limits. How much you save depends on how you use the AI.

## Quick start

Open [`instructions/token-saver.md`](instructions/token-saver.md), copy the **Medium** level, and paste it into your AI's custom instructions using the steps below.

## The saving dial: pick a level

| Level | Saves | Feels like |
|---|---|---|
| **Max** | The most | Very short, bullet-style answers |
| **Medium** (recommended) | A lot | Concise, still friendly |
| **Light** | Some | Normal answers with the waste trimmed |

### How to pick

Think about how much usage you have and how long it has to last:

- **Lots of work in a short time, or almost out of usage** (say, one intense hour): pick **Max**. It squeezes every reply.
- **A normal working day:** pick **Medium**.
- **Usage spread over a long day** (say, 10 hours of light use) **or you just want less fluff:** pick **Light**.

You can switch any time by replacing the pasted block with another level.

**Note:** the dial is a level you choose, not a timer. Imported instructions are plain text, so they can't count hours or change level by themselves. Set the level that fits your session, and change it when your situation changes.

There is also a one-line quick version (Medium) for small instruction boxes.

## How to import

### ChatGPT
1. Open **Settings > Personalization > Custom Instructions** (called "Customize ChatGPT" in some versions).
2. Paste the level into the box that asks how ChatGPT should respond.
3. Save. It applies to new chats.

### Claude
Choose one:
- **Project:** create or open a Project, open its **instructions** (custom instructions), paste the level, save. Applies to every chat in that Project.
- **Style:** in a chat, open the style menu, choose **Create & edit styles**, then create a custom style and paste the level as its description. Pick that style whenever you want short answers.
- **Profile preferences:** **Settings > Profile**, paste into the personal preferences box to apply it everywhere.

### Gemini
Choose one:
- **Gem:** go to **Gems > New Gem**, paste the level into the **Instructions** field, save, and chat with that Gem.
- **Saved info:** **Settings > Saved info**, add the level as a new entry so Gemini applies it across chats.

Menu names change over time. If a menu has moved, look for "custom instructions", "personalization", "preferences" or "instructions" in the app's settings.

## Extra habits that save tokens

- Ask one specific question at a time.
- Start a **new chat** for a new topic. Long chats make the AI re-read everything each turn.
- Say what format you want: "one line", "3 bullets", "just the code".
- Ask for edits as changes only, not the full rewrite.

## License

MIT. Use, copy and share freely.
