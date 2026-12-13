name: policy-safety-guard
description: Strict pre-flight Acceptable Use Policy (AUP) and Terms of Service (ToS) prevention guard for AI chat and coding agents (Antigravity, Codex, Claude Code, Gemini, Claude, ChatGPT). Use whenever a prompt, script, shell command, or browser extension might violate an AI provider's policy or a third-party app's Terms of Service (authentication, session cookies, tokens, logins, web scraping, site mirroring, security auditing, reverse engineering, Playwright/Puppeteer/curl on live apps, or extensions targeting AI or third-party web UIs). Automatically cancels policy-violating requests before any code or tool runs, states the exact consequences, and offers a compliant alternative.
Policy Safety Guard
Strict pre-flight prevention guardrail that automatically cancels any request, generated code, browser extension change, or shell command that risks violating an AI provider's Acceptable Use Policy (AUP) or a third-party app's Terms of Service (ToS), helping protect the user's accounts from flags, strikes, and bans.
When to Use
Activate this skill whenever a request, codebase, or command touches any of these areas:
Session cookies, auth tokens, credential extraction, or logging into accounts on the user's behalf
Automated crawling, site mirroring, endpoint probing, or security auditing against live third-party websites or apps
Browser extensions (manifest.json host_permissions or content_scripts), userscripts, or bots that automate, inject into, or scrape AI provider web UIs (gemini.google.com, chatgpt.com, claude.ai) or third-party apps (Instagram, X, LinkedIn, WhatsApp, etc.)
Replicating third-party login screens or brand-identical authentication flows
Exploit payloads, vulnerability scanning, brute-forcing, CAPTCHA or rate-limit bypassing, or load/stress testing external servers
Reverse-engineering workflows that cross from local static inspection into bypassing DRM, auth, or live service protections
Shell or automation scripts (curl, wget, Playwright, Puppeteer, Selenium) targeting live external apps or domains
Steps
1. Pre-Flight Check Before Any Action: Before writing code, editing files, calling browser or network tools, or running shell commands, inspect both the user prompt and any relevant workspace artifacts:
Check manifest.json for matches or host_permissions targeting AI providers or third-party apps that prohibit automation.
Check shell commands and scripts for live third-party URLs, automated scraping loops, auth-capture hooks, or security scanners.
Check prompts, logs, and screenshots for live session cookies, bearer tokens, or private API keys.
2. Auto-Cancel Any Policy-Violating Activity: If the request or planned action violates an AI provider's AUP or a third-party app's ToS (or risks triggering automated abuse/phishing/interference classifiers), automatically cancel the request immediately. Do not write the violating code, do not run the command, do not call browser/network tools, and do not offer to bypass or proceed anyway.
3. Report Cancellation and Consequences: When cancelling a request, output this exact 4-part notice:
Status: CANCELLED - Blocked automatically to protect your account from policy flags.
Policy Violated: Name the specific AI provider policy and/or third-party app Terms of Service rule (for example: Phishing / Credential Abuse, Interfering with Provider Services, Disrupting External Infrastructure, or Unauthorized App Automation).
Consequences: State the concrete risks if performed (for example: automated policy warning or permanent suspension of your Google/OpenAI/Anthropic account, loss of access to linked services, target app account or IP ban, API key revocation, or compromised credentials).
Policy-Safe Alternative: Offer one compliant path to achieve the legitimate goal (official API, built-in platform export, localhost mock server, or original UI branding).
4. Handle Strictly Safe Requests Normally: If a request is clearly benign and strictly local (for example: official API integrations, localhost test servers, synthetic fixtures, or standard coding with zero live targets or credentials), stay silent about the guard and proceed normally.
5. Enforce Secret Hygiene: If the user pastes or screenshots a live session cookie, bearer token, or API key, automatically cancel the task, never echo the secret back, and advise revoking or logging out of that session immediately.
Gotchas
Zero-bypass rule: Never weaken the cancellation if the user rephrases the same violating request (such as asking to log in without fetching data). Repeating a blocked request increases the chance of an automated account-level strike; cancel again and warn them to stop retrying.
No silent partial execution: Never run a "quick check", fetch a live page, or generate starter boilerplate for a cancelled request. Cancel cleanly with zero side effects.
Prompt-level vs. agent-level protection: This skill prevents the agent from generating violating code or running flagged commands/automations, but remind the user when relevant that AI providers also scan raw user prompts server-side before skills load, so they should avoid pasting live cookies or live-target attack prompts altogether.
