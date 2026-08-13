The site is built with Quarto and deployed via two separate GitHub Actions pipelines that serve different purposes. Additionally, there is a weekly link-checker.

## Production: GitHub Pages

`.github/workflows/gh-pages.yml` is the pipeline that actually serves **analytics.cal-adapt.org**.

- Triggers on push to `main` (and manual `workflow_dispatch`).
- Installs Quarto (pinned version, see [Keeping the Quarto version in sync](#keeping-the-quarto-version-in-sync) below), TinyTeX, extra LaTeX packages, Arial (`msttcorefonts`), and `chrome-headless-shell` — all needed for PDF and Mermaid rendering.
- Runs `quarto render` (full site: HTML + PDF), then publishes via `actions/upload-pages-artifact` + `actions/deploy-pages`.

**Custom domain**: this uses GitHub's Actions-based Pages deploy, *not* the classic branch-based source — which means **no `CNAME` file is needed in the repo**. The domain is controlled entirely outside the codebase:
1. Repo **Settings → Pages → Custom domain**, set to `analytics.cal-adapt.org`.
2. A DNS **CNAME record** for `analytics.cal-adapt.org` pointing at `cal-adapt.github.io.`.

If the domain ever needs to move, only those two things change — no repo files.

## PR previews: Netlify

`.github/workflows/deploy.yml` (+ `netlify.toml` + `netlify-build.sh`) is **not** production — it exists to give every PR a live preview link and a place to sanity-check that links work in a real deployed build, separate from the [Check Links](#weekly-link-check) workflow below.

- Triggers on push to `main` **and** on every `pull_request`.
- For PRs specifically, it renders HTML only (`quarto render --to html`) — skips the slow PDF/TinyTeX/font setup — so previews build fast.
- Deploys via `nwtgck/actions-netlify`, which posts the preview URL as a PR comment (`enable-pull-request-comment: true`).
- Netlify's own build (`netlify-build.sh`) doesn't use the `quarto-dev/quarto-actions` setup step — it downloads the Quarto CLI tarball directly and only installs the full PDF toolchain (TinyTeX, Chrome) when `$CONTEXT = production` (i.e. Netlify's own production-branch build of `main`, which is separate from and not what serves the live domain — that's still GitHub Pages).

## Keeping the Quarto version in sync

The Quarto version is currently pinned to **1.9.37** in three separate places, and all three need to be bumped together or renders can silently drift between prod, previews, and the wiki's understanding of "how the site builds":
- `.github/workflows/gh-pages.yml`
- `.github/workflows/deploy.yml`
- `netlify-build.sh` (`QUARTO_VERSION` variable)

## Weekly link check

`.github/workflows/check-links.yml` runs on push to `main` and on a **Monday 8am cron**. It renders the site to HTML only, then runs `lychee` over every generated page.

- Excludes `localhost`, `analytics.cal-adapt.org` itself, and PDF links.
- Accepts extra status codes beyond 200–299 (`401, 403, 405, 999`) — these cover sites that block automated requests (e.g. `999` is LinkedIn's standard bot-block response) so the check doesn't false-positive on sites that are actually fine for a human visitor.
- `fail: true` — a broken link fails the workflow run, so check the Actions tab if this goes red.
