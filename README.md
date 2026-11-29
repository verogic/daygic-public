# daygic public site

The public website of daygic: the home page, the plan, the privacy policy and the terms of use. GitHub Pages serves it from the root of `main`.

- Home: https://talogic-automation.github.io/daygic-public/
- Privacy policy: https://talogic-automation.github.io/daygic-public/privacy.html
- Terms of use: https://talogic-automation.github.io/daygic-public/terms.html

The Google OAuth consent screen of the daygic app links to these pages.

## Files

| File | What it is |
|---|---|
| `index.html` | Home page: what daygic is and the plan |
| `privacy.html` | Privacy policy, with the Google API Limited Use statement |
| `terms.html` | Terms of use |
| `404.html` | Not-found page |
| `assets/site.css` | Styles (Talogic design system: daygic amber, DM Sans and Inter) |
| `assets/fonts/` | Self-hosted fonts (SIL Open Font License), so the site makes no third-party requests |

## Changing the site

Plain HTML and CSS, no build step. Open `index.html` in a browser to preview. When the privacy policy changes, update its "Last updated" date. Work goes through pull requests to `main`.

The pages describe only what the public may know. Do not add secrets, client ids, or personal details.
