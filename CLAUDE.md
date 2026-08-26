# maxandtaylor2027.com — wedding website

Static site for Taylor & Max's wedding (May 29, 2027, The Willows, Villanova PA). Hosted on GitHub Pages from this repo's `main` branch, custom domain via CNAME. No build step, no framework: plain HTML + one stylesheet.

## How to deploy

Commit and `git push origin main`. The live site updates in about a minute. Nothing else is needed.

## Layout

- `index.html` — the whole main site: save-the-date hero, mailing-address form, Travel section, photo gallery.
- `stay/index.html` — hotel room-block page.
- `thanks/index.html` — post-form thank-you page. `details/index.html` is a retired redirect; leave it.
- `css/styles.css` — all styling. Fonts in `fonts/`, images in `img/` (each photo has -sm/-md/-lg sizes).
- `js/main.js` — countdown, scroll reveal, photo lightbox. `js/address.js` — address form submit (FormSubmit + Google Sheet mirror). Do not change form endpoints or hidden fields without checking with Max.

After editing `css/styles.css`, bump the version query on every `<link ... styles.css?v=...>` (all four HTML files) so browsers pick up the change.

## Content rules (hard — do not violate)

1. NEVER mention a June 2026 legal marriage anywhere, including commit messages. The wedding is May 29, 2027, full stop.
2. No unconfirmed facts: no ceremony start time, no parking claims, no welcome party, no Sunday brunch. Only the May 29 ceremony and reception exist.
3. Taylor is a "scientist" on the site, not "microbiologist." No "Bumble," no "nine drinks."
4. No guest data ever goes in this repo — it is public. No names, addresses, emails, or spreadsheet exports.
5. Writing style: short plain sentences. No em dashes or en dashes in visible copy. No AI-sounding flourishes.
6. Keep the existing look: cream background, olive/berry palette, Cormorant/EB Garamond fonts, the CSS variables at the top of styles.css. Match existing classes before inventing new ones.

## Verify before saying done

After any change, load the affected page locally (`python3 -m http.server` from the repo root) or on the live site after push, and actually look at it at phone and desktop widths.
