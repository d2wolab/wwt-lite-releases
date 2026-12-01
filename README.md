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
  <a href="#faq">FAQ</a> ·
  <a href="#한국어">한국어</a>
</p>

<!-- DEMO GIF: assets/demo.gif is drawn from the real bar and page display layer over a made-up shop page.
     Replace it with a screen recording of a real Chrome window when one is ready. -->
<p align="center"><img src="assets/demo.gif" width="900" alt="The agent searches a shop page, hands the window over at the sign-in step, the person signs in and presses Give back, and the agent goes on"></p>

BrowserTwin gives Claude Code, Codex and other AI agents a real Chrome window on your computer, in its
own profile. The command is `btwin`. You see everything the agent does, and a small bar on the window
lets you press **Take over**, do something yourself, then **Give back**.

> **Status:** public beta, [latest release](https://github.com/d2wolab/wwt-lite-releases/releases/latest).
> Things may still change; please [report issues](https://github.com/d2wolab/wwt-lite-releases/issues).
> This repository holds the downloads only (installers, install scripts, checksums). Source code is not published here.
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
Yes. The [license](LICENSE.md) lets you use it free of charge, for personal or commercial work.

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

- [License (EULA)](LICENSE.md): free to use; no modification, reverse engineering or redistribution.
- [Security](SECURITY.md): what BrowserTwin does and does not do, and how to report a vulnerability.
- [Privacy](PRIVACY.md): no telemetry; everything stays on your computer.

---

## 한국어

**BrowserTwin은 Claude Code, Codex 같은 AI 에이전트가 내 컴퓨터의 Chrome을 쓰게 해 줍니다. 나는 지켜보다가 언제든 직접 할 수 있습니다.**

에이전트는 전용 프로필로 열린 실제 Chrome 창을 조작합니다. 명령어 이름은 `btwin`입니다. 창 아래의 작은 막대에서 **직접 하기**를 누르면 내가 조작하고, **돌려주기**를 누르면 에이전트가 이어서 합니다. 이 저장소에는 설치 파일과 설치 스크립트만 있고 소스 코드는 없습니다.

> **상태:** 공개 베타입니다([최신 릴리스](https://github.com/d2wolab/wwt-lite-releases/releases/latest)). 바뀔 수 있으니 문제가 있으면 [이슈](https://github.com/d2wolab/wwt-lite-releases/issues)로 알려 주세요.
> 0.1.0-beta.1 때 이름은 **wwt-lite**(명령 `wwt-browser`)였습니다. 옛 명령도 그대로 됩니다.

### 왜 BrowserTwin인가

#### 에이전트와 내가 한 창을 번갈아 씁니다

일은 대부분 에이전트가 합니다. 로그인, 사람 확인, 휴대폰으로 온 인증 코드, 내가 정해야 할 일처럼 내 몫인 단계도 있습니다. BrowserTwin에서는 같은 창을 주고받으면서 처음부터 다시 하지 않고 이어 갑니다.

| ① 에이전트가 일함 | ② 내 차례 | ③ 에이전트가 이어 감 |
|---|---|---|
| <img src="assets/turn-1-working-ko.png" width="280" alt="에이전트가 상점 검색 결과를 읽는 중이고, 아래 막대에 직접 하기가 보임"> | <img src="assets/turn-2-your-turn-ko.png" width="280" alt="로그인 화면. 막대 위에 에이전트가 로그인한 뒤 돌려주기를 눌러 달라고 부탁함"> | <img src="assets/turn-3-back-ko.png" width="280" alt="로그인된 뒤 에이전트가 회원가를 읽고 막대에 메시지를 남김"> |
| 모든 단계를 지켜봅니다. 언제든 **직접 하기**를 누를 수 있습니다. | 에이전트가 할 일을 짧게 적어 창을 넘기고 기다립니다. | **돌려주기**를 누르면 에이전트가 멈춘 자리에서 이어 갑니다. |

- **언제든 끼어듭니다.** 막대의 **직접 하기**를 누르거나 단축키(Ctrl+Shift+Y, 맥은 Command+Shift+Y)를 씁니다.
- **필요할 때 에이전트가 먼저 부탁합니다.** 로그인, 사람 확인, 인증 코드, 내가 정할 일에서 "로그인한 뒤 돌려주기를 눌러 주세요" 같은 부탁과 함께 창을 넘깁니다.
- **마우스를 두고 다투지 않습니다.** 내가 창을 잡고 있는 동안 에이전트의 페이지 조작은 멈춥니다. 에이전트 안내서에는 창을 마음대로 다시 가져가지 말라고 적혀 있습니다.
- **알아서 이어 갑니다.** **돌려주기**를 누르면 에이전트가 알아채고 계속합니다. 대화창에 돌아가 "다 했어"라고 쓸 필요가 없습니다.
- **막대에서 다 보입니다.** 에이전트가 하는 일, 에이전트의 메시지, "에이전트가 부탁한 일"이 막대에 뜹니다. 막대에서 에이전트에게 메시지를 쓸 수도 있습니다.

#### 그 밖의 장점

- **평소 쓰는 Chrome은 그대로입니다.** 이미 설치된 Chrome을 전용 프로필로 띄웁니다. 평소 프로필의 쿠키·기록·저장된 비밀번호는 읽지도 바꾸지도 않습니다.
- **사이트에서 조용하게 움직입니다.** 사람 속도로 마우스·스크롤·입력을 하고, 사이트 권한은 Chrome 기본값 그대로 둡니다. CAPTCHA는 풀지 않고 사람에게 넘깁니다.
- **작고 빠른 모델로도 됩니다.** 페이지 전체 대신 필요한 글자나 목록만 읽을 수 있어서 저렴한 모델도 실제 작업을 해냅니다.
- **메뉴 막대(트레이) 앱**에서 작업마다 일하는 중인지 내 차례인지 보고, 바로 **돌려주기**를 누를 수 있습니다. 화면은 12개 언어를 지원합니다.

| 막대의 메시지 | 메뉴 막대(트레이) 앱 |
|---|---|
| <img src="assets/messages-ko.png" width="420" alt="막대의 메시지 칸: 에이전트가 부탁한 일과 최근 메시지, 답장 칸"> | <img src="assets/tray-ko.png" width="260" alt="트레이 앱 목록: 내 차례인 작업 하나와 돌려주기 버튼, 일하는 중인 작업 둘"> |

<sub>그림: 실제 막대와 페이지 표시를 가상의 상점 페이지 위에 그린 것입니다.</sub>

### 설치

명령 한 줄이면 됩니다. 파일을 직접 받을 필요가 없습니다.

**맥**(13.5 이상, Apple 실리콘): 터미널에 붙여 넣으세요.

```bash
curl -fsSL https://github.com/d2wolab/wwt-lite-releases/releases/latest/download/install.sh | sh
```

**윈도우**(10·11, x64): PowerShell에 붙여 넣으세요.

```powershell
irm https://github.com/d2wolab/wwt-lite-releases/releases/latest/download/install.ps1 | iex
```

**Google Chrome**이 있어야 합니다. 관리자 권한과 Node.js 설치는 필요 없습니다. 명령이 내 컴퓨터에 맞는 파일을 받아 서명과 지문(SHA-256)을 확인한 뒤에만 설치합니다. 확인에 실패하면 아무것도 설치하지 않습니다.

### 써 보기

Claude Code, Codex 같은 에이전트에 이렇게 적어 보세요.

```text
btwin으로 example.com을 열고 내용을 요약해 줘.
```

전용 프로필의 Chrome 창이 열리고, 아래에 작은 막대가 뜹니다. 작업 중에 **직접 하기**를 눌러 직접 바꿔 보고, **돌려주기**로 에이전트에게 넘겨 보세요. 멈춤 버튼은 작업을 끝냅니다.

더 해 볼 만한 예시:

```text
btwin으로 쇼핑몰에서 "무선 이어폰"을 검색해서 첫 10개 상품의 이름과 가격을 표로 정리해 줘.
로그인이나 인증을 물으면 창을 나에게 넘겨줘.
```

```text
btwin으로 공공데이터포털(data.go.kr)에서 서울시 공공자전거 대여소 데이터를 찾아서
제공 기관, 갱신 주기, 내려받기 형식을 알려 줘.
```

```text
btwin으로 http://localhost:3000 회원가입 화면을 열어서 빈 칸 제출, 잘못된 이메일, 정상 가입을
차례로 해 보고, 단계마다 스크린샷을 찍어 깨진 곳을 알려 줘.
```

설치 확인: 터미널에서 `btwin --version`, `btwin skill`.

### 사이트 로그인

에이전트가 내가 로그인한 사이트를 쓰게 하려면, 아래 명령을 한 번 실행하고 열리는 Chrome 창에서 직접 로그인하세요.

```bash
btwin setup
```

로그인은 내 컴퓨터의 BrowserTwin 전용 프로필에만 남습니다. BrowserTwin은 비밀번호를 묻거나 읽거나 저장하지 않습니다. 작업 중에 로그인이 필요하면 에이전트가 창을 나에게 넘겨줍니다.

### 업데이트

- **0.1.0-beta.2 이후:** 메뉴 막대(트레이) 앱에서 **⋯ → 업데이트 확인**을 누르거나 `btwin upgrade`를 실행하세요.
- **0.1.0-beta.1**(옛 이름 `wwt-browser`): 위 설치 명령을 한 번 더 실행하세요. 설치 폴더, 프로필, 로그인이 새 이름으로 옮겨집니다. `wwt-browser upgrade`도 됩니다.

업데이트도 설치와 같이 서명과 지문을 확인하고, 틀리면 설치하지 않습니다. 로그인과 설정은 그대로 남습니다.

### Claude 데스크톱 채팅에서 쓰기 (MCP)

1. 위 명령으로 BrowserTwin을 설치합니다.
2. [최신 릴리스](https://github.com/d2wolab/wwt-lite-releases/releases/latest)에서 `btwin.mcpb`를 받습니다.
3. 파일을 열거나 Claude 데스크톱 **Settings → Extensions**에 끌어다 놓습니다.

다른 MCP 앱에서는 명령 `btwin`, 인자 `mcp`(stdio)로 실행합니다. 내 컴퓨터에서만 돌고 외부 서버는 없습니다.

### 설치되는 것

모두 내 사용자 폴더에 들어갑니다.

| 항목 | 맥 | 윈도우 |
|---|---|---|
| `btwin` 명령 | `~/.local/bin/btwin`(옛 이름 `wwt-browser`도) | `%LOCALAPPDATA%\Programs\BrowserTwin\current`, 사용자 PATH에 추가 |
| 프로그램과 전용 Node.js | `~/Library/Application Support/BrowserTwin/` | `%LOCALAPPDATA%\Programs\BrowserTwin\` |
| 프로필·로그인·설정·로그 | `~/Library/Application Support/BrowserTwin/` | `%LOCALAPPDATA%\BrowserTwin\` |
| 메뉴 막대(트레이) 앱 | `~/Applications/BrowserTwin.app` | 시작 메뉴 바로 가기 **BrowserTwin** |
| 에이전트 스킬 `btwin` | `~/.agents/skills/btwin`, 그리고 폴더가 있으면 `~/.claude/skills/btwin`, `~/.codex/skills/btwin` | `%USERPROFILE%` 아래 같은 폴더 |

메뉴 막대 앱이 필요 없으면 `--no-menubar`, 스킬이 필요 없으면 `--no-skills`를 붙이세요(윈도우는 `-NoMenubar`, `-NoSkills`). 붙이는 방법은 위 영어 안내의 [What gets installed](#what-gets-installed)에 있습니다. 평소 Chrome 프로필은 건드리지 않습니다.

### 엔진 멈추기

엔진은 에이전트가 쓸 때 저절로 켜집니다. 멈춘 것 같으면 메뉴 막대(트레이) 앱에서 **⋯ → 엔진 다시 시작**을 누르세요. **⋯ → 종료**는 메뉴 막대(트레이) 앱을 닫습니다.

### 삭제

맥:

```bash
curl -fsSL https://github.com/d2wolab/wwt-lite-releases/releases/latest/download/install.sh | sh -s -- --uninstall
```

윈도우(PowerShell):

```powershell
& ([scriptblock]::Create((irm https://github.com/d2wolab/wwt-lite-releases/releases/latest/download/install.ps1))) -Uninstall
```

프로그램만 지우고 **프로필·로그인·설정은 남깁니다.** 다시 설치하면 그대로 이어서 쓸 수 있습니다. 이것까지 지우려면 `--purge`(윈도우는 `-Purge`)를 더 붙이세요. 지우기 전에 `delete`를 입력하라고 묻습니다. 평소 Chrome 프로필은 건드리지 않습니다.

### 다운로드 직접 확인

설치 명령이 이미 모두 확인합니다. 파일을 직접 확인하려면 `shasum -a 256 <파일>`(맥) 또는 `Get-FileHash <파일> -Algorithm SHA256`(윈도우) 결과를 릴리스의 `SHA256SUMS`와 비교하세요. `SHA256SUMS.sig`는 `SHA256SUMS`에 대한 BrowserTwin 릴리스 서명입니다. 맥 빌드는 Apple Developer ID로 서명하고 공증도 받습니다.

### 자주 묻는 질문

- **평소 쓰는 Chrome은 안전한가요?** 네. 따로 만든 전용 프로필로 Chrome을 띄웁니다. 평소 프로필의 쿠키·기록·저장된 비밀번호는 읽지도 바꾸지도 않고, 평소 Chrome과 나란히 써도 됩니다.
- **비밀번호는요?** 비밀번호·쿠키·토큰을 읽거나 저장하거나 보내지 않고, 다른 브라우저에서 가져오지도 않습니다. 로그인이 필요하면 에이전트가 창을 넘겨주고 내가 직접 입력합니다. `btwin setup`으로 미리 한 번 로그인해 둘 수도 있습니다.
- **무료인가요?** 네. [라이선스](LICENSE.md)상 개인·업무용 모두 무료입니다.
- **윈도우에서 "알 수 없는 게시자" 경고가 떠요.** 윈도우 빌드는 아직 코드 서명이 없어서 윈도우나 백신이 경고할 수 있습니다. 한 줄 설치 명령은 실행 전에 모든 파일을 서명된 `SHA256SUMS`와 대조합니다.
- **wwt-lite(`wwt-browser`)를 쓰고 있었어요.** 0.1.0-beta.1 때 이름입니다. 설치 명령을 한 번 더 실행하면 설치, 프로필, 로그인이 BrowserTwin으로 옮겨집니다. `wwt-browser` 명령도 계속 됩니다.
- **Intel Mac, Linux는요?** 아직 지원하지 않습니다. Apple 실리콘 Mac(macOS 13.5 이상)과 Windows 10/11 x64만 지원합니다. 필요하면 이슈로 알려 주세요.
- **내 데이터가 어디로 가나요?** 사용 정보를 모으지 않습니다. 페이지·스크린샷·로그는 내 컴퓨터에 남고, 내가 돌리는 에이전트에게만 전달됩니다.

### 라이선스·보안·개인정보

[LICENSE.md](LICENSE.md)(무료 사용, 수정·역분석·재배포 금지), [SECURITY.md](SECURITY.md)(취약점은 Security 탭의 Report a vulnerability로), [PRIVACY.md](PRIVACY.md)(사용 정보 수집 없음).
