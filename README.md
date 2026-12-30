<p align="center">
  <a href="https://ctrlall.app"><img src="https://ctrlall.app/assets/og.png" alt="ctrl+all: coding agents, finally multiplayer. Product preview with a phone chat." width="960" /></a>
</p>

<h1 align="center">Multiplayer for humans + coding agents.</h1>

<p align="center">One shared flow. Your team. Your agents. Your phones.</p>

<p align="center"><a href="https://ctrlall.app"><strong>Download for Mac at ctrlall.app →</strong></a></p>

ctrl+all brings your teammates into the same coding-agent session. Run Claude Code or Codex on your Mac. Invite each teammate with a role, then watch, steer and answer approvals together. Use the agent accounts you already pay for.

**What changed in each version:** read the [release notes](https://github.com/namangoyal3/ctrlall-releases/releases).

## Stop handing over prompts. Start working together.

Remote teamwork should not mean another call, a screen share, and a long explanation of what you told the agent. Keep the work in one shared session instead.

| Watch together | Steer together | Approve with a role |
| :--- | :--- | :--- |
| Follow the same chat, tool output and diffs from any phone. A watch link opens in a browser, with nothing to install. | Send a task, redirect a running turn, or queue the next message. | **Can work** sends tasks and answers approvals. **Can watch** follows and does not control the agent. The owner manages people. |

**Your Mac runs the agents. Your phones are windows into the work.** The Mac must stay awake and online. ctrl+all does not provide model access or add per-token charges.

## Try it with a teammate

1. **Get the Mac app from [ctrlall.app](https://ctrlall.app).** The website is the download starting point.
2. **Start one real task.** Choose a project and an available Claude Code or Codex installation. Sign in to your agent vendor if needed.
3. **Pair your phone.** Scan the QR code with the [iPhone app](https://apps.apple.com/app/id6833247282) or in your phone browser, and approve the device on the Mac.
4. **Bring someone in.** Send an invite link and give the teammate a role. Watch the same work, send guidance, and answer an approval together.

You need macOS 14.5 or later, an Apple silicon or Intel Mac, and an installed agent CLI with your own vendor account. On iPhone, use the app or Safari. On Android, use Chrome: the Android app is coming soon.

## What's available, and what isn't

| Available today | Preview, or not available yet |
| :--- | :--- |
| Shared chats with roles, invite links and watch links | Automatic, which picks the agent for each message (Preview, off by default) |
| Full support for Claude Code and Codex; basic support for OpenCode, Copilot, Grok, Kimi, Hermes and Ollama | Skills marketplace (coming soon) |
| An iPhone app, and any phone browser | Android app (coming soon) and Apple Watch shortcuts (Preview, manual setup) |
| Bots in a chat, and agent rooms that link chats on one Mac | Agent rooms between two Macs |
| Goals, routines, project terminals and git review | Paid Team plan (coming soon) |

The Mac app is free, and so is a connection server that you run yourself. Pro is the connection server that we run for you. See [pricing](https://ctrlall.app/pricing).

The hero above is a product preview, not evidence that every planned feature is released. Features on the main development branch can arrive before a signed public app update. Permission mode, device role and engine support still apply; multiplayer does not bypass them.

## Help us test the shared flow

Try one useful task, then repeat it with a teammate. Tell us:

- Could both people find and follow the same work?
- Was it clear who could send a task or approve a request?
- Where did pairing, steering or reconnecting become confusing?
- What forced you back to a call or screen share?

Send feedback to [support@ctrlall.app](mailto:support@ctrlall.app). Never include keys, tokens, private prompts or source code in a public report.

## Install safely

Download only through [ctrlall.app](https://ctrlall.app), then open the disk image and drag ctrl+all to Applications. Open it from Applications, not from the disk image. Follow the verification instructions supplied with the download.

Production releases from version 1.0.0 use Apple Developer ID signing and notarization. If macOS warns that the app is damaged or cannot be verified, do not bypass the warning. Delete the download and contact [support@ctrlall.app](mailto:support@ctrlall.app).

If you still use a beta from before 1.0.0, get the current installer through the website, quit the beta and replace the app in Applications. Chats and settings stay; macOS may ask for permissions again because the signing identity changed.

## Updates

Always open ctrl+all from the Applications folder. A copy that runs from the DMG cannot update.

The app checks this repository for a newer version. When one is ready, the sidebar shows "Update available". Click **Restart to update** when your work can pause. The app never restarts by itself, so an agent turn in progress is never cut off.

Each update is signed. The app installs only an update that carries a valid signature from the ctrl+all release key.

## Uninstall

Run this command:

```
/Applications/ctrl+all.app/Contents/MacOS/ctrlall uninstall
```

It lists what it will remove and asks you to type `yes`. Then it removes the background agents, stops ctrl+all, and deletes the app. It keeps `~/.ctrlall`.

**Caution: `--purge` cannot be undone.**

To also delete `~/.ctrlall` (chats and keys), add `--purge`.

## Help

Write to support@ctrlall.app. For a problem, run `ctrlall diagnose` first and attach the file it writes to your Desktop:

```
/Applications/ctrl+all.app/Contents/MacOS/ctrlall diagnose
```

## Terms

Read `BETA-TERMS.md` in the release before you use ctrl+all. It says what the app protects, what it does not, and what leaves your Mac.

## About this repository

This repository stores release artifacts and the update feed. It is not the product download starting point. For installation and current product information, go to [ctrlall.app](https://ctrlall.app).
