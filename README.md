# birkasshiur.com

The public website at **https://birkasshiur.com** (GitHub Pages, custom domain in `CNAME`).

- Front page (`index.html`) = the new app-style design (copy of shiur-site `v2/`, Izzy's choice Dec 24, 2026).
  `/v2/` is the same page; `/classic/` is the old site.
- The pages here are copies of the site pages in `rssfeedcategories/shiur-site`.
- Episode data is NOT copied: the pages load it live from
  `https://rssfeedcategories.github.io/shiur-site/` (`data/` for the main page, `app/` for `/v2/`),
  which shiur-site's workflow refreshes every 15 minutes.
- The Birkas app keeps using the `rssfeedcategories.github.io/shiur-site/...` addresses. That is why
  the custom domain sits on this separate repo: putting it on shiur-site would redirect the app's
  addresses (Dec 24, 2026).
- If a page changes in shiur-site, copy it here again (keep the absolute data URLs).

DNS (GoDaddy): apex A records 185.199.108-111.153, `www` CNAME rssfeedcategories.github.io,
and `admin` A 72.167.222.49 (live stream / old app server - never remove).
