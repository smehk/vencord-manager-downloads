# Vencord Manager

**English** · [Français](README.fr.md)

Vencord Manager installs [Vencord](https://vencord.dev) on Discord for Windows and keeps it up to date, along with your own plugins, without typing a single command.

**[⬇️ Download Vencord Manager for Windows](https://github.com/smehk/vencord-manager-downloads/releases/latest/download/VencordManagerSetup.exe)**

Source code (GPL-3.0): [github.com/smehk/vencord-manager](https://github.com/smehk/vencord-manager).

> Vencord Manager is not affiliated with Discord or Vencord. Modified clients are not allowed by Discord's terms of service: you use them at your own risk.

---

## 🟢 I'm new, I just want it to work

### What you need

- A PC running **Windows 10 or Windows 11**.
- **Discord installed** on your PC (the app, not the browser version).
- An internet connection.

### Install

1. Click the **Download** link at the top of this page.
2. Open the `VencordManagerSetup.exe` file you just downloaded.
3. If Windows shows **“Windows protected your PC”**: click **More info**, then **Run anyway**. This message appears for every small app without a paid certificate; it does not mean the file is dangerous.
4. Click **Next**, then **Install**. No need to be an administrator.
5. At the end, leave **Launch Vencord Manager** checked and click **Finish**.

### First launch

The first time, Vencord Manager sets everything up on its own: it installs the tools it needs (Git, Node.js and pnpm), then downloads Vencord. **This can take a few minutes.** If Windows asks for permission in the meantime, accept it.

To switch the interface to English, open **Settings** (the button at the bottom left) and pick **English** under the interface language.

### Put Vencord on Discord

1. In Vencord Manager, choose your Discord version (usually **Stable**).
2. Click the big **Apply to Stable** button.
3. Discord closes and restarts on its own, with Vencord. That's it.

To turn on plugins: in Discord, open **User Settings → Vencord → Plugins**.

### Updates

You have nothing to do. Every time it opens, Vencord Manager checks for a new version and **offers to install it**: click **Yes**, it updates and restarts.

### If something goes wrong

- **Discord no longer opens correctly**: in Vencord Manager, in the **Maintenance** section, open **Advanced actions** and click **Remove Vencord from this edition**. Discord goes back to normal.
- **An error shows up**: close Vencord Manager, open it again and retry. The red message in the console tells you what is blocking.
- **Uninstall**: Windows Settings → **Apps → Installed apps → Vencord Manager → Uninstall**. Remove Vencord from Discord first if you want an unmodified Discord.

---

## 🔧 I know my way around

### Downloads

Every [release](https://github.com/smehk/vencord-manager-downloads/releases) contains two files:

| File | Use |
| --- | --- |
| `VencordManagerSetup.exe` | Installer (Inno Setup), per user, no elevation. Shortcuts, an entry in “Installed apps”, an uninstaller. Installs the WebView2 runtime if it is missing. |
| `VencordManager.exe` | Portable version, a single file. It is also the file the app downloads to update itself. |

Silent install: `VencordManagerSetup.exe /VERYSILENT /SUPPRESSMSGBOXES /NORESTART`.

### Requirements

- Windows 10 or 11, .NET Framework 4.x (included in Windows).
- Microsoft Edge WebView2 (preinstalled on Windows 11). It is only used for the animated effects: without it, the app works, just without effects.
- Git, Node.js LTS and the pnpm version pinned by Vencord. If they are missing, they are installed on first launch: Git and Node.js through **winget**, pnpm through npm.

### How it works

- The Manager clones **official Vencord** (`Documents\Vencord` by default, can be changed), builds it with `pnpm build`, then connects it to Discord with the official installer `VencordInstallerCli.exe` (a “dev” install that points to your local build).
- Your own plugins go into `src/userplugins` in the Vencord folder. You can import them by drag and drop in the Plugins tab.
- Before each Vencord update, your local changes are set aside (`git stash`), then reapplied.
- Supported Discord editions: Stable, PTB, Canary and Dev.

### Locations

| What | Where |
| --- | --- |
| Installed app | `%LOCALAPPDATA%\Programs\Vencord Manager` |
| Settings | `%LOCALAPPDATA%\VencordLauncher\preferences.txt` |
| Caches (effects, Vencord installer) | `%LOCALAPPDATA%\VencordLauncher\` |
| Vencord source | `Documents\Vencord` (default) |

Uninstalling removes the app and the caches, but keeps your settings and your Vencord folder.

### Automatic updates

On startup, the app queries this repository's `releases/latest` through the GitHub API. If the published version is newer, it offers to install it. The downloaded file is checked (SHA-256 digest provided by GitHub, size, product name and version number) before it replaces the executable, with a rollback if anything fails.
