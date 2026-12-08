# Owaras

[日本語](README.md)

A task manager for people who make games on their own. The name comes from the Japanese word *owarasu*, "to get it finished."
To keep projects from staying half-made forever, it brings three things into one window: **deciding today's next action, timing your work, and seeing how much you worked on each project.** It is free.

- Your tasks and records are saved as markdown files in a folder on your computer, not locked in a private format
- It ships with rules for the file format and instructions for AI tools such as Claude Code, so an AI can read and write the files without breaking them
- Owaras never sends your data anywhere

## Install (Windows 10 / 11)

1. Open the [latest release page](https://github.com/tozicode/owaras-releases/releases/latest) and download `Owaras_x.x.x_x64-setup.exe`
2. Run the downloaded file
3. If a blue screen says "**Windows protected your PC**", click "**More info**", then "**Run anyway**"
   - This appears because Owaras is distributed for free by an individual and has no paid code-signing certificate
4. Follow the installer

## Install (Mac, macOS 11 or later)

The same file runs on both Apple silicon and Intel Macs.

1. Open the [latest release page](https://github.com/tozicode/owaras-releases/releases/latest) and download `Owaras_x.x.x_universal.dmg`
2. Open the downloaded file and drag Owaras into the Applications folder
3. Open Owaras from the Applications folder. The first time, it won't open and you'll see "**“Owaras” Not Opened**" (on macOS 14 and earlier, "cannot be opened because the developer cannot be verified"). Click "**Done**" (or "Cancel") to close it
4. Open **System Settings** › **Privacy & Security**, scroll down to "“Owaras” was blocked to protect your Mac", and click "**Open Anyway**". Enter your password if asked
   - This appears because Owaras is distributed for free by an individual and has no paid Apple developer signature. It opens normally from then on

When a new version is released, a notice appears at the top of the window at startup. Click "Update" to switch to it.

### Nice to have (not required)

| Tool | What it enables |
|---|---|
| [git](https://git-scm.com/) | Keeping a history you can roll back, and syncing with another computer |
| [Claude Code](https://claude.com/claude-code) | The in-app AI chat, automatic file naming, and help with the monthly review. An AI working in your game's repository can log that work to the Vault |
| [Codex](https://developers.openai.com/codex/cli) | The same as Claude Code (you can choose it instead of Claude Code) |
| [Tailscale](https://tailscale.com/) | Viewing and checking off today's list from your phone when you are out |

### Using AI chat

AI chat talks to an AI agent CLI installed on this computer, running in the Vault's folder. Either Claude Code or Codex will do (each requires a paid plan or an API key from its provider).

1. Install it by following the official guide: [Claude Code](https://code.claude.com/docs/en/setup) / [Codex](https://developers.openai.com/codex/cli)
2. Sign in from a terminal: for Claude Code, run `claude` and follow the prompts; for Codex, run `codex login`
3. In Owaras, choose which one to use under "AI chat" in the "AI" tab of Settings (Claude Code by default)

If it isn't installed, the AI chat screen shows these same steps and a "Check again" button. If Owaras can't find it right after you install it, restart Owaras.

### Logging work from your game's repository

After Claude Code or Codex works in your game's repository, ask it to "log what we did" and it records the work in the matching task in your Vault (the log-work skill). The AI writes through the Owaras CLI, so the files keep their shape.

1. In Owaras, under "Logging work" in the "AI" tab of Settings, check "Install log-work as a Claude Code and Codex global skill"
2. It then works from a session in any repository

So that any repository can call it, the skill goes in your home folder (`~/.claude/skills/log-work/` and `~/.agents/skills/log-work/`), not in the Vault. Unchecking removes it.

## Getting started

On first launch, Owaras asks where to keep your data (a folder called the **Vault**).

- **Create a new Vault**: pick an empty folder and Owaras creates the folders and files it needs. Keep "Add samples" checked to get one sample project, task and habit so you can see the shape
- **Open an existing Vault**: open a Vault from another computer or one you made before

To begin, this order works well:

1. Create a **project** for each game you are making or activity you keep up
2. For each project, decide one **goal for this month**
3. Turn "the next thing you can start right now" toward that goal into a **task**

## A day with Owaras

| When | What you do | Screen |
|---|---|---|
| Morning | Confirm yesterday's results, choose what to do today, and decide when to do each task | Morning review |
| When something comes to mind | Type it in the box at the bottom and press Ctrl+Enter (⌘+Enter on Mac). Sort it later | Any screen |
| When you start working | Press ▶ on a row in today's list to time it | Today |
| When you finish | Change the row's marker (done, in progress, waiting) | Today |
| When things pile up | Sort what you captured: make it a task, keep it for someday, or delete it | Inbox |

In the morning review, Owaras suggests tasks for today and says why. Besides tasks that are due soon, it **always includes one task from the project you have gone longest without touching.** You choose, and you may leave it out.

## Screens

- **Today**: today's list. Start and stop timers, change markers. The time bar above the list shows your schedule (plan) and tracked time (actual) side by side
- **Inbox**: sort what you captured
- **Tasks**: each project's goal for the month, its tasks, and days since you last worked on it. "All" lists every project's tasks by creation date
- **Habits**: a record of things you want to keep doing daily or every other day (drawing practice, exercise)
- **Time**: how you spent the day and the breakdown by project. Estimates against actuals
- **Morning review**: clear up yesterday, settle today's list, and plan the schedule (timeboxes)
- **AI chat**: ask for advice grounded in your Vault (requires Claude Code or Codex)
- **Settings**: Vault location, sync, language, phone access and more

## How Owaras thinks

Owaras is based on GTD (Getting Things Done), adapted for solo game development.

- **Projects never finish.** A project is a game title or an activity. An outcome that does finish (releasing a demo) is a "milestone"
- **Reviews are every morning and at the start of each month.** There is no weekly review
- **It does not scold you for gaps.** Owaras only shows days elapsed and where your time went. What you make of it is up to you
- **The workflow is fixed.** Not everything is configurable. It is meant for people this flow suits

The full explanation is in `GUIDE.md`, created inside your Vault. When you ask an AI how to use Owaras, it answers along those lines.

## Where your data lives

- **Tasks and records**: the Vault folder you chose. They are markdown, so other editors can read them
- **Settings and the like**: on this computer (`%APPDATA%\app.owaras` and `%LOCALAPPDATA%\app.owaras` on Windows, `~/Library/Application Support/app.owaras` on Mac)
- **Deleted files**: files you delete in the inbox, and tasks an AI deletes through the CLI (`owaras task delete`), are kept in `.owaras/trash` inside the Vault for 30 days before being removed
- **The work-logging skill**: only if you turn it on in Settings, it is placed in your home folder at `~/.claude/skills/log-work/` and `~/.agents/skills/log-work/`. When it is placed for Codex on Windows, Owaras grants "Users" read and execute permission on its install folder (`%LOCALAPPDATA%\Owaras`) so that Codex can run the CLI

Owaras does not send your data anywhere and collects no usage statistics. Data leaves your computer only when you use one of these features:

| Feature | Where it goes |
|---|---|
| Sync with git | The remote you configured (such as GitHub) |
| AI chat and file naming | Anthropic, through your own Claude Code (both go to OpenAI, through your own Codex, if you choose Codex for AI chat) |
| Use from a phone | Phones inside your own Tailscale network (if you use AI chat from the phone, what you type goes to the same place as the AI chat) |
| Update check | Only asks GitHub whether a new version exists (can be turned off in Settings) |

The "activity log", which records the frontmost window, does nothing unless you turn it on in Settings. On a Mac, recording window titles needs the "Accessibility" permission (you can grant it from the prompt in Settings; without it, only app names are recorded).

## If something goes wrong

- **You found a bug**: write it up in this repository's [Issues](https://github.com/tozicode/owaras-releases/issues). Attaching the file shown by "Show the error log" in the "About" tab of Settings (`owaras.log`) makes the cause easier to find. It may contain file paths, so look inside before sending
- **An update fails**: antivirus software sometimes blocks the installer. Download the latest version and install it over the current one. Your Vault and settings are kept
- **Uninstalling**: on Windows, remove it from "Apps". On a Mac, move Owaras from the Applications folder to the Trash. The Vault folder is not deleted, so your files stay
