# Repository guidance

Read [README.md](README.md) for the site layout, local commands, external
integrations, generated assets, and deployment steps.

- Work from the repository root. Jekyll reads `docs/`. Run
  `bundle exec jekyll build --source docs` to validate changes that affect
  the site. Preview with `bundle exec jekyll serve --source docs --livereload`.
- Edit Markdown, Liquid, data, and Sass under `docs/`. Leave generated Jekyll
  output in the ignored `_site/` directory. The archive feeds and logo
  variants are checked in and have separate regeneration commands.
- Check affected rendered URLs and preserve public paths and anchors.
  Use `redirect_from` when moving a page. If a runtime feature cannot be
  exercised locally, report what you verified and what remains unverified.
