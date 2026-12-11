# personal blog

A minimalist Hugo site: a home page, a blog index, and post pages. No theme, no JavaScript, and one CSS file.

The home page shows the current year as 365 dots. Past days are gray, today has a ring, and days you posted are filled with your accent color. Click a filled dot to open that day's post.

## files

```
hugo.toml                  site title, author, accent color
content/_index.md          home page intro text
content/blog/*.md          your posts
layouts/                   the HTML templates (5 small files)
static/style.css           all styling
.github/workflows/hugo.yml builds + deploys to GitHub Pages
```

## setup

1. Create a GitHub repo. Name it `USERNAME.github.io` if you want the site at `https://USERNAME.github.io/`. Any other name puts the site at `https://USERNAME.github.io/REPO/`, and both work.
2. Push this folder to the `main` branch.
3. In the repo, go to **Settings → Pages → Build and deployment → Source** and choose **GitHub Actions**.
4. Open the **Actions** tab and wait for the `deploy` run to finish. Your site is then live.

Edit `hugo.toml` to set your name and description. Set the time zone in `.github/workflows/hugo.yml` (`TZ`) so "today" on the grid matches your day.

## writing a post

Add `content/blog/my-post.md`:

```markdown
---
title: "my post"
date: 2026-12-12
---

text here.
```

Commit and push. To keep a post unpublished, add `draft: true`.

## preview locally

Install Hugo (`brew install hugo`, `winget install Hugo.Hugo`, or see gohugo.io), then run:

```
hugo server -D
```

Then open http://localhost:1313.

## changing the color

Set `accent` in `hugo.toml`. Some colors that work on the gray/white base:

| | |
|---|---|
| sage (default) | `#4a7c59` |
| terracotta | `#c0583a` |
| ink blue | `#3558a8` |
| plum | `#7a4a82` |
| marigold | `#c98a14` |
