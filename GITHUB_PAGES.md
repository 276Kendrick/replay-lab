# Publish Replay Lab to GitHub Pages

The application is a static site. Its assets, pieces, game data, Web Worker and WASM engine resolve relative to the app folder, so it supports both a GitHub user site and a project site such as `https://276kendrick.github.io/replay-lab/`.

1. Create the `276Kendrick/replay-lab` repository and push the app source to its `main` branch.
2. In the repository's Settings → Pages, select **GitHub Actions** as the publishing source.
3. The included `.github/workflows/pages.yml` runs the checks, uploads `dist/`, and deploys it to Pages. The successful deployment reports the final public URL.

For a plain static-file upload instead, upload the **contents** of `dist/` to the publishing branch, including `.nojekyll`, the engine and WASM file, vendor files and licenses. Do not upload a save backup, access credentials, `.openai/`, `.sites/`, `.git/` or `node_modules/`.

## Move your existing save

Browser storage belongs to a site origin. Export your progress from the old app's Settings before switching hosts. On the GitHub Pages title screen, select **Import save** and choose that backup. It includes drill progress, bot rounds, XP, coins, owned items and equipped cosmetics. A different browser/device starts with a separate local save unless a backup is imported.

## Characters and equipment

The starter character is the Pawn. Knight, Bishop, Rook, Queen and King unlock at practice levels 3, 5, 8, 12 and 18. These are arcade character ranks, not a chess rating or a change to piece values/rules. Every five XP earns one cosmetic coin. Character styles and boards are bought with those coins, then equipped in the locker. An equipped style is applied to the player's pieces and their movement sprites; the opponent keeps a readable classic set.

All engine and training assets are included locally. Public Chess.com archive refresh requires network access. The app does not upload saves or play moves on Chess.com.

GitHub's deployment reference: https://docs.github.com/en/pages/getting-started-with-github-pages/using-custom-workflows-with-github-pages

## Source bundle in this repository

The complete app is stored in `replay-lab-source.zip`. The workflow unpacks it only during the build. To make an update, extract the bundle, edit the app, run the checks, zip the same relative files again, and replace the bundle. You may instead commit its extracted contents as a normal source tree; the workflow uses `dist/` directly whenever it is present. Keep the workflow in `.github/workflows/pages.yml` and exclude internal hosting files, credentials, and browser saves.
