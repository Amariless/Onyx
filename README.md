<p align="center">
  <img src="docs/banner.png" alt="Onyx" width="100%">
</p>

<p align="center">
  <a href="https://github.com/Amariless/Onyx/releases/latest"><img src="https://img.shields.io/badge/Windows-Installer_.exe-17161c?style=for-the-badge&labelColor=6d5ce8" alt="Download for Windows"></a>
  <a href="https://github.com/Amariless/Onyx/releases/latest"><img src="https://img.shields.io/badge/Linux-AppImage_·_.deb_·_.rpm-17161c?style=for-the-badge&labelColor=6d5ce8&logo=linux&logoColor=white" alt="Download for Linux"></a>
  <a href="https://github.com/Amariless/Onyx/releases/latest"><img src="https://img.shields.io/badge/Android-APK-17161c?style=for-the-badge&labelColor=6d5ce8&logo=android&logoColor=white" alt="Download for Android"></a>
  <a href="https://github.com/Amariless/Onyx-source"><img src="https://img.shields.io/badge/Source_code-6d5ce8?style=for-the-badge&labelColor=17161c" alt="Source code"></a>
</p>

<p align="center">
  <a href="https://github.com/Amariless/Onyx/releases/latest"><img src="https://img.shields.io/github/v/release/Amariless/Onyx?label=version&color=6d5ce8" alt="Latest version"></a>
  <a href="https://github.com/Amariless/Onyx/releases"><img src="https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/Amariless/apps/stats/Onyx.json" alt="Installer downloads"></a>
  <img src="https://img.shields.io/badge/license-MIT-3d444d" alt="MIT license">
  <img src="https://img.shields.io/badge/platform-Windows_|_Linux_|_Android-3d444d" alt="Windows, Linux and Android">
</p>

<p align="center">
  <img src="docs/01-page-dark.png" alt="Onyx in the dark theme showing a Kitchen page with a callout, a task list, a table and tags, in a project called Home renovation" width="100%">
</p>

## What it is

Onyx is a notes app with a block editor like Notion, whose pages are plain Markdown files in a folder like Obsidian. You never see the `#` or `**` while you write, and your notes stay `.md` files that any other editor can open, with or without Onyx.

Each **project** is a folder. Open the one you already have, start an empty one, import a Notion export, or use an Obsidian vault as it is.

## Highlights

<table>
<tr>
<td width="50%"><img src="docs/02-dark-backlinks.png" alt="Dark theme: a Budget page with the links panel showing the pages that link to it"></td>
<td width="50%"><img src="docs/03-search.png" alt="Search with Ctrl+K finding a word inside pages"></td>
</tr>
<tr>
<td valign="top"><b>Linked notes.</b> <code>[[Links]]</code> between pages, a panel with the pages that link here and the mentions not linked yet, tags, and a graph of your notes.</td>
<td valign="top"><b>Find anything.</b> <kbd>Ctrl</kbd>+<kbd>K</kbd> searches titles and text, inside PDFs too, with <code>"exact phrases"</code>, <code>-exclusions</code>, <code>tag:</code>, <code>in:</code> and <code>title:</code>.</td>
</tr>
<tr>
<td><img src="docs/04-new-project-import.png" alt="New project window: empty, import from Notion, or use an Obsidian vault"></td>
<td><img src="docs/05-appearance.png" alt="Appearance settings with themes, accent color, text size, editor font and page width"></td>
</tr>
<tr>
<td valign="top"><b>Bring your notes.</b> Import a Notion export with its pages, subpages, images, databases and icons, or open an Obsidian vault and keep using both.</td>
<td valign="top"><b>Your look.</b> Light, dark, Sepia, Nord, Forest, high contrast and <i>Desktop colors</i>, plus accent, font and page width.</td>
</tr>
</table>

<details>
<summary><b>Writing</b></summary>
<br>

- Type <kbd>/</kbd> for headings, lists, tables, callouts, code, images and more.
- Markdown shortcuts as you type, a block handle to drag, convert or color blocks, and multi-block selection.
- Code blocks with highlighting for more than 50 languages.
- Images, audio, PDF and video by dragging or pasting files; paste a link as a bookmark card or an embed.
- Covers and icons for pages, folders and projects.
- LaTeX formulas, Mermaid diagrams and columns.

</details>

<details>
<summary><b>Organizing</b></summary>
<br>

- Pages with subpages over normal folders; every folder is a page.
- Properties under the title, and Notion-style databases in Obsidian Bases format: table, cards and list views.
- Dataview queries, tasks with due dates and repeats, and Kanban boards.
- An optional daily journal and templates.
- Focus on a page: the sidebar and search stay inside that branch.
- A local version history for each note, and a trash you can restore from.

</details>

<details>
<summary><b>Sync, AI and plugins</b></summary>
<br>

- **GitHub sync** built in, no Git install needed: connect with your browser, pick or create a private repository, and Onyx syncs on its own with a visual conflict resolver.
- **AI assistant** (optional, off with one switch): improve, fix, summarize, translate or continue text with Claude, a local Ollama or any OpenAI-compatible server.
- **Plugins** with an API close to Obsidian's, isolated and with permissions.

</details>

<details>
<summary><b>What's new in 1.0</b></summary>
<br>

- Typing in very large pages no longer stutters, and they open faster (1.0.2).
- The graph of a project with thousands of pages appears at once (1.0.2).
- Files marked read-only are never overwritten: Onyx warns you and keeps what you wrote (1.0.2).
- With a full disk, saving never leaves a page or a history version cut in half (1.0.1).
- Pages with very long names can be saved, and pages with thousands of links open several times faster (1.0.1).
- Unfinished temporary files no longer reach GitHub, and a damaged project settings file is never replaced (1.0.1).
- If a page changes on disk while you type, Onyx keeps what you wrote and leaves the other version in the history.
- A page that isn't UTF-8 text is never overwritten: Onyx tells you why it can't open it.
- Pages that are symbolic links save to the original file.
- Importing from Notion never replaces project settings it can't read.
- Better names for screen readers, and security updates for the bundled libraries.
- Android is a preview: it is the same app, with less testing than the desktop version.

