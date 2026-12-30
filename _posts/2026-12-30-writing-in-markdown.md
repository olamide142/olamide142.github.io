---
title: "Writing a blog post in Markdown"
date: 2026-12-30
description: "A short example showing how a Markdown file becomes a published post on this site."
tags: [notes, website]
---

This is a sample post. Each blog entry is a plain text file, so I can write it in any editor and keep its history alongside the website code.

## A small example

Markdown makes it easy to add structure:

- Use headings to organize longer writing.
- Use **bold** or *italics* when it helps.
- Add links with `[link text](https://example.com)`.

When this file is committed and pushed with the site, it appears on the [blog index]({{ '/blog/' | relative_url }}). Its filename sets the date and URL; the front matter at the top supplies the title, date, summary, and tags.
