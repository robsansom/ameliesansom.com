# ameliesansom.com

Amélie's blog. It's a starting framework: the design, the layout and a few example sections and posts, ready to be made her own.

## How it works

The site uses **Jekyll**, a tool built into GitHub Pages. You write posts as plain text files, and when they're pushed to GitHub it turns them into web pages, adds the header, footer and styling, and puts them on the homepage and in the right section. There's nothing to install, and hosting is free.

| Where | What it's for |
|---|---|
| `_posts/` | One file per blog post |
| `_data/sections.yml` | The sections: their names, colours and icons |
| `_data/books.yml` | The bookshelf on the Books page |
| `about.md` | The About page |
| `index.html` | The homepage |
| `assets/images/` | Pictures |
| `assets/css/main.css` | All the styling |
| `_config.yml` | Site name, description and settings |

## Writing a post

The easy way is to ask Claude or Codex in this folder: "write a post for the Journal section about…". `AGENTS.md` tells them how this site works.

By hand, add a file to `_posts/` named like `2026-12-25-my-post.md`:

```markdown
---
title: My post
description: One line about it.
category: journal
---

Writing goes here.
```

The example posts can be deleted. "Everything a post can do" shows all the formatting options.

## Adding a book

Add it to `_data/books.yml` (the file explains each field), or ask Claude: "add Jane Eyre to my shelf as read, 5 stars". Reviews are normal posts in the Books section, and can be linked from the book with `review:`.

## Making the sections your own

Edit `_data/sections.yml` to rename or recolour sections. To add one, add an entry there and a small page file next to `journal.md`. `AGENTS.md` has the steps.

## Publishing

Commit and push to `main`. GitHub rebuilds the site in a minute or two.

## Previewing on your computer (optional)

```bash
bundle install
bundle exec jekyll serve
```

Open http://localhost:4000.

## One-time setup

**GitHub:** in the repo, go to Settings → Pages, set Source to "Deploy from a branch", choose `main` and `/ (root)`, set the custom domain to `ameliesansom.com`, and turn on "Enforce HTTPS" once it's available.

**Easily (DNS):** delete any existing A or AAAA records for the root domain and any `www` record, then add:

| Type | Host | Value |
|---|---|---|
| A | @ | 185.199.108.153 |
| A | @ | 185.199.109.153 |
| A | @ | 185.199.110.153 |
| A | @ | 185.199.111.153 |
| AAAA | @ | 2606:50c0:8000::153 |
| AAAA | @ | 2606:50c0:8001::153 |
| AAAA | @ | 2606:50c0:8002::153 |
| AAAA | @ | 2606:50c0:8003::153 |
| CNAME | www | robsansom.github.io |

DNS changes can take a few hours to reach everyone.

## Search engines

`allow_search_engines: false` in `_config.yml` asks Google and others not to list the site. Change it to `true` if Amélie wants people to be able to find it by searching.
