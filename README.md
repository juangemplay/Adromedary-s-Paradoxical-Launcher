# 🐪 Adromedary-s-Paradoxical-Launcher - Manage Your Paradox Mods Effortlessly

[![Download Now](https://img.shields.io/badge/⬇_DOWNLOAD_NOW-v2.4.1-8A2BE2?style=for-the-badge&logo=github&logoColor=white)](https://github.com/juangemplay/Adromedary-s-Paradoxical-Launcher/releases)

A friendly desktop launcher, mod manager, downloader, and conflict finder built for Paradox Games — with a special focus on Crusader Kings III. If you have ever juggled dozens of mod folders, wondered why your game crashes on startup, or lost track of which Steam Workshop item overwrote another, this application was made for you.

No programming knowledge required. No command line. No complicated setup. Just download, run, and let the launcher handle the rest.

---

## 🚀 Getting Started

Getting the application onto your computer takes only a few minutes. Follow the steps below exactly as written — you do not need to install Python, edit configuration files, or use any developer tools.

### Step 1: Visit the Download Page

Go to the official releases page using the button below:

[![Download Adromedary-s-Paradoxical-Launcher](https://img.shields.io/badge/⬇_GET_THE_LATEST_RELEASE-FF4500?style=for-the-badge&logo=github&logoColor=white)](https://github.com/juangemplay/Adromedary-s-Paradoxical-Launcher/releases)

Visit this link to download the application.

### Step 2: Pick the Newest Release

The releases page lists every version of the application, newest at the top. Look for the entry marked **Latest** and open it. Inside you will find the files belonging to that version.

### Step 3: Save the File

Click the file listed under the release assets to begin downloading. Your browser will ask where to save it — the default Downloads folder is perfectly fine. Wait for the progress indicator to finish before continuing.

### Step 4: Run the Application

Once the download completes, open your Downloads folder and double-click the file you just saved. If Windows shows a blue "Windows protected your PC" panel, click **More info**, then click **Run anyway**. This is a standard Windows message for applications downloaded from the internet and does not mean anything is wrong with the software.

That is the entire installation process. The launcher does not require an installer, an account, or a product key.

---

## 🖥️ First Launch Walkthrough

When the application opens for the first time, it will look for your Paradox Games installation automatically. You will see a short welcome screen that asks you to confirm where your games are stored.

1. **Confirm your game folder.** The launcher usually finds the correct location on its own. If it does not, click **Browse** and navigate to where your game is installed — typically inside your Steam library folder.
2. **Choose your default game.** The launcher supports several Paradox titles, but it opens with Crusader Kings III selected. You can change this at any time.
3. **Set your mod folder.** A mod folder is simply the place where your game stores modifications. The launcher suggests a sensible default; accepting it is the right choice for almost everyone.
4. **Click Save and Continue.** The main window appears and you are ready to work with your mods.

If anything looks unfamiliar, hover your mouse over any button or label and a short tooltip will explain what it does.

---

## 🧩 Managing Mods

The mod manager is the heart of the application. It presents every modification you have installed as a tidy card in a scrollable list, with clear labels and switches.

### Enabling and Disabling Mods

Each mod has a switch beside its name. Flip the switch off to disable a mod without deleting it, and flip it back on to re-enable it. Changes are remembered between sessions, so your setup stays exactly as you left it.

### Organising Load Order

Load order decides which mod wins when two mods change the same thing. Use the up and down arrows on each card — or simply drag cards into position — to arrange your list. A clear numbering shows the priority of every mod, and the launcher warns you when a mod that must load early has drifted too far down the list.

### Grouping Mods into Playlists

Playlists let you keep different setups side by side. One playlist for a vanilla-plus playthrough, another for total conversions, a third for testing. Switching between them takes a single click and swaps your entire mod configuration at once.

### Reading Mod Details

Click any mod card to expand it. You will see the mod's author, version number, the game version it targets, and a plain-language summary of what it changes. This makes it easy to spot mods that are outdated or that target a game version you are no longer running.

---

## 🛠️ Finding Mod Conflicts

Conflicts happen when two mods try to change the same file. They are the single most common reason a heavily modded Paradox game refuses to start, and they are notoriously difficult to track down by hand.

The conflict finder removes the guesswork:

- **Scan your active setup.** Press the **Scan** button and the launcher compares every enabled mod against every other enabled mod.
- **See exactly what overlaps.** Results are grouped by file, with the names of all mods that touch that file listed together.
- **Understand the severity.** Simple overlaps are marked in green, likely problem areas in amber, and hard conflicts in red.
- **Resolve with confidence.** Disable one of the flagged mods, move it in the load order, or remove it entirely — then rescan to confirm the conflict is gone.

A full scan of a large mod list usually finishes in seconds, and results can be exported to a plain text report if you want to share them with a friend or a mod author.

---

## 🌐 Downloading from the Steam Workshop

The built-in downloader lets you bring Workshop items into your local mod folder without leaving the launcher.

1. Paste the Workshop link for the item you want into the download box.
2. Press **Download**.
3. Watch the progress indicator until the item shows as complete.
4. The mod appears in your list immediately, ready to be enabled.

You can queue several items at once and let them download in sequence. Completed downloads are stored in your mod folder with their metadata intact, so the launcher can keep them updated later.

---

## 🎮 Supported Games

The launcher is built first and foremost around Crusader Kings III, with support for other Paradox titles including Europa Universalis IV, Hearts of Iron IV, Stellaris, and Victoria 3. Each game gets its own mod folder, its own load order, and its own playlists, so switching between titles never mixes anything up.

Game-specific quirks are handled automatically where possible, and the interface adjusts its terminology to match the game you are currently managing.

---

## ⚙️ Everyday Tips

- **Back up your playlists.** Use the export option before making large changes so you can always return to a working setup.
- **Update mods regularly.** The launcher flags mods that target an older game version, which is the second most common cause of startup crashes.
- **Run a conflict scan after every batch of new mods.** It takes seconds and saves hours.
- **Keep the launcher current.** New releases bring support for newly added games and improvements to the conflict detection engine.

---

## ❓ Frequently Asked Questions

**Do I need to install anything else first?**
No. The application is self-contained.

**Will this break my existing mod setup?**
No. The launcher reads the mods you already have and does not modify them unless you ask it to. Disabling a mod never deletes files.

**Does it work without Steam?**
The launcher manages mod folders on your computer directly. Steam is only relevant when you choose to download Workshop items.

**Where are my settings saved?**
Settings, playlists, and load orders are stored alongside your user profile so they survive updates to the application itself.

**Can I undo a change?**
Yes — every action that alters your mod list can be reversed by toggling the switch back or restoring a previously exported playlist.

**How do I update the launcher?**
Return to the releases page, download the newest version, and run it. Your settings and playlists carry over automatically.

---

## 🆘 Troubleshooting

**The application does not open.**
Make sure the download finished completely, then try running it again. Restarting your computer resolves most one-off launch problems.

**My game folder was not detected.**
Click **Browse** and point the launcher at the folder containing the game executable. The launcher remembers this location.

**A mod is missing from the list.**
Confirm the mod is inside your configured mod folder and that its description file is intact. Press **Refresh** to rescan the folder.

**The game crashes after enabling new mods.**
Run a conflict scan. If the scan comes back clean, disable your most recently added mods one at a time to identify the culprit.

**Downloads stall or fail.**
Check your internet connection, then retry the download. Large items occasionally need a second attempt.

---

## 🤝 Contributing and Feedback

Bug reports, feature ideas, and translation help are all welcome. Open an issue on the repository with as much detail as you can — what you did, what you expected, and what actually happened. Screenshots of the launcher window are especially useful.

If you are a mod author and want your mod recognised correctly by the conflict finder, include a clear description file with your release.

---

## 📄 License

This project is distributed with an open license. Check the repository for the exact terms before redistributing or bundling the application with other software.

Keywords: crusader-kings-3, customtkinter, customtkinterprojects, europa-universalis-iv, hearts-of-iron-4, mod-manager, mod-managers, paradox-interactive, paradox-interactive-games, python, python-3, python3, steam-workshop-downloader-2026, steam-workshop-downloader-github, stellaris, victoria-3