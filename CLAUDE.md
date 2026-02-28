# CLAUDE.md — AI Assistant Guide for masimplo's blog

This file provides context for AI assistants working in this repository.

## Project Overview

This is a personal Jekyll-based static blog named **"masimplo's blog"**, built on the [Chalk](https://github.com/nielsenramon/chalk) theme. The blog covers technical topics including DevOps, Node.js, Docker, mobile development (.NET/Ionic), and web technologies.

- **Author**: masimplo (M. Asimakopoulos)
- **Framework**: Jekyll 3.3.0
- **Ruby version**: 2.3.1 (see `.ruby-version`)
- **Deployment**: GitHub Pages via CircleCI

---

## Repository Structure

```
blog/
├── _assets/                  # Source assets (processed by jekyll-assets)
│   ├── bower/                # Bower-managed JS dependencies (gitignored)
│   ├── fonts/                # Custom fonts
│   ├── images/               # Blog images
│   ├── javascripts/          # JS source files
│   │   ├── application.js    # Main application JS
│   │   └── vendor.js         # Vendor bundle entry point
│   └── stylesheets/          # SCSS source files
│       ├── light.scss        # Light theme entry point
│       ├── dark.scss         # Dark theme entry point
│       ├── _variables.scss   # Design tokens (colors, typography, grid)
│       ├── _mixins.scss      # Reusable SCSS mixins
│       ├── _base.scss        # Base/reset styles
│       ├── layouts/          # Layout partials (_grid.scss, _footer.scss)
│       └── modules/          # Component-level styles
├── _includes/                # Liquid HTML partials
│   ├── head.html             # <head> with OpenGraph/Twitter Card meta
│   ├── navigation.html       # Header with social links
│   ├── footer.html           # Footer
│   ├── javascripts.html      # Script tags + analytics
│   └── image.html            # Image helper with lightbox support
├── _layouts/                 # Page layout templates
│   ├── default.html          # Base wrapper layout
│   ├── post.html             # Blog post template (includes Disqus)
│   └── articles_by_tag.html  # Tag archive page
├── _my_tags/                 # Custom tag collection (one file per tag)
├── _posts/                   # Blog posts in Markdown
├── bin/
│   ├── setup                 # Initial setup script
│   └── automated             # CI/CD deployment script for GitHub Pages
├── _config.yml               # Jekyll configuration
├── Gemfile                   # Ruby gem dependencies
├── bower.json                # Frontend JS dependencies
├── circle.yml                # CircleCI build + deploy configuration
├── index.html                # Homepage (lists paginated posts)
├── about.html                # About page
├── feed.xml                  # RSS feed template
├── 404.html                  # Custom 404 page
└── robots.txt                # SEO robots rules
```

---

## Development Setup

### Prerequisites
- Ruby 2.3.1 (use `rbenv` or `rvm`)
- Node.js + npm (for Bower)
- Bundler gem

### Initial Setup

Run once after cloning:

```bash
./bin/setup
```

This script:
1. Installs Bundler: `gem install bundler`
2. Installs Ruby gems: `bundle install`
3. Installs Bower globally if needed: `npm install -g bower`
4. Installs frontend dependencies: `bower install`

### Local Development

Start the Jekyll dev server with live reload:

```bash
bundle exec jekyll serve
```

The site is available at `http://localhost:4000`.

### Build

Build the static site into `_site/`:

```bash
bundle exec jekyll build
```

---

## Key Configuration

### `_config.yml` — Jekyll Settings

| Setting | Current Value | Notes |
|---|---|---|
| `name` | `masimplo's blog` | Site title |
| `blog_theme` | `light` | Options: `light` or `dark` |
| `paginate` | `25` | Posts per page |
| `permalink` | `posts/:slug` | URL structure |
| `ga_analytics` | `UA-28844594-2` | Google Analytics tracking ID |
| `rss_enabled` | `true` | RSS feed toggle |
| `discus_identifier` | *(empty)* | Disqus comment thread ID |

**Social links** are configured under the `social:` key. Currently set: `github`, `linkedin`, `twitter`, `email`.

**Asset pipeline** compresses CSS and JS in production (`assets.compress.css: true`, `assets.compress.js: true`).

### `bower.json` — Frontend Dependencies

| Package | Version |
|---|---|
| jquery | ~3.1.1 |
| fluidbox | ~2.0.4 (image lightbox) |
| scrollreveal | ~3.3.2 (scroll animations) |

---

## Writing Blog Posts

Posts live in `_posts/` and follow Jekyll's standard naming convention:

```
YYYY-MM-DD-url-friendly-title.markdown
```

### Required Front Matter

```yaml
---
layout: post
title: "Post Title Here"
description: "A brief description used in meta tags and post listings."
date: '2016-11-13 10:15:04'
---
```

### Optional Front Matter

```yaml
---
layout: post
title: "Post Title"
description: "..."
date: '2016-11-13 10:15:04'
tags:
  - nodejs
  - devops
image: /assets/images/my-post-image.jpg
---
```

### Tags

Tags must have a corresponding file in `_my_tags/`. Existing tags:

- `applications`, `design`, `devops`, `docker`, `dotnet`, `jekyll`, `mobile`, `nodejs`, `online-shopping`, `web`

To add a new tag, create `_my_tags/<tagname>.md`:

```yaml
---
slug: tagname
name: Tag Display Name
---
```

---

## Styling Conventions

### SCSS Architecture

Styles use a modular SCSS structure. All partials are prefixed with `_` and imported into the theme entry points (`light.scss` / `dark.scss`).

**Design tokens** are defined in `_assets/stylesheets/_variables.scss`:

```scss
// Typography
$sans-serif: "Lato", Helvetica, Arial, sans-serif;
$serif: "Cormorant Garamond", Courier, serif;
$base-font-size: 16px;
$base-line-height: 1.8;

// Brand colors
$brand-primary: #3449ed;
$brand-success: #1fbf92;
$brand-danger:  #e74b3c;
$brand-warning: #f1c90b;

// Layout
$max-width: 650px;
$columns: 12;
$gutter: 20px;
```

**CSS formatting rules** are defined in `_assets/stylesheets/.csscomb.json`:
- 2-space indentation
- Double quotes
- Strict property ordering (layout → flex → sizing → text → animation)

**SCSS linting rules** are in `_assets/stylesheets/.scss-lint.yml`.

### Theme Variants

The blog supports light and dark themes. Set `blog_theme: light` or `blog_theme: dark` in `_config.yml`. Both themes have their own entry-point SCSS files and syntax highlight partials.

---

## Testing & Validation

CI runs HTML validation on the built site using `html-proofer`:

```bash
bundle exec jekyll build
bundle exec htmlproofer ./_site \
  --only-4xx \
  --allow-hash-href \
  --assume-extension \
  --check-opengraph \
  --url-ignore "feed.xml"
```

This checks for:
- Broken links (4xx HTTP errors)
- Missing OpenGraph meta tags
- Valid hash anchors
- All internal links resolve correctly

**There are no unit tests.** Testing focuses on build success and HTML validity.

---

## CI/CD Pipeline

### CircleCI (`circle.yml`)

| Phase | Command |
|---|---|
| Dependencies | `./bin/setup` |
| Build | `bundle exec jekyll build` |
| Test | `bundle exec htmlproofer ./_site ...` |
| Deploy (master only) | `./bin/automated` |

### Deployment Script (`bin/automated`)

Deploys to the `gh-pages` branch for GitHub Pages hosting:

1. Creates a fresh `gh-pages` branch
2. Installs Bower dependencies
3. Builds the Jekyll site
4. Moves `_site/*` to the repository root
5. Commits and **force-pushes** to `gh-pages`
6. Returns to the previous branch

**Warning**: The deployment script uses `git push -f` and destructively cleans the working directory. Never run `./bin/automated` locally on a branch with uncommitted work.

---

## Ignored/Generated Files

The following are not committed to the repository:

| Path | Reason |
|---|---|
| `_site/` | Jekyll build output |
| `_assets/bower/` | Bower-managed dependencies |
| `.asset-cache/` | Jekyll asset pipeline cache |
| `.sass-cache/` | SCSS compilation cache |
| `.jekyll-metadata` | Jekyll incremental build metadata |
| `*.DS_Store` | macOS metadata |

---

## Common Tasks for AI Assistants

### Add a New Blog Post
1. Create `_posts/YYYY-MM-DD-slug.markdown` with required front matter.
2. If using new tags, create the corresponding `_my_tags/<tag>.md` file.
3. Reference images from `_assets/images/` using the Jekyll `image` helper.

### Change the Theme
Edit `blog_theme` in `_config.yml` to `light` or `dark`.

### Add a New Social Link
Add the appropriate key under `social:` in `_config.yml`. The `navigation.html` include renders social links dynamically.

### Modify Styles
- Edit variables in `_assets/stylesheets/_variables.scss` for global design tokens.
- Edit module files under `_assets/stylesheets/modules/` for component-specific styles.
- Both `light.scss` and `dark.scss` may need updates for theme-specific changes.

### Validate the Build Locally
```bash
bundle exec jekyll build && \
bundle exec htmlproofer ./_site --only-4xx --allow-hash-href --assume-extension --check-opengraph --url-ignore "feed.xml"
```

---

## Important Notes

- **Do not modify `Gemfile.lock`** directly — use `bundle update <gem>` to update dependencies.
- **Do not run `./bin/automated`** outside of CI — it destructively modifies the working directory.
- **Bower dependencies** in `_assets/bower/` are gitignored and must be installed via `bower install` before building.
- The `vendor/` directory is excluded from Jekyll builds (see `exclude:` in `_config.yml`).
- Posts with future dates will not be rendered in production builds unless `future: true` is set in `_config.yml`.
