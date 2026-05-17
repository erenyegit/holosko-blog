# holosko.blog

Source for [holosko-blog.vercel.app](https://holosko-blog.vercel.app/) — engineering writeups on distributed systems, consensus protocols, and the Commonware ecosystem.

Built with [Astro](https://astro.build) and Tailwind. Deployed on Vercel.

## Local development

```bash
npm install
npm run dev    # → http://localhost:4321
```

## Layout

- `src/content/post/` — long-form writeups
- `src/content/note/` — short notes
- `src/pages/` — top-level pages (index, about, posts, notes, tags)
- `public/blog-images/` — images referenced from posts
- `src/site.config.ts` — site metadata, menu, code-block themes

## Authoring a post

Drop a Markdown file into `src/content/post/` with this frontmatter:

```yaml
---
title: "Your title"
description: "One-line summary used in metadata and previews."
publishDate: "16 May 2026"
tags: ["consensus", "rust"]
pinned: false
---
```

Then `git push` — Vercel auto-deploys on `main`.
