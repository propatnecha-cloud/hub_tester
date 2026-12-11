# Super scraper — Media URL capture fix

This version accepts observed CDN video requests on `cdnst.superporn.com` **and sharded hosts** such as `cdnst7.superporn.com`. The previous exact-host check incorrectly discarded valid MP4 requests. A Chrome DevTools 304 response is still an observed URL; the scraper stores the original signed URL including the query string, not the cached response body.

The scraper reads actual browser network requests, `video.currentSrc` and Chrome resource performance entries. It does not invent or remove expiry signatures. `super_playlist.json` contains successful entries; `super_failed.json` lists video pages without an accepted MP4; `super_summary.json` contains totals.

Run locally: `py -3.11 super_scraper.py --config super_config.json`.

Upload `super_scraper.py`, `super_config.json`, and `.github/workflows/super_scrape.yml` to the repository, replacing earlier versions. GitHub workflow retains its existing 22-hour gate.

Only use for content you have permission to access and reuse. Signed URLs can expire independently of the GitHub refresh schedule. This fix was syntax/config verified, not live-tested against the website.
