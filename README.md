# GETAWAY privacy policy

The public privacy policy page for the GETAWAY app, served with GitHub Pages.

Do not edit index.html here. Edit `src/content/privacy.ts` in the app project, run `npm run privacy`, and copy `docs/privacy.html` here as `index.html`.

## Admin page and gifts

`admin/` is the GETAWAY admin page (https://abyssalabolitionist-creator.github.io/getaway-privacy/admin/). It sends Gold, Cash or days of Pro to one player ID or to everyone, and keeps the list of player IDs with developer access, all in `gifts.json` (`gifts` and `devs`), using a GitHub token that's kept in the browser. The app reads `gifts.json` when it opens and hands out each gift once. Without a token the page can't change anything.
