# Spectrum Eye website

Public web presence for [Spectrum Eye](https://www.spectrum-eye.com/) — the iOS real-time analyzer (RTA), SPL meter, and spectrogram for iPhone and iPad.

Everything published on GitHub Pages lives under `docs/`. The repository root only adds this README.

```
.
├── README.md
└── docs/
    ├── .nojekyll
    ├── CNAME
    ├── robots.txt
    ├── sitemap.xml
    ├── index.html
    ├── features.html
    ├── se_privacy_policy_en.html
    ├── se_privacy_policy_uk.html
    └── assets/
        ├── css/site.css
        ├── js/site.js
        └── img/          # hero, logo, favicons, App Store badges, screenshots
```

Social links (Facebook, WhatsApp, UserJot) are in the footers of `docs/index.html` and `docs/features.html`. App Store URLs use campaign tag `ct=website`.

## GitHub Pages

The canonical public site is **https://www.spectrum-eye.com/** (matches `link rel="canonical"` and Open Graph URLs in the HTML).

1. **Settings → Pages**
2. Build from branch **`main`**, folder **`/docs`**
3. Custom domain: `www.spectrum-eye.com` is set in [`docs/CNAME`](docs/CNAME). Point DNS `www` at your Pages host (CNAME `www` → `username.github.io` for a user site, or the apex/`www` records GitHub shows for org Pages). Configure apex (`spectrum-eye.com`) redirect per [GitHub’s custom domain guide](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site).
4. Enable **Enforce HTTPS** once the certificate is issued.

Crawl hints: [`docs/robots.txt`](docs/robots.txt) and [`docs/sitemap.xml`](docs/sitemap.xml) list the public pages.

## Local preview

```bash
cd docs && python3 -m http.server 8000
```

Open [http://localhost:8000/](http://localhost:8000/).