# TheCodingAnalyst

Source for [TheCodingAnalyst](https://www.thecodinganalyst.com), the personal technical site and writing archive of Dennis Cai.

The site is built with Jekyll and the Minimal Mistakes theme and is hosted with GitHub Pages.

## Positioning

The site is being evolved from a blog-first site into a technical personal site centred on software engineering, business analysis, technical delivery and the improvement of complex, poorly understood systems.

The positioning source of truth is documented in [docs/positioning.md](docs/positioning.md). Future homepage, Experience, Projects, About and Writing changes should use that document to keep the site's messaging consistent.

## Content structure

- `_posts/` — technical writing
- `_pages/` — site pages and archives
- `_data/navigation.yml` — primary navigation
- `assets/` — images and other static assets
- `docs/` — repository-level design and positioning documentation

## Local development

Install dependencies and run Jekyll locally:

```bash
bundle install
bundle exec jekyll serve
```

When `_config.yml` changes, restart the local Jekyll server because configuration changes are not automatically reloaded.

## Theme

The site uses the [Minimal Mistakes](https://mmistakes.github.io/minimal-mistakes/) remote theme. Prefer small, maintainable Jekyll/SCSS customisations over replacing the site with a heavier frontend framework unless there is a clear requirement that the current stack cannot meet.
