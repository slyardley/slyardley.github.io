# stephyardley.com (static site)

Plain HTML, CSS and images. No build step.

## Pages
- `/` home
- `/publications/` Scientific Research and publication list
- `/media-outreach/` Media & Outreach
- `/articles/` Articles
- `/contact/` Contact (needs a form address, see below)
- `/free-sun-booklet/` the booklet page, with its PDF and cover image

## One thing to do before going live: the contact form
GitHub can't process forms. Create a free form at formspree.io, copy your form ID,
then in `contact/index.html` replace `REPLACE_WITH_YOUR_FORM_ID` with it.

## Editing
- Colours and fonts: the first lines of `assets/css/style.css`.
- Menu: each page has its own copy of the menu near the top of its `index.html`.

## Going live on stephyardley.com (later)
1. In the repository: Settings > Pages > Custom domain: `stephyardley.com`.
2. At your domain registrar: point the domain at GitHub Pages (GitHub lists the records).
3. Keep your existing email (MX) records exactly as they are.
