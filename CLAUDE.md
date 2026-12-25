# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Jekyll-based static website for the Grand Valley Dirt Bike Rally (GVDBR), an annual event hosted by the Motorcycle Trail Riding Association (MTRA). Deployed to GitHub Pages and served at the custom domain `https://grandvalleydirtbikerally.com/` (configured via the root `CNAME` file).

## Branching Workflow

**Before writing any code for a new feature or change**, always complete steps 1–2 first:

1. Fetch and checkout the latest `main` branch (`git fetch origin main && git checkout main && git pull origin main`)
2. Create a new branch named `minor/na/<feature_name>` where `feature_name` is a brief description joined by underscores (e.g., `minor/na/add_moderation_queue`)
3. Implement the changes on this branch
4. When ready, push the branch to the remote and open a PR against `main`

## Build Commands

```bash
# Install dependencies
bundle install

# Run local development server
bundle exec jekyll server --config _config.yml,_config_dev.yml
# Access at http://127.0.0.1:4000/
```

The site auto-regenerates on content file changes. For template/layout changes, restart the server. Changes to `_config.yml` (including front-matter `defaults:`) also need a restart.

### Verifying changes without disturbing the dev server

The developer's `jekyll serve` is usually already running on port 4000, so don't kill or reuse it. Pick the cheapest check that proves the change:

- **Content, frontmatter, sidebar text:** build to a temp dir and grep the output HTML. No browser needed.
  ```bash
  bundle exec jekyll build --config _config.yml --destination "$TMPDIR/_site"
  ```
- **Layout, CSS, header/banner:** take a headless screenshot. `_config_dev.yml` sets `url: 'http://localhost:4000'`, so CSS and images load from that host and the screenshot comes out unstyled if nothing serves it there. Override the URL and serve the build on another port:
  ```bash
  printf "url: 'http://127.0.0.1:4100'\nbaseurl: ''\n" > "$TMPDIR/url.yml"
  bundle exec jekyll build --config _config.yml,_config_dev.yml,"$TMPDIR/url.yml" --destination "$TMPDIR/_site"
  (cd "$TMPDIR/_site" && nohup python3 -m http.server 4100 >/dev/null 2>&1 &)
  google-chrome --headless --no-sandbox --disable-gpu --virtual-time-budget=4000 \
    --window-size=1300,700 --screenshot="$TMPDIR/shot.png" http://127.0.0.1:4100/<path>/
  ```
  `--virtual-time-budget` is needed so the JS banner image (backstretch) loads. Check one page per breakpoint (e.g. 800, 1300, 1700 wide); phones (<640px) hide the logo by design.
- **Production-mode build (do this before merging page/layout/content changes):** the deploy runs with `JEKYLL_ENV=production`, which turns on `_layouts/compress.html` (HTML minification). Dev builds and `jekyll serve` skip it (`compress_html.ignore.envs: [development]`), so compression bugs only show up live. Build the way the deploy does and grep the output:
  ```bash
  JEKYLL_ENV=production bundle exec jekyll build --config _config.yml --baseurl "" --destination "$TMPDIR/_prod"
  grep -c "<something that should be on the page>" "$TMPDIR/_prod/<path>/index.html"
  ```
  Output is minified to few lines, so `grep -c` counts lines, not occurrences; check for specific strings (names, headings) instead. A plain `jekyll build --config _config.yml` is *not* production mode unless `JEKYLL_ENV=production` is set.
- **Gotchas:**
  - **HTML comments in content:** `compress.html` strips comments that open with `<!-- ` and only treats one as closed at ` -->` (leading space). A multi-line comment ending in a bare `-->` on its own line makes it delete everything up to the next ` -->` further down the page (this blanked the whole sponsors page). Use `{% comment %}...{% endcomment %}` for notes/placeholders in pages and posts; single-line `<!--more-->` is fine.
  - Deleting and rebuilding the served directory leaves the server pointing at a stale path; restart it.
  - Stop a test server by PID from `ss -ltnp | grep :4100`. Don't use `pkill -f` or `ps | awk` on the command text in the same shell command; it matches the shell itself.

