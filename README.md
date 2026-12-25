# Focus Desk for Windows

> A calm, native Windows workspace for focus, planning, and tasks. 100% local-first: no account required, and everything stays on your PC.

Focus Desk puts a focus timer, a weekly plan, a task board, reflections, and quick notes in one window. There is no sign-up, no subscription, and no server.

**Latest release:** v1.0.0 &nbsp;·&nbsp; Windows 11 (24H2 or later) &nbsp;·&nbsp; Intel, AMD, and ARM &nbsp;→&nbsp; [Get it from the Microsoft Store](https://apps.microsoft.com/detail/9MT2W4LN4SBH)

**Coming soon:** version 1.0.0 is not in the Microsoft Store yet. The Store links on this page will work once Microsoft has approved it.

**On a Mac?** Get [Focus Desk Swift for macOS](https://github.com/LujiaChen/Focus-Desk-Releases). The two apps have their own version numbers.

This repository holds the release notes and the place to report problems. Focus Desk is not open source.

---

## 📦 Install and update

**Requirements**

- Windows 11, version 24H2 (build 26100) or later. To check, press `Win+R`, type `winver`, and press Enter.
- An Intel, AMD, or ARM processor (64-bit).

**Install:** open the [Microsoft Store page](https://apps.microsoft.com/detail/9MT2W4LN4SBH) and choose **Get**. In the Store it is called **Focus Desk: Timer & Tasks**. A short Welcome Tour starts the first time you open the app.

**Update:** the Microsoft Store updates Focus Desk for you. To check yourself, open the Store and look for updates in your library.

**Uninstall:** right-click Focus Desk: Timer & Tasks in the Start menu and choose **Uninstall**. Your desk stays in the `FocusDesk` folder in your user folder (`%USERPROFILE%\FocusDesk`), so it is still there if you install the app again. Delete that folder to remove everything.

---

## ✨ Features

### Focus timer

- **Focus, short break, and long break.** 25 / 5 / 15 minutes to begin with; change each length in Preferences. Breaks start on their own, and you can have a long break after every 2 to 12 focus rounds.
- **Room to adapt.** Pause and continue, add 5 minutes, skip a break, or end the round. Link a round to a task and add a note.
- **Gentle cues.** A soft bell, an optional cue one minute before the end, and an optional quiet notification.
- **Four ambient sounds.** Clock tick, soft rain, brown noise, and soft white noise, made by the app itself with no downloads.
- **Welcome back.** After 5 minutes away during a round, you choose whether to keep that time. A video or call that keeps the screen on counts as being there.

### Tasks and weekly plan

- **Task board** with To do, In progress, and Done. Drag cards to reorder them, or right-click for more.
- **Priorities, due dates, planned days, steps, and estimated rounds,** with up to 12 categories of your own.
- **Quick Add** in English or Chinese. It understands cues such as `#category`, `!high`, `@tomorrow`, and `2 rounds`.
- **This week's plan and personal intentions,** archived every Monday, with the option to carry unfinished items forward.
- **Catch a thought, Close the day, and Recently Deleted** for distractions, loose ends, and second thoughts.

### Reflections, history, and notes

- **Reflect on today or summarize the week.** The app writes a short note from your own records.
- **Ask a question** such as "How long did I work today?" or "What is due this week?", in English or Chinese. The app works out the answer from your records, without AI. If it does not understand a question, it says so.
- **History and charts** for every week: daily focus, time of day, and categories.
- **Quick notes** with a Markdown preview.

### Made for Windows

- **Near the clock:** closing the window hides it, and the timer keeps running. Click the icon near the clock for quick controls. It may be behind the `^` arrow.
- **Taskbar:** round progress on the app's button, plus start, pause, and skip when you right-click it.
- **Widget:** your round, today's total, and this week in the Widgets Board (`Win+W`), in two sizes.
- **Mini timer:** keep it on top of other windows, or on the desktop with a chart of your week.
- **App Actions:** ten actions that Windows can offer in places such as Click to Do, if your PC has them.
- **Command line:** for example `focusdesk start "Write report" --minutes 45`, `focusdesk note "Call back"`, or `focusdesk pause`.
- **Your look:** five themes, light and dark mode, and support for Windows contrast themes. English and Simplified Chinese.

### Keyboard shortcuts

| Action | Shortcut |
| --- | --- |
| Start or pause, **from any app** | `Ctrl+Alt+Enter` |
| Catch a thought, **from any app** | `Ctrl+Alt+J` |
| Start or pause | `Ctrl+Enter` |
| Skip break | `Ctrl+K` |
| End and reset round | `Ctrl+R` |
| Focus / Short break / Long break | `Ctrl+Alt+1` / `2` / `3` |
| Choose a task for the round | `Ctrl+F` |
| New task / Quick Add | `Ctrl+N` / `Ctrl+Shift+N` |
| Search tasks | `Ctrl+Shift+F` |
| Mini timer | `Ctrl+Shift+M` |
| Show or hide the sidebar | `Ctrl+\` |
| Overview / My tasks / Weekly history / Quick notes | `Ctrl+1` / `2` / `3` / `4` |
| Today's Activity | `Ctrl+Shift+A` |
| Catch a thought | `Ctrl+Shift+J` |
| Close the day | `Ctrl+Shift+D` |
| Preferences | `Ctrl+,` |
| Export desk / Restore backup | `Ctrl+Shift+E` / `Ctrl+O` |
| Quit | `Ctrl+Q` |

You can turn off the two shortcuts that work from any app in Preferences.

---

## 🔁 Moving your desk between Mac and Windows

The two apps use the same backup file, but they do not sync.

1. On the Mac, choose **Export desk** (`⇧⌘E`) and save the file.
2. Copy the file to your PC.
3. In Focus Desk for Windows, choose **Restore backup** (`Ctrl+O`) and pick the file.

Restoring adds to the desk you already have, and saves a safety copy first. The same steps work from Windows to Mac. Use version 1.6.0 or later on the Mac.

## Not in the Windows version yet

- Calendar: logging rounds to a calendar and showing what is next.
- AI-written answers. Reflections and questions work without AI, as described above.

---

## 🔒 Privacy

- **Everything stays on your PC.** Tasks, notes, and focus records are ordinary files in `%USERPROFILE%\FocusDesk`. Preferences → Tasks & Data shows the folder.
- **No accounts, analytics, or telemetry.** Focus Desk does not connect to the internet. Microsoft handles the download and updates through the Store.
- **Error details stay with you.** If something fails, the app writes technical details to `crash.txt` in the same folder. It is not sent anywhere.
- **Backups are yours.** An exported desk is a plain file that anyone who has it can read, so choose where you keep it.

## 💬 Feedback

Found a bug or have an idea? Please [open an issue](https://github.com/LujiaChen/Focus-Desk-Windows-Releases/issues). It helps to include your Windows version, the app version (1.0.0), and what you were doing. Please leave out any personal data.
