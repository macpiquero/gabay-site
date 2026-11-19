# Gabay website

Plain static HTML/CSS for GitHub Pages. No JS, forms, cookies or tracking.

```
index.html                 home (/)
privacy/index.html         /privacy
delete-account/index.html  /delete-account
testers/index.html         /testers
css/site.css               tokens (light + dark) and all styles
icons/                     Lucide icons + dawn mark layers, coloured via CSS mask
assets/                    dawn-mark favicons, og-image.png (1200x630)
screenshots/               4 placeholder SVGs, swap for real captures
```

All links are relative, so the site works at a domain root or under
`/gabay-site/`.

Live at https://macpiquero.github.io/gabay-site/ (GitHub Pages, served
from `main` / root). `.nojekyll` stops Pages from running Jekyll.

## Still to fill in

- `[GOOGLE GROUP JOIN LINK]`, `[PLAY TESTING OPT-IN LINK]`: `testers/index.html`
  (the `href` and the small sand-coloured line under each button; delete
  that line once the real link is in). Both exist once the Play closed
  testing track is set up.
- Screenshots: 4 real 1080x2400 captures (PNG or WebP) into `screenshots/`,
  then update the `src` in `index.html`.
- If the site moves to its own domain, update `og:url` and `og:image` in
  `index.html` (absolute, because Messenger/Facebook need that).

## Play Console URLs

- Privacy policy: https://macpiquero.github.io/gabay-site/privacy/
- Account deletion: https://macpiquero.github.io/gabay-site/delete-account/
