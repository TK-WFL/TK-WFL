<a href="https://workflow-lab.notion.site/"><picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
  <img src="assets/hero-light.svg" width="100%" alt="TK | Workflow Lab: Research-driven product building with Notion × AI (Research → Define → Build → Grow)">
</picture></a>

[日本語](https://github.com/TK-WFL) | **English**

I start from research, then build products and keep growing them.

By day I'm a researcher and product manager. I've designed and analyzed quantitative studies, and helped launch a SaaS product.<br>
As a Notion Ambassador in Japan, I study how to build workflows with Notion × AI.<br>
I run **[Workflow Lab](https://workflow-lab.notion.site/)**, a Japanese-language learning hub for Notion.

### What I build

<a href="https://github.com/TK-WFL/o2n"><picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/tile-o2n-dark.svg">
  <img src="assets/tile-o2n-light.svg" width="100%" alt="o2n: Obsidian → Notion migration, as a CLI and an MCP server">
</picture></a>

Moves an Obsidian vault to Notion while keeping links, folder hierarchy, frontmatter and attachments intact. Use it as a CLI, an MCP server, or a Claude plugin. It checks the vault before migrating, resumes where it stopped, and verifies the result afterwards (`o2n verify`).

[![release](https://img.shields.io/github/v/release/TK-WFL/o2n?label=release&color=2383E2)](https://github.com/TK-WFL/o2n/releases)
[![npm](https://img.shields.io/npm/v/@tk_wfl/o2n-cli?label=o2n-cli&color=cb3837&logo=npm)](https://www.npmjs.com/package/@tk_wfl/o2n-cli)
[![downloads](https://img.shields.io/npm/dm/@tk_wfl/o2n-cli?color=cb3837)](https://www.npmjs.com/package/@tk_wfl/o2n-cli)

<a href="https://github.com/TK-WFL/n-translator"><picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/tile-n-translator-dark.svg">
  <img src="assets/tile-n-translator-light.svg" width="100%" alt="N-Translator: face-to-face translation for Notion">
</picture></a>

Listens to an in-person conversation on your iPhone, translates it both ways in real time across 60 languages, and writes the original and the translation into Notion as you speak. You run it on your own Cloudflare account with your own Soniox and Notion API keys.

[![release](https://img.shields.io/github/v/release/TK-WFL/n-translator?label=release&color=2383E2)](https://github.com/TK-WFL/n-translator/releases)
[▶ Demo video (2:49, Japanese narration)](https://github.com/TK-WFL/n-translator/releases/download/v1.0.0/N-Translator_demo.mp4)

### How I build

I write code together with Claude Code. As in research work, I check before I ship.<br>
In o2n, these checks live in the tests and CI:

- A write that fails partway never creates the same page twice ([#333](https://github.com/TK-WFL/o2n/pull/333))
- Every command written in the README is checked against the CLI's own definitions ([#326](https://github.com/TK-WFL/o2n/pull/326))
- Tests run on Windows and macOS too ([#324](https://github.com/TK-WFL/o2n/pull/324))

### What I'm working on

- Project management with Notion AI, where meetings → minutes → decisions → tasks → knowledge flow naturally
- Automating work by combining Notion Custom Agents, Notion MCP and Claude Code

### Tools I use

![Notion](https://img.shields.io/badge/Notion-000000?logo=notion&logoColor=white)
![Claude](https://img.shields.io/badge/Claude_Code-D97757?logo=claude&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Cloudflare Workers](https://img.shields.io/badge/Cloudflare_Workers-F38020?logo=cloudflareworkers&logoColor=white)
![Obsidian](https://img.shields.io/badge/Obsidian-7C3AED?logo=obsidian&logoColor=white)

### Timeline

- 2026.12　Released o2n v0.8.2 and N-Translator v1.1.3
- 2026.12　Published an [article](https://note.com/tk108_/n/n50214493793f) for the Notion Advent Calendar 2026 (in Japanese)
- 2026.10　Released N-Translator
- 2026.07　Released o2n
- 2026.06　Became a Notion Ambassador

### Find me

- [Workflow Lab](https://workflow-lab.notion.site/): Notion courses, how-to guides and a free Discord community (in Japanese)
- [X @tk_researcher](https://x.com/tk_researcher): the latest on Notion and AI (in Japanese)
- [note](https://note.com/tk108_): hands-on write-ups and the 生成AI研究室 membership (in Japanese)
