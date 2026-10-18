## Download your favorites
Open **For you**, then **♥ Liked** and pick a filter (Liked, Super, Disliked or All voted).
- **⬇ Download all**: everything in that filter as one ZIP (posts not saved locally yet are skipped).
- **☑ Select**: tick individual posts, then **⬇ Download selected**.
- **⬇ List (CSV)**: a small spreadsheet with a link and file address for each post.

A copy of your liked list is also kept up to date in `data/liked-list.csv`.

**Keep liked pictures (optional, off by default):** Settings, *Keep liked pictures on this computer*. A post you like is then saved to `data/library/` from the copy already on screen (nothing is downloaded twice) and shown from disk after that.

## What's new from your favorites
Open **Favorites** and tap **🔔 What's new from my favorites**. It runs one search over your favorites; posts added since your last check get a **NEW** badge. Saved searches do the same when you open them.

## Where your data lives
- Likes, dislikes and taste: `data/` in the project folder
- Saved searches, supertags and settings: your browser (localStorage)
- Your keys: `.dev.vars`

Back up `data/` if you care about it. Never share `data/` or `.dev.vars`. Both are ignored by git.
