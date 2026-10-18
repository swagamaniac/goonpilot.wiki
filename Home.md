# Goonpilot

A personal booru viewer that runs on your own computer. No accounts, no cloud, and no dependencies beyond Node.js. Everything you like, save or change stays on your machine.

## Quick start

| System | Start it | Then open |
|---|---|---|
| Windows | Double-click `launchers\start.bat` | http://localhost:8787 |
| macOS / Linux | `node server.mjs` in the project folder | http://localhost:8787 |

First time? Go to **[[Setup]]**.

## Pages

| Page | What's in it |
|---|---|
| **[[Setup]]** | Install Node.js, get the code, start it, optional logins (Windows, macOS, Linux) |
| **[[Phone]]** | Open it on your phone or tablet through Tailscale |
| **[[Gestures]]** | Swipes, taps and pinches on phones and tablets |
| **[[Image analysis\|Image-analysis]]** | Optional local AI tagging to improve "For you" |
| **[[Favorites and data\|Favorites-and-data]]** | Downloads, new-post checks, where your data is stored |
| **[[Troubleshooting]]** | Common problems and fixes |

## For developers

| Path | What it is |
|---|---|
| `server.mjs` | Local server, listens on 127.0.0.1 only |
| `src/api.mjs` | API proxy |
| `src/sources/` | One adapter per site |
| `src/foryou.mjs` | The "For you" recommender |
| `public/` | The app (plain JavaScript, no libraries) |
