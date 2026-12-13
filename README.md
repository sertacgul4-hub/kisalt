<p align="center"><img src="app-icon.png" width="128" alt="Kısalt"></p>

<h1 align="center">Kısalt</h1>

<p align="center"><b>Say it in fewer characters.</b><br><i>Daha az karakterle söyle.</i></p>

<p align="center"><a href="https://sertacgul4-hub.github.io/kisalt/en/">English guide</a> · <a href="https://sertacgul4-hub.github.io/kisalt/">Türkçe rehber</a> · <a href="https://github.com/sertacgul4-hub/kisalt/releases/latest">Latest release</a> · <a href="SECURITY.md">Security</a> · <a href="README.tr.md">README (Türkçe)</a></p>

A desktop app that fits long text into a character or line limit: a live counter and three shorter versions. Free, open source and local-first: your text stays on your computer until you start an action, and then goes only to the AI provider you picked.

## See Kısalt in action

<p align="center"><img src="docs/media/demo.gif" width="860" alt="Kısalt demo"></p>

<table>
<tr><td align="center"><img src="docs/media/home.png" width="420" alt="Home"><br><sub>Home</sub></td><td align="center"><img src="docs/media/result.png" width="420" alt="Three shorter versions"><br><sub>Three shorter versions</sub></td></tr>
<tr><td align="center"><img src="docs/media/settings.png" width="420" alt="AI settings"><br><sub>AI settings</sub></td><td align="center"><img src="docs/media/dark.png" width="420" alt="Dark appearance"><br><sub>Dark appearance</sub></td></tr>
</table>

<sub>Screens show sample data.</sub>

## What it does
- Live counter while you type: characters, words and lines; turns red over the limit.
- Presets: LinkedIn note 400, X post 280, SMS 160, Instagram bio 150, card 8 lines.
- Set your own limit in characters or lines.
- Pick a tone (same, more formal, warmer) and language (same, Turkish, English).
- Three shorter versions, each re-counted locally; if all overshoot, a shorter set is requested.
- The counter works without a key and offline.

## Download and use
- **macOS (Apple Silicon, macOS 11+):** `Kisalt_<version>_aarch64.dmg` from [the latest release](https://github.com/sertacgul4-hub/kisalt/releases/latest). Open it and drag Kısalt to Applications.
- **Windows (x64):** `Kisalt_<version>_x64-setup.exe` from the same page. It installs for the current user, no admin rights needed.
- **First run:** open **Settings** and add an API key. A **Gemini** key is free at [aistudio.google.com/apikey](https://aistudio.google.com/apikey) and comes with a free quota; a **Claude** key from [console.anthropic.com](https://console.anthropic.com/settings/keys) is pay-as-you-go. **Test connection** tells you at once whether it works.
- **Not signed yet:** early builds have no Apple notarization or Windows Authenticode signature, so the system warns once. On macOS, try to open the app, then choose **Open Anyway** in System Settings → Privacy & Security (or run `xattr -cr "/Applications/Kisalt.app"`). On Windows, choose **More info → Run anyway** in SmartScreen.
- **Checksums:** every release includes `SHA256SUMS.txt`. Check a download with `shasum -a 256 <file>` (macOS) or `Get-FileHash <file>` (Windows).

## Shortcuts
| Shortcut | Action |
|---|---|
| ⌘/Ctrl + Enter | Shorten the text |
| ⌘/Ctrl + , | Open AI settings |
| Esc | Stop a running request |

## Build
Requirements: Node 22, Rust (stable) and the [Tauri prerequisites](https://v2.tauri.app/start/prerequisites/) for your system.

```sh
npm ci
npm run dev     # run with live reload
npm run build   # build the installer for this machine
```

The app is plain HTML, CSS and JavaScript in `src/` (no framework, no build step) inside a small [Tauri 2](https://tauri.app) shell in `src-tauri/`. Shared code lives in `src/shared/`.

**Releasing:** bump `version` in `src-tauri/tauri.conf.json` and `package.json`, then push to `main`. GitHub Actions builds macOS and Windows, creates the `v<version>` tag and release, and attaches `SHA256SUMS.txt`. You can also start it from **Actions → Release → Run workflow**.

## Privacy and updates
- No analytics, no account, no server of ours.
- Your API key, settings and texts are stored only in the app's local storage on your computer.
- Text leaves your computer only when you press the action button, and only to the provider you selected (Google or Anthropic) over HTTPS. Their own data policies apply to that request.
- The app does not update itself. New versions appear on the [Releases](https://github.com/sertacgul4-hub/kisalt/releases) page and the [download page](https://sertacgul4-hub.github.io/kisalt/en/).

## Sister app
[Eşleş](https://github.com/sertacgul4-hub/esles) compares a job posting with your CV.

## License and acknowledgments
Kısalt's source is released under the [MIT License](LICENSE).
- [Tauri](https://tauri.app) (MIT / Apache-2.0) provides the desktop shell.
