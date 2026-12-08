<p align="center"><img src="docs/icon.png" width="128" alt="Claudometer icon"></p>

# Claudometer — unofficial Claude usage meter

A tiny macOS menu bar app (plus a desktop widget) that shows how much of your **Claude plan limits** you've used: the 5‑hour session window and the weekly windows, each with a reset countdown. On Ultra, which has no 5‑hour limit for verified accounts, it shows the weekly limits. When another limit runs high (say weekly at 80%), it gets its own lettered ring in the menu bar so you don't miss it, and in Settings you can keep weekly or per-model limits (like Fable) next to the session ring all the time. The popover also charts the last 7 or 30 days and, when you're using a limit fast, says when you'd hit it at this pace; an optional alert warns you once when a limit would run out well before it resets. Click any limit to copy all your limits as an image. Open the menu with a keyboard shortcut from any app, put your limits in Claude Code's status line, or read them from the Shortcuts app. Have a personal and a work account? Add up to three more with a claude.ai session key and switch between them in the popover. In English or Russian.

> **Unofficial.** Claudometer is an independent project. It is not affiliated with, endorsed by or supported by Anthropic. It relies on an **undocumented** usage endpoint that may change or stop working at any time; if the format changes, the app says "Usage format not recognised" instead of showing wrong numbers.

<p align="center">
  <img src="docs/screenshots/menubar-light.png" height="36" alt="Menu bar item">
  <br><br>
  <img src="docs/screenshots/popover-light.png" width="300" alt="Popover">
  &nbsp;
  <img src="docs/screenshots/widget-medium-dark-high.png" width="388" alt="Medium desktop widget">
</p>

## Requirements

- macOS 14 Sonoma or later
- A Claude Pro, Max or Ultra subscription and **Claude Code signed in** (`claude` → `/login`). Claudometer reuses that login.

## Install

```bash
brew install --cask faithful-developer/tap/claudometer
# or, without Homebrew:
curl -fsSL https://raw.githubusercontent.com/Faithful-developer/claudometer/main/scripts/install.sh | bash
```

