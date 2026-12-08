# Working on Amélie's site

This is Amélie's personal blog at https://ameliesansom.com. It's a Jekyll site hosted on GitHub Pages: pushing to `main` publishes it, and GitHub builds it automatically.

The styling follows robsansom.com: Instrument Sans, a `#f7f7f7` background, soft gradient hero panels, lavender label pills and black rounded buttons. Keep new pages in that style and reuse the classes in `assets/css/main.css` instead of adding one-off styles.

## Writing a post

Create `_posts/YYYY-MM-DD-short-title.md`:

```markdown
---
title: The post title
description: One sentence shown under the title and on the post's card.
category: journal          # must match a `key` in _data/sections.yml
image: /assets/images/x.jpg   # optional cover picture
---

The post, written in Markdown.
```

- The date in the file name must be today or earlier. Jekyll hides posts dated in the future.
- Put pictures in `assets/images/` and use web-friendly sizes (under about 500 KB each).
- Write in Amélie's voice and keep her words. Fix spelling only if she asks.

## The bookshelf

The Books page (`books.html`) shows a bookshelf built from `_data/books.yml`. To add a book, add an entry:

```yaml
- title: Jane Eyre
  author: Charlotte Brontë
  status: read          # reading | read | want
  year: 2026            # year finished, for read books
  rating: 5             # optional, 1 to 5
  note: One short line  # optional
  review: /posts/jane-eyre/   # optional, links to a post about it
```

A review or longer thoughts on a book is a normal post with `category: books`. Link it from the shelf with `review:`. A book with `status: reading` also shows in a "Reading now" card on the homepage.

## Adding, renaming or removing a section

1. Edit `_data/sections.yml`. The menu, homepage cards, footer and post labels all come from this file.
2. For a new section, add a page file in the root, such as `music.md`:
   ```
   ---
   layout: section
   section: music
   title: Music
   ---
   ```
   The `section` must match the `key` in `sections.yml`, and the `url` there must match the file name (`/music/`).
3. When removing a section, also delete its page file and move or delete its posts.

Icons available for a section: pen, star, spark, book, bulb, sun, flask, hanger, temple, heart, camera (defined in `_includes/icon.html`).

## Privacy

Amélie is a teenager. Never add her surname to page content, her school, where she lives, club names or when she's somewhere regularly, photos that show any of those, or contact details. If a post includes any of that, point it out before publishing.

`allow_search_engines` in `_config.yml` is `false`, which asks search engines not to list the site. Only change it if Amélie or her parents ask.

## Previewing locally

```
bundle install
bundle exec jekyll serve
```

Then open http://localhost:4000.
