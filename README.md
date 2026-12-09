# GETAWAY privacy policy

The public privacy policy page for the GETAWAY app, served with GitHub Pages.

Do not edit index.html here. Edit `src/content/privacy.ts` in the app project, run `npm run privacy`, and copy `docs/privacy.html` here as `index.html`.

## Admin page and gifts

`admin/` is the GETAWAY admin page (https://abyssalabolitionist-creator.github.io/getaway-privacy/admin/). It sends Gold, Cash or days of Pro to one player ID or to everyone, and keeps the list of player IDs with developer access, all in `gifts.json` (`gifts` and `devs`), using a GitHub token that's kept in the browser. The app reads `gifts.json` when it opens and hands out each gift once. Without a token the page can't change anything.

## Form check page

`formcheck/` is the camera page the app opens for the form check (https://abyssalabolitionist-creator.github.io/getaway-privacy/formcheck/). It turns on the camera, runs MediaPipe Pose body tracking on the phone, draws the skeleton, and sends only the body points to the app, which counts reps and judges form (`src/game/formCheck.ts` in the app project). Nothing is recorded or uploaded. The MediaPipe version is pinned at the top of the script.
