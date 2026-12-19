<div align="center">

# 🔗 AutoPostEmbed

### A Discord bot that fixes Twitter/X and Instagram embeds, written in Python

*Post a link and the bot swaps it for one that embeds properly, so the video or picture shows up right in the chat.*

![Python](https://img.shields.io/badge/Python-3.8%2B-3670A0?logo=python&logoColor=ffdd54)
![discord.py](https://img.shields.io/badge/discord.py-2.x-5865F2?logo=discord&logoColor=white)
![dotenv](https://img.shields.io/badge/python--dotenv-.env-ECD53F?logo=dotenv&logoColor=black)
![Platform](https://img.shields.io/badge/runs%20on-Windows%20%7C%20Linux-lightgrey)
![Status](https://img.shields.io/badge/status-personal%20project-success)

[Features](#-features) · [How it works](#-how-it-works) · [Quick start](#-quick-start) · [Run it 24/7](#-keep-it-running-247) · [Troubleshooting](#-troubleshooting)

</div>

---

## 📖 Table of contents

1. [About the project](#-about-the-project)
2. [Features](#-features)
3. [How it works](#-how-it-works)
4. [Tech stack](#-tech-stack)
5. [Quick start](#-quick-start)
6. [Using the bot](#-using-the-bot)
7. [Keep it running 24/7](#-keep-it-running-247)
8. [What's in the project](#-whats-in-the-project)
9. [Security notes](#-security-notes)
10. [What I learned](#-what-i-learned)
11. [Known limits and next steps](#-known-limits-and-next-steps)
12. [Troubleshooting](#-troubleshooting)
13. [Credits](#-credits)

---

## 🎯 About the project

Twitter/X and Instagram links often embed badly in Discord. Videos tend not to play, and anyone without an account usually can't see the post at all.

Sites like **vxtwitter.com** and **kkinstagram.com** fix this. Change the domain in the link and Discord shows a proper preview with the video or image. **AutoPostEmbed** makes that change for you. It watches the chat and replaces the original message with the fixed link, credited to whoever sent it.

| You post | The bot posts |
|---|---|
| `https://twitter.com/user/status/123` | `https://vxtwitter.com/user/status/123` |
| `https://x.com/user/status/123` | `https://vxtwitter.com/user/status/123` |
| `https://www.instagram.com/p/abc123` | `https://kkinstagram.com/p/abc123` |

---

## ✨ Features

| | |
|---|---|
| 🔁 **Automatic link swap** | Links from Twitter/X and Instagram are converted as soon as they're posted |
| 🎯 **Removes the right message** | The bot deletes the exact message that had the link, even when several people post at once |
| 🏷️ **Credits the sender** | Every repost starts with *"Sent by username"* |
| 🛡️ **Safe usernames** | Discord formatting characters in names (such as `*` or `_`) are escaped so a username can't break the message |
| 🔒 **Private mode** | Start a message with `?` and the fixed link goes to your DMs instead of the channel |
| 🧯 **Doesn't crash on errors** | Problems with deleting or sending are caught and printed in the terminal, and the bot keeps running |
| 🙈 **Ignores itself** | The bot never reacts to its own messages, so it can't get stuck in a loop |
| 🔑 **Token kept out of the code** | The bot token is read from a `.env` file instead of being written in the script |

---

## ⚙️ How it works

```mermaid
flowchart LR
    A[💬 Someone posts a message] --> B{Sent by the bot?}
    B -->|yes| X[Ignore]
    B -->|no| C{Twitter/X or Instagram link?}
    C -->|no| X
    C -->|yes| D[🧹 Delete that exact message]
    D --> E[🔁 Swap the domain]
    E --> F{Starts with ?}
    F -->|no| G[📢 Post in the channel with 'Sent by']
    F -->|yes| H[📩 Send to the sender's DMs]
```

The code is split into two files.

| File | Its job |
|---|---|
| `main.py` | Connects to Discord and listens for new messages. When one has a link, it deletes the original and posts the fixed version |
| `responses.py` | One function, `get_response()`, that takes the message text and returns it with the domain swapped |

Keeping the link rules in their own file means a new site can be added without touching the Discord code.

### How deleting works

Each new message reaches the bot as its own `message` object through the `on_message` event. The bot calls `await message.delete()` on that object, so it always removes the message that actually had the link.

The delete sits in its own `try` block and catches three errors separately. Each one prints a clear note in the terminal:

| Error | What it means |
|---|---|
| `discord.Forbidden` | The bot doesn't have **Manage Messages** in that channel |
| `discord.NotFound` | The message was already gone, usually because the sender deleted it first |
| `discord.HTTPException` | Discord couldn't complete the request, often a short outage or a rate limit |

The part that builds and sends the fixed link has its own `try` block too. A failed delete or a failed send is printed and skipped, and the bot carries on with the next message.

---

## 🧱 Tech stack

| Part | Technology |
|---|---|
| Language | **Python 3.8+** |
| Discord connection | **discord.py 2.x** (the `Client` class and the `on_message` event) |
| Secrets | **python-dotenv** (loads `DISCORD_TOKEN` from `.env`) |
| Embed fixers | [vxtwitter.com](https://vxtwitter.com) and kkinstagram.com (third-party services) |
| Hosting | Any computer with Python. Planned: my Ubuntu home server, running as a systemd service |

No database or web server is needed.

---

## 🚀 Quick start

You need **Python 3.8 or newer** and a Discord account that can add bots to your server.

1. **Make the bot in Discord.**
   * Go to the [Discord Developer Portal](https://discord.com/developers/applications) and click **New Application**.
   * Open **Bot** and click **Reset Token**. Copy the token and keep it secret.
   * On the same page, turn on **Message Content Intent**. Without it the bot can't read links.

2. **Invite the bot to your server.**
   * Open **OAuth2 → URL Generator** and tick **bot**.
   * Under permissions, tick these:
     * **View Channels**
     * **Send Messages**
     * **Manage Messages**
   * Open the generated link and pick your server.

3. **Get the code.**
   ```bash
   git clone https://github.com/Kugaluga04/AutoPostEmbed.git
   cd AutoPostEmbed
   ```

4. **Install the libraries** in a virtual environment so they stay separate from the rest of your computer.
   ```bash
   python -m venv .venv
   .venv\Scripts\activate        # Windows
   source .venv/bin/activate     # Linux and macOS
   pip install discord.py python-dotenv
   ```

5. **Add your token.** Make a file called **`.env`** in the project folder with one line:
   ```
   DISCORD_TOKEN=paste-your-token-here
   ```
   > `.env` holds your token. Add it to `.gitignore` so Git never uploads it.

6. **Start the bot.**
   ```bash
   python main.py
   ```
   When the terminal prints **`WE RISE`**, the bot is online. Post a Twitter link in your server to test it.

---

## 🧭 Using the bot

| You want to... | Do this |
|---|---|
| Share a post with the channel | Paste the Twitter/X or Instagram link as normal |
| Get the fixed link for yourself only | Start the message with `?`, for example `?https://x.com/user/status/123` |
| Stop the bot | Press **Ctrl + C** in the terminal, or stop the service on a server |

Any text around the link is kept. The bot reposts the whole message with only the domain changed.

---

## 🖥️ Keep it running 24/7

The bot only works while `main.py` is running, so closing the terminal stops it.

The plan is to run it on my **Ubuntu home server** as a **systemd service**. That way the server starts the bot when it boots and restarts it if it ever crashes. It also runs in the background, which leaves the command line free for other work.

Useful commands once it's set up as a service:

| To... | Run |
|---|---|
| See if it's running | `systemctl status autopostembed` |
| Watch its output live | `journalctl -u autopostembed -f` |
| Restart after changing the code | `sudo systemctl restart autopostembed` |

The error messages from the delete and send blocks show up in `journalctl`, so that's the first place to look if something seems off.

---

## 📁 What's in the project

```text
AutoPostEmbed/
├── main.py          The bot itself: listens for links, then deletes and reposts them
├── responses.py     get_response(): swaps Twitter/X and Instagram domains for the embed-fixing sites
├── README.md        This file
└── .env             Your bot token (you make this, and it never goes on GitHub)
```

---

## 🔒 Security notes

* The bot token lives in `.env` and **never** in the code. Anyone with the token can control the bot.
* If a token is ever pushed to GitHub by mistake, reset it straight away in the Developer Portal. Deleting the commit isn't enough.
* **Manage Messages** lets the bot delete other people's messages. Only add it to servers where everyone expects that.
* The bot doesn't save or log message content. It only reads a message long enough to act on it.
* Previews are built by **vxtwitter.com** and **kkinstagram.com** when Discord fetches the link. These are third-party sites and not part of this project.

---

## 📚 What I learned

1. **Event-driven code.** A bot doesn't run top to bottom. It waits, and Discord calls `on_message` every time something happens.
2. **async and await.** Discord actions like sending and deleting have to be awaited.
3. **Discord's API.** How bot accounts and tokens work, and how intents and permissions control what a bot is allowed to do.
4. **String handling.** Finding links inside message text and swapping their domains. Escaping Markdown characters so usernames display properly.
5. **Keeping secrets safe.** Using a `.env` file instead of a hard-coded token.
6. **Fixing a timing bug.** The first version deleted the newest message in the channel with `purge(limit=1)`. When two people posted at almost the same moment, it could delete the wrong one. Switching to `message.delete()` on the message from the event fixed it, because the bot now acts on the exact message it checked.
7. **Handling errors on purpose.** Catching each of the three delete errors on its own makes it obvious from the terminal what went wrong, instead of one vague error.

---

## 🧭 Known limits and next steps

* **No `requirements.txt` yet.** The libraries have to be installed by name (see [Quick start](#-quick-start)).
* **Private mode still removes the channel message.** With `?`, the original disappears from the channel and the fixed link only goes to your DMs.
* **Attachments and replies are lost.** The bot reposts the text only, so images attached to the same message don't carry over, and neither does the reply link.
* **Exact link formats only.** Links like `mobile.twitter.com` or `fxtwitter.com` aren't recognised yet.
* **Depends on outside sites.** If vxtwitter.com or kkinstagram.com go down, the previews stop working too.

### Ideas
- [x] Delete the exact message that triggered the bot
- [x] Catch delete errors separately so the bot never crashes on them
- [ ] Add a `requirements.txt` and a `.env.example`
- [ ] Use Discord's reply feature so the repost links back to the conversation
- [ ] Recognise more link formats (mobile links, TikTok, Reddit)
- [ ] A `!fix off` command so people can opt out
- [ ] Log errors to a file as well as printing them

---

## 🩺 Troubleshooting

| Problem | Fix |
|---|---|
| `ModuleNotFoundError: No module named 'discord'` | The libraries aren't installed, or the virtual environment isn't active. Activate it and run the `pip install` line again |
| `Improper token has been passed` | The token in `.env` is wrong or was reset. Copy a fresh one from the Developer Portal |
| The bot won't log in and `TOKEN` is `None` | `.env` is missing or misnamed (for example `.env.txt` on Windows). It also has to sit in the folder you run `main.py` from |
| `PrivilegedIntentsRequired` | Turn on **Message Content Intent** on the Bot page in the Developer Portal |
| Bot is online but ignores links | Message Content Intent is off, or the bot can't see that channel. Check its role and channel permissions |
| Terminal prints a **Forbidden** error when deleting | Give the bot **Manage Messages** in that channel or server |
| Terminal prints a **NotFound** error when deleting | Nothing to fix. The sender removed their message before the bot could |
| Terminal prints an **HTTPException** when deleting | Usually a short Discord problem or a rate limit. If it keeps happening, check Discord's status page |
| Private mode (`?`) sends nothing | The user has DMs from server members turned off. They need to allow them in **Privacy Settings** |
| The fixed link posts but no preview appears | The embed site is down or slow. Try again later, or open the link in a browser to check |

---

## 👤 Credits

Built by **Romaine Etienne** ([@Kugaluga04](https://github.com/Kugaluga04)) as a personal project.

* Built with [discord.py](https://github.com/Rapptz/discord.py) and [python-dotenv](https://github.com/theskumar/python-dotenv).
* Embed fixing by [vxtwitter](https://github.com/dylanpdx/BetterTwitFix) and kkinstagram.

**Suggestions?** Feel free to open an issue or get in touch.

> 📌 This is an independent project with no link to Discord or to any of the sites it works with.

<div align="center">

⭐ If this bot fixed your embeds, consider giving the repo a star.

</div>