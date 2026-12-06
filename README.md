# Tomb & Tile

A tile-laying puzzle descent. The great tomb is collapsing: lay pentomino stones to clear lines,
score Stone × Craft, buy relics with the gold you find, face a guardian at the end of every floor,
and seal the heart of the tomb on Floor 8.

Everything (artwork, sounds) is built into `index.html`; `manifest.webmanifest`, `sw.js` and
`icons/` make it installable and playable offline.

Version 1.0.0.

## Publish on GitHub Pages

1. Create a new public repository named `tomb-and-tile`.
2. Upload the contents of this folder (not the folder itself): `index.html`, `sw.js`,
   `manifest.webmanifest`, `README.md` and the `icons` folder.
3. Settings → Pages → Source: "Deploy from a branch", branch `main`, folder `/ (root)`, Save.
4. The game is live at `https://<your-username>.github.io/tomb-and-tile/` a minute or two later.
   Open it on your phone and use "Add to Home screen" / "Install app".

## Releasing an update

Upload the new `index.html` only. The game compares its own version with the published one
when it opens (and when you come back to it after an hour), and offers an Update button.
You can also tap the version number under the floor counter, or use Check for updates at the
bottom of the Stats / How to play page.
