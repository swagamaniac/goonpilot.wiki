A personal booru viewer that runs on your own computer. No accounts, no cloud, no dependencies (just Node.js). Everything you like, save or change stays on your machine.

- [[Setup]]: install, start, optional logins
- [[Phone]]: use it from a phone or tablet
- [[Image analysis|Image-analysis]]: optional local AI tagging
- [[Favorites and data|Favorites-and-data]]: downloads, new-post checks, where data lives
- [[Troubleshooting]]

## For developers
- `server.mjs`: local server, listens on 127.0.0.1 only
- `src/api.mjs`: API proxy; `src/sources/`: one adapter per site
- `src/foryou.mjs`: the "For you" recommender
- `public/`: the app (plain JavaScript, no libraries)
