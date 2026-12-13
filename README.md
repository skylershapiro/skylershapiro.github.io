# skylershapiro.github.io

Minimal academic site (Jekyll, no theme, no plugins, Helvetica Neue) whose
publication list is synced from Google Scholar.

## Layout

| File | What it controls |
| --- | --- |
| `_data/profile.yml` | Name, tagline, bio, social links, Scholar ID |
| `_data/experience.yml`, `_data/teaching.yml` | Left column |
| `_data/publications.yml` | **Auto-generated** from Google Scholar |
| `_data/publication_overrides.yml` | Your abstracts / PDF links / hidden papers, merged onto Scholar data |
| `assets/img/profile.jpg` | Your photo (add this file) |
| `assets/css/main.css` | All styling |

## Setup

1. Put your photo at `assets/img/profile.jpg`.
2. Push to the `skylershapiro.github.io` repo. In **Settings → Pages**, deploy from the `main` branch (root).
3. The workflow `.github/workflows/update-publications.yml` refreshes the list every Monday
   (or click **Run workflow** in the Actions tab). It commits `_data/publications.yml`, and Pages rebuilds.

### If Scholar blocks the sync
Google Scholar often rejects GitHub's IP addresses. Fixes, easiest first:

- Sign up for a free [ScraperAPI](https://www.scraperapi.com/) key and add it as the repo secret `SCRAPERAPI_KEY`.
- Or run it from your own laptop (usually works fine) and push the result:
  ```bash
  pip install -r scripts/requirements.txt
  python scripts/fetch_scholar.py
  git add _data/publications.yml && git commit -m "Update publications" && git push
  ```

On any failure the script exits non-zero and leaves the existing list untouched.

## Local preview

```bash
bundle install
bundle exec jekyll serve
```

## Customising a paper

Scholar doesn't know your PDF links or short abstracts. Add an entry to
`_data/publication_overrides.yml`, matching on any part of the title:

```yaml
- match: "HLSTransform"
  pdf: https://arxiv.org/abs/2405.00738
  abstract: One-line summary…
```
Use `hide: true` to drop a paper, or `authors:` to override the author string.
