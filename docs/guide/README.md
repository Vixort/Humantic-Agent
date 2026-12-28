# Humantic user guide

**English** · [ภาษาไทย](README.th.md)

This guide shows how to use every part of Humantic, step by step. Each section starts with the short version; read on only if you need the details.

- [1. Get started in five minutes](#1-get-started-in-five-minutes)
- [2. The screen](#2-the-screen)
- [3. Three kinds of chat](#3-three-kinds-of-chat)
- [4. Commands](#4-commands)
- [5. Talk instead of typing](#5-talk-instead-of-typing)
- [6. Let the AI set things up](#6-let-the-ai-set-things-up)
- [7. Pictures, videos and files in the chat](#7-pictures-videos-and-files-in-the-chat)
- [8. Keep the context small: /clear](#8-keep-the-context-small-clear)
- [9. Teach a chat an existing project: /setup-project](#9-teach-a-chat-an-existing-project-setup-project)
- [10. A project's tabs](#10-a-projects-tabs)
- [11. Master](#11-master)
- [12. Characters](#12-characters)
- [13. Tools the AI can use](#13-tools-the-ai-can-use)
- [14. Models and providers](#14-models-and-providers)
- [15. Your data, updates and safety](#15-your-data-updates-and-safety)
- [16. When something goes wrong](#16-when-something-goes-wrong)

---

## 1. Get started in five minutes

1. **Install.** Download the installer from [Releases](https://github.com/Vixort/Humantic-Agent/releases/latest) and run it (Windows 10/11). If SmartScreen warns, choose *More info → Run anyway*.
2. **Connect a model.** Open **Settings → Models**. Either paste an API key (DeepSeek, OpenAI, Gemini, OpenRouter and many more), sign in with your **ChatGPT plan**, or use **your own Claude Code** install. Keys are stored encrypted on your computer.
3. **Start a chat.** Press **New chat** for a quick question, or **Open a project** to pick a folder the AI can work in.
4. **Say what you want.** Type (or press the 🎤 mic and speak), then press Enter. Shift+Enter makes a new line.
5. **Check the work.** In a project, file changes appear in the **Review** tab as diffs (unless you chose *Auto-accept*).

> Tip: type `/` in any message box to see every command.

## 2. The screen

![The main window with a project chat, the sidebar and Master](images/setup-share.png)

| Area | What it is |
| --- | --- |
| **Left sidebar** | New chat, Open a project, search, your chats, and links to **MCP**, **Skills**, **Characters** and **Settings**. The top-hat stickman is the app's mark. |
| **Center** | The open chat. A project chat has tabs on top (Home, Chat, Review, Backlog, Work, Files, Assets, and Versions when the folder uses Git). |
| **Right panel** | **Master**, the assistant that stays with you across every chat. Collapse it to a rail with the arrow at its top. |
| **Message box** | `+` adds pictures, documents or a link · **Plan** (Off, Auto or Always) · 🎤 voice typing · the model picker · Send. |

Everything moves softly (messages rise in, menus open from where you click). If you prefer no motion, turn on *reduce motion* in your system settings: the app follows it.

## 3. Three kinds of chat

| Chat | Use it for | Brain |
| --- | --- | --- |
| **Normal chat** | Questions, writing, research. No project folder. | Semi-brain |
| **Project chat** | Work on a folder: read and change files, run commands, test. | Semi-brain |
| **Master** | Your continuous assistant: remembers you, hands work to project chats, checks it, runs schedules. | Brain |

**Plan mode.** Set **Plan** to *Always*, or to *Auto* so the AI plans large or risky work by itself; the chat remembers it. Or type `/plan …`. Then the AI writes an HTML plan you can read, comment on step by step and confirm before anything is done.

**Who reviews changes** (Chat settings, the sliders icon at the top of a chat): *You review* (every change waits in Review), *Master reviews*, or *Auto-accept*.

**Permissions** (Chat settings → Permissions): what a project chat may do — read files, propose changes, run commands, use the web, remember. The chat asks the first time it needs something.

## 4. Commands

Type `/` and pick with ↑↓, Enter or Tab. Commands marked *app* happen in the app and are not sent to the AI.

| Command | Where | What it does |
| --- | --- | --- |
| `/plan <what>` | all | Ask for a plan to review before anything is done |
| `/grill <plan or idea>` | all | The AI interviews you about a plan, one question at a time |
| `/setup-project [focus]` | project | Read the whole project and write its structure into the project memory ([section 9](#9-teach-a-chat-an-existing-project-setup-project)) |
| `/continue` | all | Carry on with the unfinished task |
| `/remember <topic> = <value>` | Master | Save a memory for Master |
| `/clear` | all | Project/Normal: start the AI's context fresh. Master: clear the window only ([section 8](#8-keep-the-context-small-clear)) |
| `/new` | all | A new conversation (in Master: a new topic) |
| `/group <name>` | Master | Start a work group for a large job |
| `/team <what>` | project | Send your message with the team's status and messages (Versions → working together) |
| `/stop` | all | Stop the current answer |
| `/image`, `/link` | all | Attach pictures or a link |
| `/plans`, `/work`, `/review`, `/files` | — | Open that tab |
| `/permissions`, `/model`, `/settings` | — | Open those settings |
| `/memory`, `/browser`, `/task`, `/inbox` | Master | Open Master's memory, browser, a dated task, the inbox |
| `/help` | all | Show all commands |

![The command menu](images/commands.png)

## 5. Talk instead of typing

![Voice typing in Master's message box](images/voice-typing.gif)

Every message box (Master, Normal and Project chats) has a 🎤 **Speak to type** button.

1. Press 🎤. It glows while it listens.
2. Speak one sentence (Thai or English). Stop talking and it stops by itself.
3. The words appear in the message box, after anything you already typed. **Nothing is sent by itself** — check it, fix it, then press Send.

The words are heard by the **hearing model** you chose in **Voice models** (open the arrow beside *Voice* in Master's message box, or Settings → Master). It can run on your own computer (free, private; download it once) or through a provider key (OpenAI, Gemini and others). If no model is ready, the app says which one to download and opens Voice models for you.

> Voice typing is separate from **Call** mode: in Call mode Master listens for its name and talks back. See [Master → Voice](#voice-calls).

## 6. Let the AI set things up

Ask in plain words — "connect GitHub", "can you read my Notion?", "what are you missing to do this?" — in Master or a project chat.

![The AI checks what it lacks, proposes the GitHub MCP server and shows files](images/setup-share.gif)

What the AI can do:

- **Check what it has and lacks**: MCP servers and their tools, skills, permissions, web search, voice typing, providers — and a list of what is missing.
- **Find** a ready-made MCP server or a skill in the library that fits.
- **Propose** an MCP server or a new skill. A proposal appears as a card under the answer.

What only you do:

1. Press **Review and add** on the card. The MCP page's own form opens, filled in.
2. Type any token or password **yourself** (the AI never sees secrets; it only names the field), read the details, and press **Add server**.
3. Or press **Dismiss**.

![Review and add opens the normal MCP form](images/setup-form.png)

The AI cannot add anything without you, and cannot propose in Plan mode.

## 7. Pictures, videos and files in the chat

The AI can show you files: pictures and GIFs appear inline (click to view large), videos and audio play in the chat, other files get a card.

![A picture in full view](images/shared-lightbox.png)

- Each file has **Open**, **Show in folder** and **Save as…**.
- Files are copied into the app when they are shown, so the picture stays even if the original changes.
- The AI may share files from the project, Master's files, the app's own outputs (documents it wrote, drawings) and your Desktop, Documents, Downloads, Pictures, Videos and Music folders. It is refused hidden or private files such as `.env`, keys and databases.

## 8. Keep the context small: /clear

Every message sends the earlier conversation to the model again. Long chats cost more and can confuse the AI.

![A notice suggests clearing; after /clear a divider marks where the fresh context starts](images/clear.gif)

**In a Project or Normal chat**

- Type `/clear` (or press **Clear context** on the notice). The AI starts fresh from here; your earlier messages stay on screen above a divider.
- The project's memory (`.humantic/`), backlog and files are kept, so the AI still knows the project.
- Changed your mind? Press **Undo** on the divider.
- When a chat carries a lot (about 40k tokens of earlier conversation), a notice suggests `/clear`. Dismiss it if you still need the history.

![The context notice](images/context-notice.png)

**In Master**

- `/clear` only clears the **window**. Master remembers everything — its memory and the conversation are untouched.
- Press **Show earlier messages** to bring them back.

## 9. Teach a chat an existing project: /setup-project

Opened a project that already has code? Type `/setup-project` (optionally with a focus: `/setup-project the checkout flow`).

![After /setup-project](images/setup-project.png)

The chat will:

1. Look through the folder: structure, entry points, configuration, the main modules, tests and scripts.
2. Read the important files (the ones you named first).
3. Write what it learned into the project memory: `.humantic/PROJECT.md` (what it is, how it is built, how to run and test it), `.humantic/memory/conventions.md` (the code's rules) and an index.
4. Answer with a short summary and the open questions.

It changes no project files. Every new chat in this project starts already knowing it. Read or edit the notes in the **Files** tab.

## 10. A project's tabs

![The tabs of a project](../../assets/gifs/tour.gif)

| Tab | What you do there |
| --- | --- |
| **Home** | See what the project is, what is open, and its token cost and cache rate. |
| **Chat** | Talk to the project chat. |
| **Review** | Read each change as a diff with a short note (what, why, how to check). Apply or reject. |
| **Backlog** | Open work and known bugs that last between chats. Ask the AI to fix one. Deleting needs a reason. |
| **Work** | A live timeline of every step and its tokens. |
| **Files** | The project notes in `.humantic/` (written by `/setup-project` and during work). |
| **Assets** | A library of pictures and documents with folders and tags; highlight and annotate PDFs. |
| **Versions** | Git history: who changed what (you, a friend, an AI). Turn on working together to share notes and messages with friends. |

## 11. Master

![Master hands work to a project chat and checks it](../../assets/gifs/master.gif)

- **Hands out work.** Ask Master for something in a project; it gives the job to that project chat, follows it, checks the result and reports.
- **Topics and work groups.** Master keeps one topic at a time. `/new` starts a topic; `/group <name>` starts a group for a big job. See them in the **Work groups** tab.
- **Memory.** Master remembers what matters and lets you read, search, correct, pin or retire memories (`/memory`). It never resets itself.

  ![Master's memory graph](../../assets/gifs/memory.gif)
- **Feelings.** Master weighs how well it understood you and how sure it is; when unsure it asks.
- **Browser.** Master can search and read the web in its own browser (`/browser`); you can watch or take over.
- **Schedules and inbox.** Master can propose jobs at set times (`/task`) and keeps an inbox of what happened (`/inbox`).

- **On your screen.** Turn on **Settings → On screen** and Master floats over your programs. `Ctrl+Alt+Space` to ask, `Ctrl+Alt+H` to hide, `Ctrl+Alt+A` to drag a box around something and ask about it. Buttons on the screen show their key (`Ctrl+Alt+1` to `9`).
- **Using your programs.** Two more switches there let Master see your programs and work in them. You allow each program; it asks before it sends, buys or deletes, and stops when you move the mouse or type. It can also keep a job to repeat, watch a window, and tidy a folder with undo.
- **Talk while it works.** Ask how it is going, correct it, pause it, or queue the next job.

  ![Master on the screen](../../assets/gifs/overlay.gif)

  Tested on Linux (Hyprland only); new on Windows. Games need borderless mode, and sending input into a game may break its rules.

<a id="voice-calls"></a>**Voice.** Press **Voice** in Master's message box. In *Call only* mode Master waits for its name, listens to your request, repeats it, and on "yes" does it and reads the answer aloud. Choose the hearing and speaking models in **Voice models**.

## 12. Characters

Give Master a personality: a name, a way of speaking, likes and values, a picture, a banner and stickers.

![The character library, Jarvis first](images/characters.png)

1. Open **Characters** in the sidebar.
2. Open a character to read it in full — for example **Jarvis**, a calm British butler AI with dry wit, status reports, and a polite warning before anything goes wrong.
3. Press **Create my Master as Jarvis…** (or **Use Jarvis for my Master…** if Master already has a character). The character creator opens filled in, so you can change anything before you save. You can also create your own, export it as one file, or import one from a friend.

![Jarvis in full](images/jarvis.png)

Changing or deleting Master's character only happens when you confirm it, and can be restored for 7 days. Master's memory is never touched.

## 13. Tools the AI can use

| Tool | In short |
| --- | --- |
| **Files and terminal** | Project chats read and change files and run commands (per your permissions). |
| **Web search** | Search and read pages (Settings → Web search). |
| **MCP** | Connect outside tools (GitHub, Notion, databases…). Add them on the **MCP** page or let the AI propose them ([section 6](#6-let-the-ai-set-things-up)). |
| **Skills** | Reusable instructions the AI follows. Browse the library on the **Skills** page; the AI can draft new ones for you to approve. A `humantic.md` in your project gives standing rules. |
| **Documents** | Read PDF, Word, Excel and PowerPoint (with Thai/English OCR); write PDF and Word with Thai fonts; edit an existing PDF and keep its look. |
| **Hand Draw** | The AI draws in layers, looks at its own work, and can trace a picture you attach. |
| **Media** | Video details and downloads, posts and comments, subtitles and speech-to-text, still frames. |
| **Share files** | Show pictures, videos and files in the chat ([section 7](#7-pictures-videos-and-files-in-the-chat)). |
| **Setup** | Check what is missing and propose MCP servers and skills ([section 6](#6-let-the-ai-set-things-up)). |

![Hand Draw](../../assets/gifs/draw.gif)

**VFX textures.** In a Project chat, ask for the effect, its size and where to save it, for example: `Make a 16-frame blue lightning flipbook with Hand Draw, transparent, 4×4 sheet, 1024×1024, and save it to art/Lightning.png`.

- **Flipbooks:** a page with frames has a timeline. Press Play, change keyframes, and export a sprite sheet or GIF.
- **As in a game** (the controller button under the drawing): see added light over black, grey and white, or move a lamp over a material.
- **Repeat 3 × 3** (the grid button): check a seamless texture for seams.
- **Materials:** ask for normal, roughness and metalness maps, or press **Save the maps**.
- **Templates:** change the colour, seed or size of one page in its panel, and the page is made again.
- **Speed:** smoke and glow use the graphics card. Change it in Settings → Chats → Hand Draw pixels.

## 14. Models and providers

- **Settings → Models**: add API keys, sign in with ChatGPT, or use Claude Code. Save several provider profiles and export/import them.
- Choose a model per chat from the picker in the message box.
- **Thinking**: raise or lower how much the AI thinks before answering, per chat.
- **Usage** (Settings → Usage): tokens and cache per run.

## 15. Your data, updates and safety

- Chats, memory, files and keys stay on your computer. Requests go straight to the provider you chose. There is no Humantic server.
- Master's memory lives in its own database and is never cleared by the app.
- The app checks for updates itself and backs up your data before installing one.
- The AI asks before risky things, follows each chat's permissions, never sees the secrets you type into MCP forms, and keeps a before/after snapshot of every file it writes.

## 16. When something goes wrong

| Problem | Try |
| --- | --- |
| "API key rejected" | Check the key in Settings → Models, or pick another model. |
| Answers get slow, confused or expensive in a long chat | `/clear` (Project/Normal), or start `/new`. |
| Voice typing says "Download … first" | Open Voice models and download the hearing model, or add a voice key. |
| Voice typing hears nothing | Speak closer to the microphone; check the system's input device. |
| The AI cannot use a service | Ask it "what are you missing?" — it will propose what to add. |
| A file will not show | Hidden/private files (`.env`, keys, databases) are refused on purpose. |

<sub>The pictures were taken from the real app with a demo project and a scripted local model.</sub>
