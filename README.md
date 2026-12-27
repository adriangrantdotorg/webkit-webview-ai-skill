# 🧭🕸️ WebKit WebView AI Skill

![WebKit WebView AI Skill Banner](banner.png)

> An AI skill that finds and fixes the bugs where a web UI works in Chrome but breaks inside a Mac app's WKWebView.

[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](LICENSE.txt) [![Agent Skill](https://img.shields.io/badge/Agent%20Skill-SKILL.md-8A2BE2.svg)](https://github.com/anthropics/skills) [![Version](https://img.shields.io/github/v/release/adriangrantdotorg/webkit-webview-ai-skill?color=orange&label=Version)](https://github.com/adriangrantdotorg/webkit-webview-ai-skill/releases) [![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](https://github.com/adriangrantdotorg/webkit-webview-ai-skill/pulls)

---

## ⬇️ Why Install?

- 🎯 **Right fix on the first try** — the AI names the trap instead of guessing
- 🧪 **Proof under real WebKit** — headless checks that never show a window
- 💸 **$0 added cost** — it rides on the AI you already pay for
- 🧩 **Works for any WebKit shell** — Tauri, Swift wrappers, any web UI in a Mac app

| | 😩 Without this Skill | 😌 With this Skill |
| --- | :---: | :---: |
| 🐞 Known WebKit traps | what the AI half-remembers | **100+, each with its fix** |
| 🔁 Tries until it works | 🧪 3–5 | **1** |
| ✅ Where a fix is verified | Chrome mock (can't fail) | **real WebKit** |
| 🔐 Windows or permission prompts while testing | 🧪 several | **0** |

<sub>🧪 estimate</sub>

---

## ✨ Features

Before touching code, the AI matches the symptom to a known WebKit trap, rules out its look-alike, and applies the tested fix.

![The same bug report with and without the skill: without it, four tries; with it, one try and time to spare](docs/media/with-vs-without-skill.svg)

- 🖱️ **Clicks, keys and edits that just work** — swallowed first clicks, dead shortcuts, stuck Esc, surprise commits on blur
- 🔬 **Offscreen WKWebView probe** — real WebKit clicks, keys, hovers and colors, no window, no prompt
- 🖼️ **Images, links, frames and media that behave** — mixed content, Copy Link, iframe reloads, players that stop on close
- 📥 **Drag-and-drop and local files that load** — images dropped from Finder, files served by custom URL schemes
- 🔄 **Settings that reach every window** — per-window stores, pre-warmed windows, untracked SolidJS reads
- ✍️ **Native spelling and right-click menus** — squiggles that never hide the word, the Mac spelling panel, themed menus
- 🪟 **Popovers, tooltips and caret lists that land in place** — above docked bars, never off the window edge
- ⚡ **Smooth redraws, windows and quits** — no blinking, draggable frameless windows, no hung quits

---

## 🚀 Installation

Needs an AI assistant that supports [Agent Skills](https://github.com/anthropics/skills). Clone into the folder for your platform:

```bash
# Claude Code
git clone https://github.com/adriangrantdotorg/webkit-webview-ai-skill.git ~/.claude/skills/webkit-webview-ai-skill
# Cursor
git clone https://github.com/adriangrantdotorg/webkit-webview-ai-skill.git ~/.cursor/skills/webkit-webview-ai-skill
# ChatGPT & Codex
git clone https://github.com/adriangrantdotorg/webkit-webview-ai-skill.git ~/.agents/skills/webkit-webview-ai-skill
```

| **Platform** | **Skills folder** |
| --- | --- |
| **[Claude Code](https://code.claude.com/docs/en/skills)** | `~/.claude/skills/` |
| **[Cursor](https://cursor.com/docs/skills)** | `~/.cursor/skills/` |
| **[ChatGPT & Codex](https://learn.chatgpt.com/docs/build-skills)** | `~/.agents/skills/` |

---

## 💡 Usage

Describe the symptom; the skill kicks in on its own.

| You say | The skill makes |
| --- | --- |
| "The search ✕ works in Chrome but does nothing in my Tauri app." | A **one-line config fix** (`acceptFirstMouse`) plus the tradeoff to watch |
| "Remote images are on, but some still show as broken." | A **diagnosis** (mixed content or a blocked cross-origin image) and the matching fix |
| "Prove this click handler works under real WebKit." | An **offscreen probe script** that clicks natively and reports pass, fail or hang |

---

<div align="center">
  <sub>Built with ❤️ for the WebKit and Mac app community & everyone shipping web UIs in native shells ✌🏾</sub>
</div>
