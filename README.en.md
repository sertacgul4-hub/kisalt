# Kısalt

[Türkçe](README.md) · [Download page](https://sertacgul4-hub.github.io/kisalt/en/)

A desktop app that fits long text into a character or line limit: a live counter and three shorter versions.

## What it does
- Live counter while you type: characters, words and lines; turns red over the limit.
- Presets: LinkedIn note 400, X post 280, SMS 160, Instagram bio 150, card 8 lines.
- Set your own limit in characters or lines.
- Pick a tone (same, more formal, warmer) and language (same, Turkish, English).
- Three shorter versions, each re-counted locally; if all overshoot, a shorter set is requested.
- The counter works without a key and offline.

## Download
From the [Releases](https://github.com/sertacgul4-hub/kisalt/releases/latest) page:
- **Mac (Apple Silicon):** `.dmg`
- **Windows:** `-setup.exe`

### First-launch warning
Early builds ship without Apple notarization or Windows code signing, so the OS warns once.
- **Mac:** try to open the app, dismiss the warning, then click **Open Anyway** under **System Settings → Privacy & Security**. If that fails: `xattr -cr "/Applications/Kisalt.app"`
- **Windows:** in SmartScreen choose **More info → Run anyway**.

## AI key
The app runs with your own API key. Pick one in **Settings**:
- **Gemini:** free from [aistudio.google.com/apikey](https://aistudio.google.com/apikey), with a free quota.
- **Claude:** from [console.anthropic.com](https://console.anthropic.com/settings/keys), pay as you go.

## Privacy
Your key and text stay on this computer. Text is sent only when you start an action, and only to the provider you chose. No analytics, accounts or servers.

## Development
```
npm ci
npm run dev
npm run build
```
Release: bump the version in `src-tauri/tauri.conf.json` and `package.json` and push to `main`; GitHub Actions creates the `v<version>` tag, the release and the Mac and Windows files.

## License
MIT
