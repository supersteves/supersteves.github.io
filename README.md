# Steve Spencer's blog

**Read it at [steve-spencer.com](https://steve-spencer.com/).**

The sources of my blog: Markdown posts and a few templates, built into a website by GitHub Pages.

## How it's built

GitHub Pages builds it on every push to `main`, with its own pipeline (the `github-pages` gem: Jekyll 3.10, kramdown, and the jekyll-feed, jekyll-seo-tag and jekyll-sitemap plugins). There is no GitHub Action and no theme.

- `_posts/`: one Markdown file per post, named `<date>-<slug>.md`; it becomes `/<year>/<month>/<day>/<slug>/`. The weekly "Made this week" posts are written there by `publish_site.py` in the what-i-built repo, never by hand.
- `_layouts/`: `default.html` (the page, with the About line, portrait and a "Friends:" line in the footer) and `post.html` (the strip with the walking figure, the dates as a kicker, the title, the series line, the top picture, then the post). The pieces they share are in `_includes/`.
- `index.html`: the home page: the "Made this week" cover with the walking figure, the latest week as the cover story, earlier weeks as cards. It reads each post's `dates`, `lead`, `also`, `thumbnail` and `excerpt`, which `publish_site.py` writes into its front matter; a week with no `thumbnail` shows the two robots instead.
- `assets/style.css`: the whole look (Newsreader throughout, a light-italic reddy-orange title, navy ink and blue links on cream paper); `assets/character/`: the walking figure, the robots and the portrait; `assets/<week>/`: each week's images.
- `markdown/` and `llms.txt`: for AI agents. Each post, and the how page, is also served as plain Markdown at its address with `.md` in place of the last slash; the page's head links to it and `llms.txt` lists them all. `publish_site.py` writes `markdown/` on every run, so never edit it by hand (after changing `how.md`, run `publish_site.py --markdown`).
- `_config.yml`: the site's title, address and plugins.

To build it locally, with the same gems GitHub uses: `bundle exec jekyll build --safe` (the site lands in `_site/`), or `bundle exec jekyll serve` to preview at http://localhost:4000.

A post with `draft: true` in its front matter shows a "DRAFT, not cleared" banner (and a Draft tag on the home page) and asks search engines not to index it. Remove the line (by re-running `publish_site.py` without `--draft`) once the week is cleared.

## Putting it online

1. On GitHub, create a new **public** repository named `supersteves.github.io`.
2. Push this repository to it: `git remote add origin git@github.com:supersteves/supersteves.github.io.git`, then `git push -u origin main`.
3. In the repository's Settings, under Pages, set the source to "Deploy from a branch", branch `main`, folder `/ (root)`. The site appears at `https://supersteves.github.io` (then `https://steve-spencer.com`, from the `CNAME` file, once DNS points there) a minute or two later.

Your own domain later: add a `CNAME` file holding the domain (e.g. `blog.example.com`), point the domain's DNS at GitHub Pages as its docs describe, and change `url` in `_config.yml` to match.

## Posts

Posts arrive only through `publish_site.py` in the private what-i-built repo, and only once a week is cleared. Drafts are never committed here.