Both download the latest release, check it against the SHA-256 GitHub publishes, and install it to Applications. You can also download `Claudometer-x.y.z.dmg` from [Releases](https://github.com/Faithful-developer/claudometer/releases) and drag the app to Applications.

**Desktop widget:** right-click the desktop → **Edit Widgets…** → search "Claudometer".

**Updates:** Claudometer checks for new releases once a day, shows a dot on the menu bar icon and sends one notification per version. **Install Update** in the menu (or *Settings → About*) downloads, verifies and installs it, then restarts the app.

### "Claudometer can't be opened" on first launch

Only for a DMG downloaded in a browser. The app is not notarized by Apple, so Gatekeeper blocks it the first time. Either:

1. Try to open the app once, then go to **System Settings → Privacy & Security**, scroll down to the message about Claudometer and click **Open Anyway**. Only needed once per version.
2. Or clear the quarantine flag in Terminal: `xattr -dr com.apple.quarantine /Applications/Claudometer.app`

Homebrew, the install script and **Install Update** skip this step.

## What it reads, and what it never does

**Reads**
- Your **Claude Code login token** from the macOS Keychain item `Claude Code-credentials`, **read-only**. Claudometer never changes or deletes it.
- Your usage from `api.anthropic.com/api/oauth/usage`, the same account endpoint Claude Code uses.
- It saves only usage numbers (the last percentages and reset times, plus the readings and per-day totals for the charts; no token) to `~/Library/Application Support/Claudometer/`, so the widget can show them.
- *Optional, off by default:* a claude.ai `sessionKey` you paste in yourself (see [claude.ai backup](#optional-claudeai-backup)).
- *Only when you save a session key:* the organization ID in Claude Code's `~/.claude.json`, to tell whether the key belongs to your Claude Code account or to [another account](#optional-more-accounts). Nothing else in that file is read.

**Sends** a check-in once a day, so the developer can count how many people use Claudometer: a random ID made on your Mac, the app version, language and macOS version. Nothing about your Claude account or usage; the server stores no IP addresses and deletes rows after 90 days. The same values also go to [TelemetryDeck](https://telemetrydeck.com), with the ID hashed, to count active users. To turn it off (this also forgets the ID), switch off **Settings → General → Privacy → Send a daily anonymous check-in**.

**Never**
- Never writes a token or key to disk, `UserDefaults`, logs or the widget's folder. Tokens stay in memory; the optional session key lives only in Claudometer's own Keychain item.
- Never logs credentials or usage.
- Never talks to any server except Anthropic (`api.anthropic.com`, and `claude.ai` only if you enable the backup), GitHub (`api.github.com`, a daily anonymous check for new releases, and `github.com` when you install an update) and the check-in counter above (`claudometer-stats.claudometer.workers.dev` and TelemetryDeck's `nom.telemetrydeck.com`).

### About the Keychain prompt

The first time Claudometer reads Claude Code's login, macOS may show *"Claudometer wants to use your confidential information stored in 'Claude Code-credentials' in your keychain."* That's expected: it's how the app reuses your existing Claude Code login instead of asking for a password. Choose **Always Allow** so it doesn't ask on every check. You can revoke it any time in Keychain Access. On a new install, a short welcome window explains this first, and any prompt comes only after you click **Continue**.

## Status line, Shortcuts and a keyboard shortcut

The shortcut, the status line and the export are set up in **Settings → Advanced**. The status line and the two "Get" actions read only what Claudometer has already saved: no extra requests, no Keychain access.

**Claude Code status line.** The app's own binary prints your limits in one line:

```bash
/Applications/Claudometer.app/Contents/MacOS/Claudometer --status
# Session 42% · 2h 14m | Weekly 17% | Fable 5%
```

**Copy Setting** puts a ready `statusLine` entry on the clipboard; paste it into the top level of `~/.claude/settings.json`. For scripts, `--status --json` prints the same reading with stable keys, and `--account <name>` picks an account. The numbers are as fresh as the app's last check, so the app has to be running.

**Shortcuts.** *Get Claude Usage* returns a limit's percent as a number, *Get Claude Usage Summary* returns the line above, and *Refresh Claude Usage* does what Refresh Now does. They appear in the Shortcuts app under Claudometer.

**Keyboard shortcut.** Click **Record Shortcut** and press a combination with ⌘, ⌃ or ⌥ to open the menu from any app. None is set by default, and no Accessibility permission is needed.

**History.** Under the daily chart, **30 days** shows the last month and compares the last 7 days with the 7 before. **Export CSV…** saves each limit's use per day.

## Optional: claude.ai backup

Claude Code refreshes its login only while it's running, so after about 8 hours with Claude Code closed the token expires and Claudometer shows the last known numbers. If you want usage to stay live anyway, paste your claude.ai `sessionKey` cookie in **Settings → Accounts** and press **Save & Test**.

- **Off by default.** Nothing happens unless you paste a key.
- Used only while Claude Code's login is expired or missing, or while Claude Code's usage check is rate limited. Claude Code's login always comes first.
- Stored only in Claudometer's own Keychain item and sent only to `claude.ai`. **Remove** deletes it.
- It's your full claude.ai web session and the claude.ai endpoint is also undocumented, so skip this if you're not comfortable with that.

## Optional: more accounts

To watch another Claude account too (say a work Team plan next to your personal one), paste the `sessionKey` of a browser signed in to it under **Settings → Accounts → Add Account**. You can add up to three.

- The popover gets a switcher (⌘1…⌘4), and the menu bar shows the account you pick there.
- Each desktop widget shows the account you choose in **Edit Widget**, where you can also pick its main limit.
- Limit and outage alerts cover every account, with its name in the title.
- Each key gets its own Keychain item, sent only to `claude.ai`. **Remove Account…** deletes the key and that account's history.

## Feedback

Found a bug or have an idea? [Open an issue](https://github.com/Faithful-developer/claudometer/issues).

## License

Free to download and use; see [LICENSE](LICENSE). "Claude" is a trademark of Anthropic; this project only refers to it to describe what it measures.
