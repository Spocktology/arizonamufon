# Arizona MUFON

Splash / portal page for **arizonamufon.com** — routes visitors to the three Arizona MUFON chapter sites:

- [Phoenix MUFON](https://phoenixmufon.com/)
- [Sedona MUFON](https://sedonamufon.org/)
- [Tucson MUFON](https://tucsonmufon.com/)

## Hosting
- Static site served via **GitHub Pages** (custom domain in `CNAME`).
- DNS / CDN / SSL via **Cloudflare** (nameservers moved off Zoho; registrar remains Zoho).

## Structure
```
index.html        single splash page
images/
  logo.png        AZ MUFON logo
  phoenix.png     banner -> phoenixmufon.com
  sedona.png      banner -> sedonamufon.org
  tucson.png      banner -> tucsonmufon.com
CNAME             www.arizonamufon.com
```

## Editing
Edit `index.html` and commit to `main`; GitHub Pages redeploys automatically.
To swap a chapter banner, replace the file in `images/` (keep the name) or update the `<img src>` / link `href`.

## Migrated from
Zoho Sites 2.0 (original was a 4-asset splash page with a "Powered By Zoho" ad banner, now removed).
