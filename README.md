# pulseaiclub.github.io

Source for the [PulseAI Club](https://pulseaiclub.github.io/) organization
site — currently the documentation site for
[phi](https://github.com/pulseaiclub/phi), a minimal terminal coding agent
harness in Go.

Built with **Jekyll** and rendered by GitHub Pages from the `main` branch
(no build step, no Actions needed — edit Markdown, push, done).

## Structure

```
├── index.md            # landing page
├── blog.md             # blog index (/blog/)
├── _posts/             # blog posts (YYYY-MM-DD-slug.md)
├── _docs/              # documentation pages (Markdown + YAML frontmatter)
├── _layouts/           # page layouts (home, docs, blog, post, default)
├── _includes/          # header, sidebar, footer, prev/next nav
└── assets/
    ├── css/main.scss   # full design system (two themes, dark default)
    ├── js/main.js      # theme toggle, TOC, copy buttons, mobile nav
    ├── fonts/          # self-hosted IBM Plex Sans / Mono (Latin)
    └── img/            # screenshots + logo copied from the phi repo
```

## Writing docs

Each page in `_docs/` starts with frontmatter:

```yaml
---
title: Getting started
description: One-line summary shown under the heading.
group: Get started        # sidebar group (see doc_groups in _config.yml)
order: 1                  # position inside the group
---
```

Everything else is plain Markdown (GFM). Code fences get syntax highlighting
and a copy button automatically. `> ... {: .note }` renders a callout box.

This site is the documentation home. The [phi README](https://github.com/pulseaiclub/phi)
stays short on purpose — logo, badges, install, and a link per page — so
user-facing detail belongs in `_docs/*.md` here, not in the README. When a
change alters behavior, update the page that covers it.

Most screenshots in `assets/img/` are copies of `phi/assets/` — refresh them
when the UI changes. The performance charts (`perf-*.png`) are the exception:
the site is their only home, so replace them here when new numbers land.

## Writing blog posts

Add a file under `_posts/` named `YYYY-MM-DD-slug.md`:

```yaml
---
title: Hello from phi
description: One-line summary on the blog index.
author: PulseAI Club
---
```

Posts appear at `/blog/` and individually under `/blog/YYYY/MM/DD/slug/`.

## Local development

```sh
gem install jekyll -v 3.9
gem install jekyll-sitemap
jekyll serve            # http://localhost:4000
```

The build runs the same Jekyll 3.9 line that GitHub Pages uses for branch
deploys, so what you see locally is what ships.
