<a href="https://workflow-lab.notion.site/"><picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
  <img src="assets/hero-light.svg" width="100%" alt="TK | Workflow Lab。リサーチ起点で、Notion × AI のプロダクトをつくって育てる（Research → Define → Build → Grow）">
</picture></a>

**日本語** | [English](https://github.com/TK-WFL/TK-WFL/blob/main/README.en.md)

リサーチ起点で、プロダクトをつくって育てています。

本業はリサーチャー兼 PdM。定量調査の設計・分析と、SaaS の立ち上げを担当してきました。<br>
Notion 公式アンバサダーとして、Notion × AI で仕事の流れをつくる方法を研究しています。<br>
Notion の学び場 **[Workflow Lab](https://workflow-lab.notion.site/)** を運営しています。

### つくっているもの

<a href="https://github.com/TK-WFL/o2n"><picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/tile-o2n-dark.svg">
  <img src="assets/tile-o2n-light.svg" width="100%" alt="o2n：Obsidian → Notion 移行ツール（CLI と MCP サーバー）">
</picture></a>

Obsidian の vault を、リンク・フォルダ階層・frontmatter・添付ファイルを保ったまま Notion へ移すツールです。CLI、MCP サーバー、Claude のプラグインで使えます。移す前の確認、途中からの再開、移した後の照合（`o2n verify`）までそろっています。

[![release](https://img.shields.io/github/v/release/TK-WFL/o2n?label=release&color=2383E2)](https://github.com/TK-WFL/o2n/releases)
[![npm](https://img.shields.io/npm/v/@tk_wfl/o2n-cli?label=o2n-cli&color=cb3837&logo=npm)](https://www.npmjs.com/package/@tk_wfl/o2n-cli)
[![downloads](https://img.shields.io/npm/dm/@tk_wfl/o2n-cli?color=cb3837)](https://www.npmjs.com/package/@tk_wfl/o2n-cli)

<a href="https://github.com/TK-WFL/n-translator"><picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/tile-n-translator-dark.svg">
  <img src="assets/tile-n-translator-light.svg" width="100%" alt="N-Translator：対面翻訳 for Notion">
</picture></a>

iPhone で聞き取った対面の会話を、60 言語でリアルタイムに双方向翻訳し、原文と訳文を話すそばから Notion に記録します。自分の Cloudflare に置いて、Soniox と Notion の API キーで動かします。

[![release](https://img.shields.io/github/v/release/TK-WFL/n-translator?label=release&color=2383E2)](https://github.com/TK-WFL/n-translator/releases)
[▶ 紹介動画（2分49秒）](https://github.com/TK-WFL/n-translator/releases/download/v1.0.0/N-Translator_demo.mp4)

### つくり方

コードは Claude Code と一緒に書いています。調査の仕事と同じで、確かめてから出すのが基本です。<br>
o2n では次のことをテストと CI に入れました。

- 書き込みが途中で失敗しても、同じページを二重に作らない（[#333](https://github.com/TK-WFL/o2n/pull/333)）
- README に書いたコマンドが、CLI の定義と食い違っていないか照合する（[#326](https://github.com/TK-WFL/o2n/pull/326)）
- Windows と macOS でもテストを回す（[#324](https://github.com/TK-WFL/o2n/pull/324)）

### いま取り組んでいること

- 会議 → 議事録 → 決定 → タスク → ナレッジが自然に回る、Notion AI 連携のプロジェクト運営
- Notion カスタムエージェント・Notion MCP・Claude Code を組み合わせた仕事の自動化

### よく使うもの

![Notion](https://img.shields.io/badge/Notion-000000?logo=notion&logoColor=white)
![Claude](https://img.shields.io/badge/Claude_Code-D97757?logo=claude&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Cloudflare Workers](https://img.shields.io/badge/Cloudflare_Workers-F38020?logo=cloudflareworkers&logoColor=white)
![Obsidian](https://img.shields.io/badge/Obsidian-7C3AED?logo=obsidian&logoColor=white)

### これまで

- 2026.12　o2n v0.8.2 と N-Translator v1.1.3 をリリース
- 2026.12　Notion アドベントカレンダー2026 に[記事](https://note.com/tk108_/n/n50214493793f)を公開
- 2026.10　N-Translator を公開
- 2026.07　o2n を公開
- 2026.06　Notion 公式アンバサダーに就任

### つながる

- [Workflow Lab](https://workflow-lab.notion.site/)：Notion の学習講座・逆引きガイド・無料の Discord コミュニティ
- [X @tk_researcher](https://x.com/tk_researcher)：Notion と AI の最新情報
- [note](https://note.com/tk108_)：検証記事とメンバーシップ「生成AI研究室」
