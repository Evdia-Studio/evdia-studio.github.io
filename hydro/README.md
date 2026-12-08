# site/

The static pages Hydro links to. Today that is one page, the privacy page (`privacy/index.html`), with its font in `fonts/geist.ttf`. No scripts, no external requests.

## Publishing

1. The page names the contact address (`evdiastudio@gmail.com`). It must be the same address as `CONTACT_EMAIL` in `core/model/.../Contact.kt`: change both together.
2. Copy `site/` into the public repo `evdia-studio/evdia-studio.github.io` under `hydro/`, so the page lives at `https://evdia-studio.github.io/hydro/privacy/` (the app's `PRIVACY_URL`).
3. When the page's words change, update its "Last updated" date.
