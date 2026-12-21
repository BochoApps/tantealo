# Tantealo: the published game and its pages

What [bochoapps.com/tantealo](https://bochoapps.com/tantealo/) serves: a party game for 2 to 15 friends in the same room, each on their own phone. The game's source code is not here, only the built version.

GitHub Pages publishes `docs/` at bochoapps.com/tantealo/ on every push to `main`.

| Folder | What it is | Edited |
|---|---|---|
| `docs/index.html`, `docs/room/`, `docs/assets/`, `docs/fonts/`, `docs/icons/`, `docs/sw.js`, `docs/manifest.webmanifest`, `docs/privacy.html`, `docs/terms.html`, `docs/data-deletion.html` | The game and its legal pages | **Never by hand**: the source repo builds and commits them here by itself, and would overwrite any change |
| `docs/about/`, `docs/how-to-play/`, `docs/decks/` | Presentation, guide and sample questions in English | By hand |
| `docs/es/` | The same in Spanish | By hand |
| `docs/img/` | Images for those pages and for the cards on bochoapps.com | By hand |

## Publishing

- **The game:** nothing to do here. A push to the source repo tests it, builds it and commits it here.
- **The pages edited by hand:** `git pull` first (the game's commits arrive on their own), edit, commit and `git push`. Live in a minute or two. Change both languages.
- **To go back:** `git revert <commit>` and push. For the game, revert in the source repo instead, or the next build brings the change back.

Addresses that must not change: `/tantealo/`, `/tantealo/room` (QR codes and room links) and the three legal pages (Google Play links to them).

The pages use the shared look of [bochoapps.github.io](https://github.com/BochoApps/bochoapps.github.io) (`/style.css`, `/fonts/`, `/theme.js`), where `.well-known/assetlinks.json` also lives. Its home page and articles use `docs/img/card.jpg`, `card-es.jpg` and `home-icon.webp`: keep their names.
