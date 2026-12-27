# Code & Context

The source of [Code & Context](https://lab.frankbria.com/), Frank Bria's blog on AI-assisted development,
proof over review, and building production-ready systems. It's a Jekyll 4 site using the
[Chirpy](https://github.com/cotes2020/jekyll-theme-chirpy) theme (`jekyll-theme-chirpy` ~> 7.0), plus the
feed, SEO, sitemap, paginate and archives plugins.

## Layout

| Path | What it holds |
|---|---|
| `_posts/` | Posts, named `YYYY-MM-DD-title.md` |
| `_tabs/` | The About, Archives, Categories and Tags pages |
| `_config.yml` | Site settings: title, tagline, `url`, an empty `baseurl`, timezone `America/New_York`, author and social links |
| `index.html` | The home page (the theme's layout) |
| `Gemfile` | Jekyll, the theme, the plugins and `html-proofer`. `Gemfile.lock` is git-ignored, so versions resolve on each install |

## Run it locally

Needs Ruby 3.2 (the version CI uses), Bundler, and the Ruby headers to build native gems
(`sudo apt-get install ruby-dev` on Debian/Ubuntu).

```bash
bundle install
bundle exec jekyll serve     # http://localhost:4000/
```

## Write a post

Add a file to `_posts/` named `YYYY-MM-DD-title.md` with front matter like this:

```yaml
---
layout: post
title: "Your Post Title"
date: YYYY-MM-DD HH:MM:SS -0500
categories: [Category1, Category2]
tags: [tag1, tag2]
description: "One-line summary for search results and link previews"
toc: true
---
```

## Build and deploy

[`.github/workflows/pages-deploy.yml`](.github/workflows/pages-deploy.yml) builds the site with
`JEKYLL_ENV=production` and runs `htmlproofer` on it. The proofer step ends in `|| true`, so broken links
are reported in the log but never fail the build.

- **Pull requests:** build only.
- **Pushes to `main`:** build, then **deploy to GitHub Pages**. Merging a pull request is a push to `main`,
  so it publishes the site. A push that changes only `README.md` or `.gitignore` doesn't run the workflow.
- **Manual:** the workflow can also be run from the Actions tab (`workflow_dispatch`). The deploy job
  runs only for `main`.

The repository's Pages source must be set to GitHub Actions (Settings → Pages). The custom domain is set
there too; there's no `CNAME` file in the repo.

Pull requests that change something other than Markdown files or `.gitignore` are also reviewed by the
[glm-review](https://github.com/frankbria/glm-review) workflow (`.github/workflows/glm-review.yml`), so a
post-only pull request isn't.

## License

No license file. The posts are © Frank Bria. The Chirpy theme is
[MIT-licensed](https://github.com/cotes2020/jekyll-theme-chirpy/).
