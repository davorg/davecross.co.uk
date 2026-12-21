# davecross.co.uk

This repository contains [Dave Cross's business website](https://davecross.co.uk/).
Jekyll renders Markdown and Liquid under `docs/` using
[Minimal Improvements](https://github.com/davorg/minimal-improvements), Dave's
fork of Minimal Mistakes. GitHub Pages serves the generated site. Recent Writing
and the contact form call external services from the browser.

## Build and preview

From the repository root, use the Ruby version in [`.ruby-version`](.ruby-version)
and the Bundler version listed under `BUNDLED WITH` in [`Gemfile.lock`](Gemfile.lock).

```sh
bundle install
bundle exec jekyll build --source docs
bundle exec jekyll serve --source docs --livereload
```

The build writes to the repository-root `_site/` directory. Preview at
`http://localhost:4000/`. Restart the preview server after changing
`docs/_config.yml`. The build downloads the Minimal Improvements release
pinned in `remote_theme` from GitHub.
If the build stops at `Remote Theme`, check access to `codeload.github.com`.
To upgrade the theme, update the release tag in `remote_theme` and preview the
shared layouts. Dart Sass may emit deprecation warnings from the imports and
theme code on a successful local build.

When changing Ruby dependencies, update [`Gemfile`](Gemfile) and commit the
corresponding lockfile changes. GitHub Pages uses its hosted Jekyll environment,
so check the deployment as well as the local build after changing plugins or
theme configuration.

## Find and edit content

| Area | Source and related files |
| --- | --- |
| Home, projects, services, elsewhere | [`docs/index.md`](docs/index.md), [`docs/projects/index.md`](docs/projects/index.md), [`docs/services/index.md`](docs/services/index.md), [`docs/elsewhere/index.md`](docs/elsewhere/index.md) |
| Books | [`docs/books/index.md`](docs/books/index.md) uses the [purchase button include](docs/_includes/buy_book.html) and the [Amazon enhancement script include](docs/_includes/amazon-store.html). Covers use `cdn.davecross.co.uk`. |
| Contact | [`docs/contact/index.md`](docs/contact/index.md) contains the form and submission JavaScript. Successful AJAX submissions show an inline confirmation. [`/contact/thanks/`](docs/contact/thanks/index.md) is a separate page. |
| Contact card and QR code | [`docs/me/index.md`](docs/me/index.md) links to [`docs/contact.vcf`](docs/contact.vcf) and uses [`docs/img/me-qr.svg`](docs/img/me-qr.svg). The QR dialog opens from the button, `?qr`, or `#qr`. |
| CV | [`docs/cv/index.md`](docs/cv/index.md) describes availability. [`docs/cv/data/`](docs/cv/data) contains the download page and the published HTML, PDF, ODT, DOC, and DOCX files. Update the relevant formats together when replacing the CV. |
| The Wrong Dave | [`docs/wrong-dave/index.md`](docs/wrong-dave/index.md) renders [`docs/_data/daves.yml`](docs/_data/daves.yml). Entries use `name`, `description`, and optional `keywords` and `url`. |
| 2020 Vision archive | [`docs/2020-vision/index.md`](docs/2020-vision/index.md) supplies the content for the checked-in Atom and RSS feeds. See [Regenerate feeds and logos](#regenerate-feeds-and-logos). |

For a new page, create `docs/<section>/index.md` with YAML front matter and a
`title`, followed by the Markdown body. It will be available at
`/<section>/` and inherits the theme's `single` layout from
[`docs/_config.yml`](docs/_config.yml). Add a header item to
[`docs/_data/navigation.yml`](docs/_data/navigation.yml) under `main` when the
page belongs in the navigation. Maintain [`docs/sitemap.xml`](docs/sitemap.xml)
by hand for URLs listed there. When moving a public page, put the old path in
the new page's `redirect_from` front matter and check the old URL after the build.
[`docs/404.md`](docs/404.md) renders as `/404.html`.

Site configuration, including metadata, default images, analytics and footer
links, lives in [`docs/_config.yml`](docs/_config.yml).
[`docs/_includes/`](docs/_includes) holds shared Liquid fragments.
[`footer/custom.html`](docs/_includes/footer/custom.html) adds the newsletter
signup. The theme renders the legal notice from `footer.notice` in
`docs/_config.yml`.
The theme is pinned to v1.0.0 and owns the main stylesheet. Site-wide rules live
in [`docs/_sass/minimal-improvements/_custom.scss`](docs/_sass/minimal-improvements/_custom.scss),
loaded after the selected skin and theme styles. Jekyll compiles the result to
`/assets/css/main.css`. Place published site images under [`docs/img/`](docs/img).

## Browser integrations

| Integration | What to check |
| --- | --- |
| Recent Writing | The homepage fetches `https://data.davorg.dev/feeds.json` in the browser. It expects an array with `title`, `link`, `source_name`, and `source_url` on each item. Check the browser's network panel for errors and CORS when the list fails to load. |
| Contact | The form posts directly to Formspree. Check rendering and field validation locally. Use a mocked response for success and error checks to avoid sending a real message. |
| Books | The Amazon button uses an ASIN and gets its destination from the CDN-hosted Amazon Store script. Leanpub and Gumroad buttons use direct links. Check cover images and the rendered destinations in a browser. |
| Newsletter | The navigation link is configured in `navigation.yml`. The homepage and footer use [`newsletter-signup.html`](docs/_includes/newsletter-signup.html) with distinct UTM campaigns. The footer hook skips the signup on pages with the `newsletter-prominent-page` class. Check all three placements if the destination changes. |
| Analytics | The theme reads `analytics.provider` and `analytics.google.tracking_id` from `docs/_config.yml`. When changing tracking, build with `JEKYLL_ENV=production bundle exec jekyll build --source docs` and inspect the generated HTML. |

## Regenerate feeds and logos

These scripts run on demand. GitHub Pages publishes the checked-in archive
feeds as static files. Run the following from the repository root after
changing feed content. The Perl script requires `XML::Feed`, `Text::Markdown`,
`DateTime::Format::Strptime`, and `DateTime` from CPAN.

```sh
perl bin/makefeed
perl bin/makefeed docs/2020-vision/index.md rss
```

[`bin/makefeed`](bin/makefeed) writes `feed.atom` by default and `feed.rss`
when given `rss`, both under `docs/2020-vision/`. It derives entries,
publication dates, and URL fragments from level-two and level-three headings.
Preserve existing heading anchors when editing the archive and check that feed
entry links still resolve. Review and commit both feed files after regeneration.

[`bin/mklogos`](bin/mklogos) uses Bash and `rsvg-convert` from librsvg to
regenerate the transparent and white PNG variants from
[`logos/davecross-consult.svg`](logos/davecross-consult.svg).

```sh
bin/mklogos
```

The script writes sizes 200, 400, 800, and 1400 at 1× and 2× under `logos/`.
The unsuffixed PNGs are maintained separately. The `logos/` directory is
outside the published site.

## Validate and deploy

1. Run the Jekyll build and check the affected URLs in the local preview.
   For shared includes, check the homepage and an interior page. Check any
   changed links, redirects, or downloads against the rendered site.
2. Push or merge the change to `master` when it is ready to publish.
   GitHub Pages is configured to deploy from `master` → `/docs` using its
   built-in build. There is no repository-owned deployment workflow.
3. Check the Pages deployment in the repository's Actions tab, then open the
   affected URLs on [davecross.co.uk](https://davecross.co.uk/). If the build
   fails, inspect the build log and confirm the configured source in
   **Settings → Pages**. [`docs/CNAME`](docs/CNAME) records the custom domain.

The repository has no automated test suite or lint workflow. A successful
Jekyll build verifies rendering and asset generation. Use the preview and
browser checks above to verify runtime behavior.