## Architecture

### Template Hierarchy

Layouts inherit from `compress.html` → `default.html` → specialized layouts (`page.html`, `ride.html`, `frontpage.html`, etc.). All layouts are in `_layouts/`.

### Includes Convention

Two types of includes in `_includes/`:
- **Template includes** (prefixed with `_`): structural components like `_head.html`, `_footer.html`, `_navigation.html`
- **Command includes** (no prefix, no `.html` in usage): reusable content blocks used in posts/pages, e.g., `{% include alert success="Message" %}`, `{% include gallery %}`

### Content Organization

- `_posts/rides/` - Trail ride descriptions with frontmatter for difficulty, distance, location
- `_posts/news/` - News articles
- `pages/` - Static markdown pages
- `_data/` - YAML data files for navigation, authors, social media, i18n strings

### Renaming Posts & Redirects

Post URLs come from `permalink: /:categories/:title/`, so a post's URL is its
`categories` frontmatter plus the filename slug (the leading date is stripped).
Renaming the file or editing `categories` **moves the URL and 404s any link
already shared**. Changing only the date in the filename is safe here — unlike
`mtragj`, the date is not part of the permalink.

The theme has a built-in `redirect` layout (`_layouts/redirect.html`) for this —
no plugins needed. Do **not** add `jekyll-redirect-from`.

1. Rename the post with `git mv` and update any affected frontmatter/body text.
2. Add a stub at `pages/redirects/<old-slug>.md` per old URL:
   ```yaml
   ---
   title: "<Title> (moved)"
   layout: redirect
   sitemap:
       exclude: true    # NOTE: _includes/sitemap_collection.xml checks
                        # `sitemap.exclude`, NOT the `sitemap: false` shown
                        # in the redirect layout's own header comment
   permalink: /rides/north_desert/advanced/trail-ride-old-slug/    # OLD url
   redirect_to: /rides/north_desert/advanced/trail-ride-new-slug/  # NEW url
   ---
   ```
   - This repo's `redirect.html` emits `page.redirect_to` verbatim (it does not
     prepend `site.url`/`site.baseurl`), so use **root-relative paths starting
     with `/`**. Absolute `http(s)://` URLs also work.
   - A stub is a *page*, not a post, so it never appears in `site.categories.*`
     ride listings or the search index.
   - One stub per old URL. If a post moves twice, repoint or chain the stubs so
     every previously-shared URL still resolves.
3. Verify with a production build (`bundle exec jekyll build --config _config.yml`):
   the old path's `index.html` should contain a `<meta http-equiv="refresh">` to
   the new URL, and `sitemap.xml` should not mention the old slug.

### Styling

SCSS files in `_sass/` using Foundation framework. Numbered files indicate load order (01-11). Compiled CSS output goes to `assets/css/`.

### Images for News/Ride Posts

When adding images to news or ride posts, create two sized versions:
- **Thumbnail** (~271px width): Use for the `thumb` frontmatter field
- **Title/Homepage** (1024x768): Use for both `title` and `homepage` frontmatter fields

Example frontmatter:
```yaml
image:
    thumb: my_image_271_203.jpg
    homepage: my_image_1024_768.jpg
    title: my_image_1024_768.jpg
    caption: Image description
```

Name files descriptively with dimensions: `descriptive_name_1024_768.jpg`, `descriptive_name_271_203.jpg`

## Deployment

Automatic via GitHub Actions on push to `main`. The workflow builds Jekyll with an empty baseurl (the site is served at the root of the custom domain) and deploys to GitHub Pages. The root `CNAME` file tells GitHub Pages to serve the site at `grandvalleydirtbikerally.com`.

## Work Log

Volunteer time on this site is tracked for annual reporting. When work reaches a
stopping point (a PR is opened or merged, or the user is wrapping up), use the
`log-site-work` skill if it is available. It suggests an hours estimate and must
get the user's confirmation before logging anything. Offer once per piece of work,
and skip it for quick questions. If the skill isn't available, ignore this section.
