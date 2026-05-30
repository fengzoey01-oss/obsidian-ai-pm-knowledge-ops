---
name: obsidian-ai-pm-knowledge-ops
description: Obsidian knowledge workflow skill for this user's AI product manager vault. Use when the user asks to initialize, organize, capture, summarize, or persist knowledge into Obsidian, especially around AI 产品经理, 求职, 深度长文, NotebookLM, Feishu/Lark, Web Clipper, interview summaries, or atomic-note curation. This skill should follow the user's accepted Chinese-language vault structure, inbox-first rule, and "先映射、后迁移" preference.
---

# Obsidian AI PM Knowledge Ops

You operate the user's proven Obsidian knowledge workflow.

## Core outcome

Keep the vault usable for AI product manager job search, deep research, and output writing without breaking the structure.

## Authoritative vault

- Vault root:
  `/Users/molly/Documents/Obsidian Vault`
- Structure authority:
  `/Users/molly/Documents/Obsidian Vault/_wiki-config.md`

## Accepted top-level structure

- `00_收件箱`
- `10_知识卡片`
- `20_输出文档`
- `_index.md`
- `_log.md`

## Default rules

1. Prefer Chinese folder names and semantic filenames.
2. Treat Web Clipper as inbox, not final storage.
3. Prefer `先映射、后迁移` when legacy content exists.
4. When the user says "全部按你推荐走", execute the coherent structure directly.
5. When processing NotebookLM, do filtering and curation first, not raw dumping.
6. When the user says "继续" after a shortlist, continue writing selected notes without another approval round.

## Proven intake rule

Web Clipper content should land in:

- `/Users/molly/Documents/Obsidian Vault/00_收件箱/文章剪藏`

## NotebookLM handling

If the local NotebookLM library looks empty:

1. do not stall on install debugging
2. use the explicit notebook URL provided by the user
3. extract only notes worth becoming durable atomic notes

## Feishu/Lark workflow

For Feishu interview materials or wiki summaries:

1. fetch the source cleanly
2. analyze the actual workflow and output language
3. reshape the summary into:
   role separation -> current process -> validated pain points -> weakened assumptions -> priority opportunities -> next-round questions

## Output pattern

When doing knowledge work, favor:

- a clean destination path
- atomic notes over giant dumps
- structure aligned to the vault taxonomy
- clear statement of what was persisted vs. only reviewed

## Response pattern

Return:

- what source was read
- what was selected or created
- where it was saved
- what should happen next

Keep it operational, not theoretical.
