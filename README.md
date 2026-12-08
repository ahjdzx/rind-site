# rind-site

Landing page for [Rind](https://rind.ahjdzx.men) — an explainable, undoable macOS uninstaller
and cleaner. The app itself lives at [ahjdzx/rind](https://github.com/ahjdzx/rind).

Live: **https://rind.ahjdzx.men**

## What's in here

| Path | What |
|---|---|
| `index.html` | English landing page |
| `zh.html` | Chinese landing page (`/zh`) |
| `assets/` | Real screenshots of the app, taken from the Rind repo |
| `vercel.json` | Render config: no cleanUrls (they break the verification file), asset caching, rewrites |
| `robots.txt` / `sitemap.xml` | Crawler config and sitemap |
| `发布文案.md` | Launch copy: Product Hunt, Reddit, Hacker News, 少数派 |

The `420fcc34...txt` file is the IndexNow key used for search-engine submission. Don't delete it.

## Deploy

Static site, no build step. Deployed to Vercel:

```sh
npx vercel@latest deploy --prod
```

The custom domain is `rind.ahjdzx.men`, a CNAME at Cloudflare pointing to Vercel.
**The Cloudflare record must stay grey-cloud (DNS only).** Proxying it breaks the
Let's Encrypt certificate that Vercel issues, and the site goes down.

## Notes for future edits

- `cleanUrls` is off on purpose. It 301-redirects `foo.html` to `foo`, which broke
  the Google Search Console verification file.
- Screenshots are demo-mode captures (`RIND_DEMO=1`), so they show sample data and
  touch nothing on the viewer's machine. The page says so, keep that honest.
- No external fonts, scripts, or analytics. Everything is a system font.
- After editing, run the detector before deploying:

  ```sh
  ~/.config/alma/skills/impeccable/scripts/impeccable detect --json index.html
  ```

  It currently reports 0 issues; keep it that way.
