## What you need
- A computer to run it on (Windows, macOS or Linux) with **Node.js 18 or newer**: https://nodejs.org (LTS)
- A browser. Phones and tablets only open it, they don't run it (see [[Phone]]).

## 1. Get it
Download the project (green **Code** button, then **Download ZIP**) and unzip it, or:
```
git clone <this repo's address>
cd <the folder>
```

## 2. Start it
| System | How |
|---|---|
| **Windows** | Double-click `launchers\start.bat` |
| **macOS** | Open Terminal in the folder, run `node server.mjs` |
| **Linux** | Open a terminal in the folder, run `node server.mjs` |

Then open **http://localhost:8787**. Stop it with `Ctrl+C` (or close the window on Windows).

## 3. Logins (optional)
Every site is tried with public access first. If a site refuses (rule34 usually wants a key), add your own keys:

1. Copy `.dev.vars.example` to `.dev.vars`
2. Fill in what you have, one `KEY=value` per line:
   `RULE34_API_KEY`, `RULE34_USER_ID`, `E621_USERNAME`, `E621_API_KEY`, `E6AI_USERNAME`, `E6AI_API_KEY`
3. Restart the server.

The file stays on your computer, is never sent to the browser, and is ignored by git.
