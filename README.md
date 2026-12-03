<p align="center">
  <img src="assets/logo.svg" width="96" height="96" alt="BrowserTwin logo">
</p>

<h1 align="center">BrowserTwin</h1>

<p align="center">
  <b>Let your AI agent use Chrome on your computer, while you watch and take over whenever you like.</b>
</p>

<p align="center">
  <a href="#why-browsertwin">Why</a> ·
  <a href="#install">Install</a> ·
  <a href="#try-it">Try it</a> ·
  <a href="#update">Update</a> ·
  <a href="#faq">FAQ</a>
</p>

<!-- DEMO GIF: assets/demo.gif is drawn from the real bar and page display layer over a made-up shop page.
     Replace it with a screen recording of a real Chrome window when one is ready. -->
<p align="center"><img src="assets/demo.gif" width="900" alt="The agent searches a shop page, hands the window over at the sign-in step, the person signs in and presses Give back, and the agent goes on"></p>

BrowserTwin gives Claude Code, Codex and other AI agents a real Chrome window on your computer, in its
own profile. The command is `btwin`. You see everything the agent does, and a small bar on the window
lets you press **Take over**, do something yourself, then **Give back**.

> **Status:** public beta, [latest release](https://github.com/d2wolab/wwt-lite-releases/releases/latest).
> Things may still change; please [report issues](https://github.com/d2wolab/wwt-lite-releases/issues).
> This repository holds the downloads (installers, install scripts, checksums). The source code is at
> [d2wolab/browsertwin](https://github.com/d2wolab/browsertwin).
>
> BrowserTwin was called **wwt-lite** (command `wwt-browser`) in 0.1.0-beta.1. The old command still works.

## Why BrowserTwin

### You and the agent take turns in one window

Most of a task is the agent's to do. Some steps are yours: signing in, a human check, a code sent
to your phone, a decision only you should make. BrowserTwin lets you pass the same window back and
forth, without starting over.

| ① The agent works | ② Your turn | ③ The agent goes on |
|---|---|---|
| <img src="assets/turn-1-working-en.png" width="280" alt="The agent reads a shop's results; the bar at the bottom shows Take over"> | <img src="assets/turn-2-your-turn-en.png" width="280" alt="A sign-in page; above the bar the agent asks the person to sign in and press Give back"> | <img src="assets/turn-3-back-en.png" width="280" alt="Signed in; the agent reads the member prices and posts a message on the bar"> |
| You see every step. Press **Take over** at any time. | The agent hands you the window with a short note of what to do, and waits. | Press **Give back**. The agent picks up where it stopped. |

- **Step in whenever you like.** Press **Take over** on the bar, or the shortcut (Ctrl+Shift+Y,
  or Command+Shift+Y on macOS).
- **The agent asks when it needs you.** At a sign-in, a human check, a verification code or a
  decision, it gives you the window with a note such as "Please sign in, then press Give back."
- **No fighting over the mouse.** While you have the window, the agent's page actions stop, and its
  guide tells it never to take the window back on its own.
- **It continues by itself.** When you press **Give back**, the agent is told and carries on. You
  don't have to go back to the chat to say "done".
- **The bar keeps you in the loop.** It shows what the agent is doing, its messages, and what it
  asked you to do. You can also type a message to the agent there.

### More reasons

- **Your everyday Chrome stays yours.** It runs the Chrome you already have, in a separate profile.
  Your normal profile, its cookies, history and saved passwords are never read or changed.
- **Calm on websites.** It moves the mouse, scrolls and types at a human pace, leaves site
  permissions at Chrome's defaults and does not solve CAPTCHAs; those are handed to you.
- **Works with small, fast models.** Agents can read just the text or a list of items from a page
  instead of a huge page dump, so low-cost models can do real tasks too.
- **A menu bar / tray app** shows each agent task and whether it is **Working** or waiting for
  **Your turn**, with **Give back** right there. The app is available in 12 languages.

| Messages on the bar | Menu bar / tray app |
|---|---|
| <img src="assets/messages-en.png" width="420" alt="The bar's message card: the agent's request and its latest message, with a box to reply"> | <img src="assets/tray-en.png" width="260" alt="The tray app lists tasks: one waiting for you with Give back, two working"> |

<sub>Pictures: the real bar and page display drawn over a made-up shop page.</sub>

## Install

One command. You don't need to download anything by hand.

**macOS** (13.5 or later, Apple silicon). Paste into Terminal:

```bash
curl -fsSL https://github.com/d2wolab/wwt-lite-releases/releases/latest/download/install.sh | sh
```

**Windows** (10 or 11, x64). Paste into PowerShell:

```powershell
irm https://github.com/d2wolab/wwt-lite-releases/releases/latest/download/install.ps1 | iex
```

You also need **Google Chrome**. No administrator rights and no separate Node.js are needed.

The command downloads the right file for your computer, checks its signature and checksum, and only
then installs it. If a check fails, nothing is installed. [What gets installed](#what-gets-installed)

## Try it

Open Claude Code, Codex or another agent and type:

```text
Use btwin to open example.com and summarize the page.
```

A Chrome window opens in its own profile, with a small bar at the bottom. While the agent works,
press **Take over** on the bar to use the window yourself, then **Give back** to let the agent
continue. The stop button ends the task.

A few more to paste:

**Price check**

```text
Use btwin to search an online shop for "wireless earbuds", and give me the
names and prices of the first 10 results as a table. If the site asks me to sign
in or verify anything, hand the window to me.
```

**Public data lookup**

```text
Use btwin to open the World Bank open data site, find the population of
South Korea and Japan for the last 5 years, and give me a small table with the
source link.
```

**Web app QA**

```text
Use btwin to open http://localhost:3000, sign-up flow first. Try an empty
form, an invalid email and a valid sign-up. Take a screenshot of each step and
list anything that looks broken.
```

Check the install from a terminal:

```bash
btwin --version
btwin skill
```

## Sign in to sites

To let the agent use sites you are signed in to, run this once and sign in yourself in the Chrome
window that opens:

```bash
btwin setup
```

Your sign-ins stay in BrowserTwin's own profile on your computer. BrowserTwin never asks for, reads or
stores your passwords. When a site asks for a sign-in during a task, the agent hands the window to you.

## Update

- **0.1.0-beta.2 or later:** open the BrowserTwin menu bar / tray app, then **⋯ → Check for
  updates**. Or run:

  ```bash
  btwin upgrade
  ```

- **0.1.0-beta.1** (old name `wwt-browser`): run the [install command](#install) once more. It moves
  your install, profile and sign-ins to the new name. `wwt-browser upgrade` also works.

Updates are checked the same way as the install: if the signature or checksum is wrong, nothing is
installed. Your sign-ins and settings are kept.

## Use in Claude desktop chat (MCP)

1. Install BrowserTwin with the [command above](#install).
2. Download `btwin.mcpb` from the [latest release](https://github.com/d2wolab/wwt-lite-releases/releases/latest).
3. Open it, or drag it into Claude desktop's **Settings → Extensions**.

Claude can then browse with BrowserTwin from a normal chat. Other MCP apps can start the local server
directly: command `btwin`, argument `mcp` (stdio). It runs on your computer only; there is no hosted
server.

## What gets installed

Everything goes into your user folder.

| Item | macOS | Windows |
|---|---|---|
| `btwin` command | `~/.local/bin/btwin` (and `wwt-browser`, the old name) | `%LOCALAPPDATA%\Programs\BrowserTwin\current`, added to your user PATH |
| Program and its own Node.js | `~/Library/Application Support/BrowserTwin/` | `%LOCALAPPDATA%\Programs\BrowserTwin\` |
| Profiles, sign-ins, settings, logs | `~/Library/Application Support/BrowserTwin/` | `%LOCALAPPDATA%\BrowserTwin\` |
| Menu bar / tray app | `~/Applications/BrowserTwin.app` | Start menu shortcut **BrowserTwin** |
| Agent skill `btwin` | `~/.agents/skills/btwin`, and `~/.claude/skills/btwin`, `~/.codex/skills/btwin` if those folders exist | the same folders under `%USERPROFILE%` |

Options:

| | macOS | Windows |
|---|---|---|
| Skip the menu bar / tray app (for example on a server) | `--no-menubar` | `-NoMenubar` |
| Skip the agent skill | `--no-skills` | `-NoSkills` |

macOS, with an option:

```bash
curl -fsSL https://github.com/d2wolab/wwt-lite-releases/releases/latest/download/install.sh | sh -s -- --no-menubar
```

Windows, with an option:

```powershell
& ([scriptblock]::Create((irm https://github.com/d2wolab/wwt-lite-releases/releases/latest/download/install.ps1))) -NoMenubar
```

The installer does not touch your normal Chrome profile. On macOS it does not change the keychain or
your shell profile; if `~/.local/bin` is not on your PATH, it prints the line to add. On Windows it
changes nothing in the registry except your user PATH.

## Stop the engine

The engine starts by itself when an agent needs it. If it seems stuck, open the menu bar / tray app
and choose **⋯ → Restart engine**. **⋯ → Quit** closes the menu bar / tray app.

## Uninstall

macOS:

```bash
curl -fsSL https://github.com/d2wolab/wwt-lite-releases/releases/latest/download/install.sh | sh -s -- --uninstall
```

Windows (PowerShell):

```powershell
& ([scriptblock]::Create((irm https://github.com/d2wolab/wwt-lite-releases/releases/latest/download/install.ps1))) -Uninstall
```

This removes the program but **keeps your profiles, sign-ins and settings**, so a later install
picks up where you left off. To delete those too, add `--purge` (Windows: `-Purge`). It asks you to
type `delete` before anything is removed:

```bash
curl -fsSL https://github.com/d2wolab/wwt-lite-releases/releases/latest/download/install.sh | sh -s -- --uninstall --purge
```

```powershell
& ([scriptblock]::Create((irm https://github.com/d2wolab/wwt-lite-releases/releases/latest/download/install.ps1))) -Uninstall -Purge
```

Your normal Chrome profile is never touched.

## Verify a download yourself

The install command already checks everything. To check a file by hand, compare its SHA-256 with the
line for it in the release's `SHA256SUMS`:

```bash
shasum -a 256 <file>                     # macOS
Get-FileHash <file> -Algorithm SHA256    # Windows PowerShell
```

`SHA256SUMS.sig` is the signature of `SHA256SUMS` by the BrowserTwin release key; the installers check
it before anything runs. macOS builds are also signed with an Apple Developer ID and notarized.

## FAQ

**Is my everyday Chrome safe?**
Yes. BrowserTwin starts Chrome with its own separate profile. Your normal profile, its cookies,
history and saved passwords are never read or changed. You can keep using your everyday Chrome side
by side.

**What about passwords?**
BrowserTwin does not read, store or send passwords, cookies or tokens, and it does not import them
from other browsers. When a site needs a sign-in, the agent hands the window to you and you type it
yourself. You can also sign in once ahead of time with `btwin setup`; that sign-in stays in
BrowserTwin's own profile on your computer.

**Is it free?**
Yes. From 0.1.0-beta.8 BrowserTwin is free software under the [GNU AGPL-3.0](LICENSE): use it at
home or at work, for any purpose, at no cost. The source is at
[d2wolab/browsertwin](https://github.com/d2wolab/browsertwin). If you want to ship BrowserTwin inside
a product without publishing your source under the AGPL, see [COMMERCIAL.md](COMMERCIAL.md).

**Windows shows a warning about an unknown publisher.**
Windows builds are not code-signed yet, so Windows or antivirus tools may warn about them. The
one-line installer checks every download against the signed `SHA256SUMS` before anything runs; you
can also [verify a download yourself](#verify-a-download-yourself).

**I used wwt-lite / `wwt-browser`.**
That was the name in 0.1.0-beta.1. Run the [install command](#install) once more; it moves your
install, profile and sign-ins to BrowserTwin. The `wwt-browser` command keeps working.

**Intel Mac or Linux?**
Not yet. BrowserTwin supports Apple silicon Macs (macOS 13.5+) and Windows 10/11 x64. Tell us in
[issues](https://github.com/d2wolab/wwt-lite-releases/issues) if you need another platform.

**Does it send my data anywhere?**
No telemetry. Pages, screenshots and logs stay on your computer and go only to the agent you run
yourself. See [Privacy](PRIVACY.md).

## License, security and privacy

- [License](LICENSE): GNU AGPL-3.0 (from 0.1.0-beta.8). Source: [d2wolab/browsertwin](https://github.com/d2wolab/browsertwin).
  Earlier versions: [their End User License Agreement](LICENSE-0.1.0-beta.7.md).
- [Commercial license](COMMERCIAL.md): for embedding BrowserTwin in closed-source products.
- [Trademarks](TRADEMARKS.md): the BrowserTwin™ name and logo are not covered by the code license.
- [Acceptable use](ACCEPTABLE_USE.md): you are responsible for what you and your agents do.
- [Security](SECURITY.md): what BrowserTwin does and does not do, and how to report a vulnerability.
- [Privacy](PRIVACY.md): no telemetry; everything stays on your computer.
