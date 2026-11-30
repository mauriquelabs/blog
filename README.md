# Maurique Labs Blog

A markdown-first content vault for ideas, drafts, and published posts.

This is **not** a site generator or CMS — just a calm place to write. A future blog site can pull from here later.

## Layout

| Folder | Purpose |
|--------|---------|
| `ideas/` | Fleeting notes and sparks — capture fast, no polish required |
| `drafts/` | In-progress pieces you’re shaping |
| `published/` | Ready or shipped posts |

## How to add something

1. **Spark of an idea?** Drop a short markdown file in `ideas/` (any name is fine).
2. **Working on a piece?** Move or create it in `drafts/`.
3. **Ready to ship?** Move it to `published/` and set `status: published`.

That’s it. No build step, no deploy dance.

## Frontmatter (optional, keep light)

```yaml
---
title: Your title
status: idea | draft | published
date: YYYY-MM-DD
tags: [optional, tags]
---
```

Only use what helps you. A bare `.md` file with no frontmatter is perfectly fine for ideas.

## Conventions

- Prefer one idea or post per file.
- Filenames: kebab-case when you can (`my-topic.md`); date prefixes optional (`2026-11-30-my-topic.md`).
- When promoting `ideas/` → `drafts/` → `published/`, update `status` if you use frontmatter.
- Keep tooling out of this repo unless it clearly reduces friction.

## Writing skill (Agents & Automations)

House writing guidance lives in `.cursor/skills/write-blog-post/`.

- In Agent chat, invoke with `/write-blog-post` or ask to turn an idea into a publish-ready post.
- Cloud Agents and Automations that use this repo load the skill automatically from `.cursor/skills/` (personal skill sync is not enough for Automations).
- Voice and structure details: `.cursor/skills/write-blog-post/references/voice-and-style.md`.