</details>

## Download

Open the [latest release](https://github.com/Amariless/Onyx/releases/latest) and pick the file for your device:

<div align="center">

| Your device | File to download | How to install |
|:---|:---|:---|
| **Windows 10 or 11** | `Onyx_1.0.2_x64-setup.exe` | Run it. If SmartScreen appears, choose *More info*, then *Run anyway*. |
| **Ubuntu, Debian, Linux Mint** | `Onyx_1.0.2_amd64.deb` | `sudo apt install ./Onyx_1.0.2_amd64.deb` |
| **Fedora, openSUSE** | `Onyx-1.0.2-1.x86_64.rpm` | `sudo dnf install ./Onyx-1.0.2-1.x86_64.rpm` or `sudo zypper install --allow-unsigned-rpm ./Onyx-1.0.2-1.x86_64.rpm` |
| **Any other Linux** | `Onyx_1.0.2_amd64.AppImage` | Make it executable (`chmod +x`) and open it. |
| **Android 8.0 or newer** | `Onyx_1.0.2_android-arm64.apk` | Open it on your phone and allow the install. Choose *Install anyway* if Play Protect asks. |

</div>

**Updates** are signed. On Windows and with the AppImage, Onyx installs new versions itself. With the `.deb` or `.rpm` it tells you and opens the download page. On Android the app downloads the update and you only accept the install.

There is no macOS version.

## Languages

<div align="center">
<table>
<tr>
<td align="center"><img src="docs/languages/en.png" width="40" alt="American English"><br><sub>English</sub></td>
<td align="center"><img src="docs/languages/es.png" width="40" alt="Spanish"><br><sub>Español</sub></td>
</tr>
</table>
</div>

## Feedback

Found a bug, have an idea or want to say something? Each button opens a short form.

<p align="center">
  <a href="https://github.com/Amariless/Onyx/issues/new?template=bug.yml"><img src="https://img.shields.io/badge/Report_a_bug-6d5ce8?style=for-the-badge" alt="Report a bug"></a>
  <a href="https://github.com/Amariless/Onyx/issues/new?template=idea.yml"><img src="https://img.shields.io/badge/Suggest_an_idea-6d5ce8?style=for-the-badge" alt="Suggest an idea"></a>
  <a href="https://github.com/Amariless/Onyx/issues/new?template=comment.yml"><img src="https://img.shields.io/badge/Leave_a_comment-6d5ce8?style=for-the-badge" alt="Leave a comment"></a>
</p>

## Open source

The code is in **[Amariless/Onyx-source](https://github.com/Amariless/Onyx-source)**, under the MIT license: you can use it, change it and share it, as long as you keep the credit. The icon sets (Lucide, Tabler, Phosphor, Simple Icons) and other libraries keep their own licenses. The app icon was designed by [Magnific](https://www.magnific.com/).

Onyx is not affiliated with Notion or Obsidian.

## More apps

<div align="center">
<table>
<tr>
<td align="center" width="20%"><a href="https://github.com/Amariless/Sonora"><img src="docs/apps/sonora.png" width="56" alt=""><br><b>Sonora</b></a><br><sub>Music player</sub></td>
<td align="center" width="20%"><a href="https://github.com/Amariless/Atelier"><img src="docs/apps/atelier.png" width="56" alt=""><br><b>Atelier</b></a><br><sub>Creative toolbox</sub></td>
<td align="center" width="20%"><a href="https://github.com/Amariless/atelier-mobile-releases"><img src="docs/apps/atelier-mobile.png" width="56" alt=""><br><b>Atelier Mobile</b></a><br><sub>Toolbox for Android</sub></td>
<td align="center" width="20%"><a href="https://github.com/Amariless/Socialite"><img src="docs/apps/socialite.png" width="56" alt=""><br><b>Socialite</b></a><br><sub>All your chats</sub></td>
<td align="center" width="20%"><a href="https://github.com/Amariless/Waypoint-Explorer"><img src="docs/apps/waypoint.png" width="56" alt=""><br><b>Waypoint Explorer</b></a><br><sub>File manager</sub></td>
</tr>
<tr>
<td align="center" width="20%"><a href="https://github.com/Amariless/Emojify"><img src="docs/apps/emojify.png" width="56" alt=""><br><b>Emojify</b></a><br><sub>Emoji picker</sub></td>
<td align="center" width="20%"><a href="https://github.com/Amariless/Linux-Store"><img src="docs/apps/linux-store.png" width="56" alt=""><br><b>Linux Store</b></a><br><sub>App store for Linux</sub></td>
<td align="center" width="20%"><a href="https://github.com/Amariless/Inkling"><img src="docs/apps/inkling.png" width="56" alt=""><br><b>Inkling</b></a><br><sub>Tabbed notepad</sub></td>
<td align="center" width="20%"><a href="https://github.com/Amariless/Kalky"><img src="docs/apps/kalky.png" width="56" alt=""><br><b>Kalky</b></a><br><sub>Calculator</sub></td>
<td align="center" width="20%"><a href="https://github.com/Amariless/Dial-Settings"><img src="docs/apps/dial-settings.png" width="56" alt=""><br><b>Dial Settings</b></a><br><sub>Settings for KDE Plasma</sub></td>
</tr>
</table>
</div>
