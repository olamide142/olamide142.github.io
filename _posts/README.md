# Publishing a post

Add a Markdown file to `_posts/` using the filename format `YYYY-MM-DD-short-title.md`. Commit and push it to the branch published by GitHub Pages; the site build will render it at `/blog/short-title/` and add it to the blog index.

Start each post with YAML front matter:

```markdown
---
title: "A clear post title"
date: 2026-12-30
description: "A short summary shown in the blog index and search previews."
tags: [research, systems]
---

Write the post here in Markdown.
```

Posts are public as soon as the Pages deployment finishes. Drafts can be kept outside `_posts/` until they are ready to publish.
