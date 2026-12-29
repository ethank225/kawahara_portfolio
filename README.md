# kawahara_portfolio

Personal portfolio of Ethan Kawahara, informatics and data science student at the University of Washington.

**Live site:** https://ethankawahara.com

## What's here

| File | Purpose |
| --- | --- |
| `index.html` | The whole site in one file: markup, styles, embedded fonts, the golf-ball favicon and the scroll animation script. No build step, no dependencies. |
| `CNAME` | Custom domain for GitHub Pages (`ethankawahara.com`). |

The page covers work (Amazon Web Services, Brooks Running, UW Information Technology), projects, education and skills.

## Editing

Open `index.html` in a browser to preview changes locally, then commit and push to `main`:

```sh
git add index.html
git commit -m "Describe the change"
git push
```

## Hosting

Served by GitHub Pages from the root of the `main` branch. Every push to `main` redeploys the site, usually within a minute.

DNS for `ethankawahara.com` (Squarespace Domains):

- `@` A records: `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
- `www` CNAME: `ethank225.github.io`
