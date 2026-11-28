# Aayan Behura: personal website

A Jekyll site built on the [Minimal Light theme](https://github.com/yaoyao-liu/minimal-light) by Yaoyao Liu (CC0-1.0), loaded as a remote theme. See SOURCES.md.

**Why this theme:** academic, typography-first, Markdown content, a YAML data folder, automatic dark mode, and a CC0 license. This is the only template I examined in depth.

**What's here:** `_config.yml` (name, links, SEO), `index.md` (all content), `_data/gallery.yml` (photos), `assets/css/style.scss` (gallery styles), plus docs. Theme files are pulled from upstream at build time.

## Run locally
```
bundle install
bundle exec jekyll serve   # http://localhost:4000
```

## Update content
Edit `index.md`. Each item lives in exactly one section. To add photos, copy images into `assets/img/gallery/` and add entries to `_data/gallery.yml`; the Gallery section appears automatically. Add links (GitHub, LinkedIn, Scholar) as `github_link`, `linkedin`, `google_scholar` in `_config.yml`.

## Deploy
Create a repo named `<username>.github.io`, push, and enable Pages (Settings, Pages, deploy from branch). Set `url`/`canonical` in `_config.yml` if using a custom domain.

## Theme settings
`auto_dark_mode` (follows the visitor's system setting), `font` ("Serif" or "Sans Serif"), `enable_footnote`. Replace `assets/img/avatar.png` and the favicons with real images.
