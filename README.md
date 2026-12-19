# SilkNest

**Share screenshots and PDFs without the private parts. On your Mac, nothing uploaded.**

[![Latest release](https://img.shields.io/github/v/release/shxwat/silknest?label=release&color=f2b33d)](https://github.com/shxwat/silknest/releases/latest)
![macOS 14+](https://img.shields.io/badge/macOS-14%2B-0d1b36)
![Apple silicon](https://img.shields.io/badge/Apple%20silicon-arm64-0d1b36)
[![License: GPL-3.0](https://img.shields.io/badge/license-GPL--3.0-2b6cb0)](LICENSE)
![Price: free](https://img.shields.io/badge/price-free-2f9e5b)

> [!IMPORTANT]
> **Your screenshots and copies are yours.**
> - 🔒 **Stays on your Mac.** History, screenshots, text read from images and notes stay on it. No account, no ads. The one exception is Sync (Pro, off until you turn it on): new copies are then encrypted on your device before they leave it.
> - 🛡️ **Encrypted on disk.** AES-256-GCM with a key made on your Mac; owner-only and kept out of Time Machine.
> - 🙈 **Secrets are never saved.** Password-manager and concealed copies are never written to disk. API keys, tokens, card numbers and one-time codes (also inside screenshots) are masked, kept in memory only and gone after two minutes.
> - 🚫 **You decide what's caught.** Password managers are always skipped, and you can exclude any other app.
> - 🌐 **Few, documented network calls:** the update check to `silknest.app`; (Pro) license activation and removal with Dodo Payments, which send just your key; and, only if you turn Sync on, encrypted copies through SilkNest's relay, which keeps them at most 7 days and keeps no key.
> - 🆓 **Free, with an open-source core** (GPL-3.0). SilkNest Pro is an optional one-time upgrade.

Take a screenshot and SilkNest covers the emails, phone numbers, API keys, card numbers, Aadhaar and PAN
numbers, IP addresses, faces and QR codes in it before you paste it anywhere. The clean copy is already on
your clipboard; click the card if you want the original. Drop in a folder of screenshots or a bank-statement
PDF and get clean copies back. Apple's text recognition does the reading, on your Mac.

Claude Code, Codex, Cursor and other AI apps can use SilkNest over MCP: they search what you copied and
clean files for you, after you allow each one, and see tags like `[email]` instead of your private details.

A small 3D spider does the work. It lives on your desktop, catches everything you copy and keeps it in the
Nest (**⇧⌘Space**). Don't want to see it? Turn it off and SilkNest works quietly.

With **SilkNest Pro** ($12 once, no subscription) you clean any number of files, your copies reach your
phone and your other Macs, and Ask Silk rewrites a copy with Apple Intelligence or the Claude or ChatGPT
plan you already pay for.

![⇧⌘Space: silk shoots from the spider and the Nest unfolds with everything you copied](docs/silk-shot.gif)

## Features

- **Clean screenshots as you take them** — emails, phone numbers, names, addresses, API keys and tokens,
  passwords, card numbers, one-time codes, Aadhaar, PAN, UPI IDs, IFSC and account numbers, IP addresses,
  internal host names, faces, QR codes and barcodes go under frosted glass. Your own words too.
- **PDFs and folders at once** — menu bar → Clean Screenshots…, or right-click a file in Finder → Services →
  Clean with SilkNest. PDF pages with something covered are flattened, so the text can't be copied back out.
  Free cleans 3 files a day; Pro cleans any number.
- **Yo-yo paste (⌃⌘V)** — the spider drops your latest copies on a thread. Screenshots arrive under glass:
  ↩ pastes the clean one, Tab shows the original. A screenshot is never pasted before it's checked.
- **Your AI apps (MCP)** — Claude Code, Codex, Claude, Cursor, VS Code and Windsurf can search your copies,
  clean files and copy text for you, after you allow each app once. Secrets are never shared.
- **Compact Nest** — opens in the middle of the screen you're looking at (about 60% of it), over
  full-screen apps too. Type to search, ↩ to paste, ⇧↩ to paste as plain text, 1–9 for the newest.
- **Your latest 200 clips, or 1,000 with Pro** (plus everything you pin) — the web shows one page at a time;
  scroll or Page Up / Page Down for older ones.
  Pinned items come first and are never dropped.
- **Search everything** — text, links, domains, file names and the app you copied from. With Pro, also the
  words inside screenshots (read on your Mac with Apple Vision).
- **Paste Stack** — queue several items and paste them in order: ⌃⌥V after each copy (or ⌘↩ in the
  Nest), then every ⌘V pastes the next one.
- **Secret protection** — API keys and tokens, private keys, card numbers and one-time codes are
  recognised in copied text *and inside screenshots*. They're kept in memory only, shown masked or
  blurred, and disappear after two minutes.
- **Exclude apps** — pick apps whose copies the spider ignores (Settings, or "Don't Catch from …" in
  the menu bar). Password managers are always skipped.
- **Silk Notes** — quick notes that hang from the top of your screen on silk threads (⌥N). Write a time
  ("in 20 min", "at 4 pm") for a reminder with Snooze and Done, use `[ ]` for checklists, right-click
  for more; notes are found by Nest search too.
- **A spider with moods** — it glows red on the hunt, turns silver-blue and looks away from secrets,
  follows your pointer, wiggles after a burst of copies and dozes on a thread when you leave it alone.
  Every animation respects Reduce Motion, and it rests at about 1% CPU.
- **Desk pet** — seven levels from Hatchling to Legend, 15/25/50-minute focus sessions with a web that
  grows as you work, and break reminders (off by default).
- **Small extras** — drag items out to any app, drop files on the spider, uninstall from Settings.

### SilkNest Pro ($12 once)

| | Free | Pro |
|---|---|---|
| History | latest 200 copies | 1,000 copies |
| Sync with your phone and other Macs | — | ✓ |
| Search inside screenshots | — | ✓ |
| Smart Paste (clean links, tables to Markdown/CSV, case, JSON) | Trim, One Line | everything |
| Boards (`#replies`, `#work`…) | 1 | unlimited |
| Grab Text Anywhere (⌃⌥T) | 3 a day | unlimited |
| Pin to Screen | 1 | unlimited |
| Ask Silk (on-device writing help, macOS 26) | — | ✓ |
| Spiders | Golden Hunter, try others for 2 min | 6 Pro + festival spiders |

One payment covers up to 3 of your Macs and every future Pro update. If you used SilkNest before 1.4, you
keep the 1,000-copy history for free.

## Shortcuts

| Shortcut | What it does |
|---|---|
| ⌃⌘V | Yo-yo paste: your latest copies, screenshots clean |
| ⇧⌘Space | Open / close the Nest |
| ↩ / ⇧↩ | Paste the selected item / as plain text |
| 1 – 9 | Paste that item (with an empty search) |
| ⌘↩ | Add the selected item to the Paste Stack |
| ← → ↑ ↓, Tab | Move between items, open an item's card |
| Page Up / Page Down, scroll | Newer / older items |
| Esc | Close the card → clear the search → close the Nest |
| ⌃⌥V | Add your newest copy to the Paste Stack |
| ⌥N | New Silk Note |
| ⌃⌥T | Grab Text from Screen |

All global shortcuts can be changed in Settings.

## Install

Requires a Mac with Apple silicon and macOS 14 Sonoma or later.

**Download** — get `SilkNest-<version>.dmg` from [GitHub Releases](https://github.com/shxwat/silknest/releases/latest)
(or [silknest.app](https://silknest.app)), open it and drag SilkNest to Applications.

**Homebrew**

```sh
brew trust shxwat/tap && brew install --cask shxwat/tap/silknest
```

**Terminal** — downloads the release from silknest.app, checks its SHA-256 and code signature, and
installs it into Applications:

```sh
curl -fsSL https://silknest.app/install.sh | sh
```

### First launch: "Open Anyway"

SilkNest is **not notarized by Apple yet**, so macOS blocks the first launch:

1. Open SilkNest once; macOS says it can't be checked. Click **Done**.
2. Open **System Settings → Privacy & Security**, scroll down and click **Open Anyway** next to SilkNest.
3. Confirm with your password. From then on it opens normally.

![Open Anyway: click Done, then Open Anyway in System Settings, then confirm with your password](docs/open-anyway.gif)

**Why not notarized?** Notarization requires a paid Apple Developer ID ($99 a year). SilkNest is a free
project and doesn't have one yet. Instead, releases are signed with a permanent self-signed
"SilkNest Signing" certificate (so macOS keeps your permissions across updates), every download has a
published SHA-256, and updates must carry a valid Ed25519 signature. Notarization is planned.

### 1-click paste (optional)

To paste straight into your app, SilkNest needs **Accessibility** (System Settings → Privacy & Security →
Accessibility). It is used only to press ⌘V for you; nothing you type or see is recorded. Without it,
choosing an item copies it and you press ⌘V yourself.

## Privacy and security

- Clipboard history, screenshots, text read from images and notes stay on your Mac. The only exception is
  Sync (Pro, off until you turn it on).
- Stored encrypted (AES-256-GCM, a random key made on your Mac), owner-only, and excluded from Time
  Machine. Password-manager copies and detected secrets are never written to disk.
- Update check: a small signed `version.json` from `silknest.app` (20 s after launch, every 3 hours and on
  wake), and downloading an update. Nothing about you or your clipboard is sent; turn off automatic updates
  in Settings to stop it.
- Pro: entering a license key sends only that key and the word "Mac" to Dodo Payments, once. Removing the
  license sends the key again to free the seat. Pro features then work offline.
- Sync (Pro, off by default): new copies are encrypted on your device before they leave it and pass through
  `sync.silknest.app`, which can't read them, deletes them after 7 days and checks your license without
  storing it. Secrets, password-manager copies and files never sync.
- Grab Text and Ask Silk run entirely on your Mac (Apple's on-device text recognition and language model).
  Grab Text keeps only the text; the captured area is discarded.
- Removing an item or clearing the history deletes its files; Settings → Uninstall removes everything.

Details: [SECURITY.md](SECURITY.md). Report vulnerabilities privately (GitHub → Security → Report a vulnerability).

## Build from source

```sh
git clone https://github.com/shxwat/silknest.git && cd silknest
./scripts/build-app.sh          # ad-hoc signed when you don't have the SilkNest certificate
open .build/SilkNest.app
./scripts/test-motion.sh        # checks
```

This builds the open-source core of SilkNest. SilkNest Pro features and the sync relay are closed source.
See [CONTRIBUTING.md](CONTRIBUTING.md) for signing, tests, developer modes and code style.

## License

[GPL-3.0](LICENSE) © SilkNest
