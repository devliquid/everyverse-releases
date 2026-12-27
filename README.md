# Everyverse downloads

Everyverse is a remote control for your computer. Your favorite games, programs and streaming services are one click away, and one search box finds the rest: a game on this computer, or which service a show is on. It is free, with no account, ads or tracking.

Get the newest version from [Releases](https://github.com/devliquid/everyverse-releases/releases/latest):

- **Windows:** `Everyverse-<version>-Setup.exe`
- **Linux:** `Everyverse-x86_64.AppImage`. Make it executable (`chmod +x`), then open it.

**What it needs**

- Windows 10 or 11, 64-bit, with Microsoft Edge WebView2, which Windows 11 and most Windows 10 PCs already have. Setup tells you when it is missing.
- Or 64-bit Linux, such as Linux Mint 22 or Ubuntu 24.04.

**Good to know**

- Your own movies and shows: show it a folder or a drive, and they turn up in the search and in a TV guide with a channel for each folder. It only reads them. Joining a channel in the middle needs VLC, a free video player.
- Something planned for later is announced only while Everyverse is open.
- It asks before it looks around on your computer. If you say no, you can add things yourself.
- On streaming services it knows shows and where they belong. Films, and every other service that has a show, are not in this version yet.
- Shows open in your browser, on the service's own page. You sign in there as always; Everyverse never asks for a password.
- It does not know what you watched inside a service. "Still watching" keeps what you opened from Everyverse, with a note of your own.
- When you search, the name you type and your country go to Everyverse's lookup, which asks TMDB or TVmaze and doesn't write down who wanted to know. Everything else stays on your computer, in `%APPDATA%\Everyverse` or `~/.config/everyverse`.
- It looks for a new version when it opens and updates when you say so. Every update is checked against its SHA-256 file.
- The files are not signed, so Windows may show a "Windows protected your PC" notice the first time.

Everyverse is not made or endorsed by any of the services it opens. Shows come from [TVmaze](https://www.tvmaze.com/) (CC BY-SA). The open-source parts it uses are listed in `LICENSES.txt`.

More free apps: https://games.kb3dprints.com/#apps
