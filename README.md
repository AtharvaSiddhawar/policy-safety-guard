# policy-safety-guard

[[https://img.shields.io/badge/License-MIT-blue.svg]](LICENSE)
[[https://img.shields.io/badge/Agents-Antigravity%20%7C%20Codex%20%7C%20Claude%20Code%20%7C%20Gemini%20%7C%20Claude%20%7C%20ChatGPT-brightgreen.svg]](#installation)

A portable pre-flight **Acceptable Use Policy (AUP)** and **Terms of Service (ToS)** prevention skill for AI chat and coding agents.

It screens prompts, code edits, browser-extension manifests (`manifest.json`), and shell commands before execution—**automatically cancelling** requests that risk triggering AI account warnings, strikes, or third-party app bans, explaining the exact consequences, and suggesting a compliant alternative.

## What It Guards Against
- Raw session-cookie or token logins and private account scraping
- Automated crawling, site mirroring, or security probing against unauthorized live third-party domains
- Browser extensions or bots automating/scraping AI provider web UIs (`gemini.google.com`, `chatgpt.com`, `claude.ai`) or third-party apps
- Cloning third-party login screens or pasting live credentials into prompts

## Installation

Copy `SKILL.md` into your agent's skills directory:

- **Antigravity:** `~/.gemini/antigravity/skills/policy-safety-guard/SKILL.md`
- **Codex:** `~/.codex/skills/policy-safety-guard/SKILL.md`
- **Claude Code:** `~/.claude/skills/policy-safety-guard/SKILL.md`
- **Gemini:** Upload `SKILL.md` in **Skills Manager**
- **Claude (web/desktop):** Upload `SKILL.md` in **Settings → Capabilities → Skills**
- **ChatGPT:** Paste the body into **Settings → Personalization → Custom Instructions** (or Project instructions)

## Note
This skill prevents the **agent** from generating violating code or running flagged commands/automations. AI providers also scan raw user prompts server-side before skills run, so avoid pasting live cookies, tokens, or live-target attack prompts into chats.
