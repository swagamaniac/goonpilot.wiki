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

## macOS step by step
> **Untested.** Nobody has run this on a Mac yet. If something here doesn't work, please [open an issue](https://github.com/swagamaniac/goonpilot/issues) with what you ran and the error.

There is nothing to build or compile: it's plain JavaScript run by Node.js.

1. **Install Node.js 18+.** Either the macOS installer from https://nodejs.org (LTS), or with [Homebrew](https://brew.sh): `brew install node`
2. **Check it:** open Terminal and run `node -v`. It should print `v18` or higher.
3. **Get the project:** download the ZIP from GitHub and double-click it to unzip, or `git clone` it (see step 1 above).
4. **Open Terminal in the folder:** type `cd ` (with a space), drag the project folder onto the Terminal window, press Enter.
5. **Start it:** `node server.mjs`
6. **Open** http://localhost:8787 in Safari, Chrome or Firefox.
7. **Stop it** with `Ctrl+C` in Terminal. Next time, repeat steps 4 and 5.

If macOS asks whether `node` may accept incoming network connections, you can click *Deny*: the server only listens on your own computer.

## 3. Logins (optional)
Every site is tried with public access first. If a site refuses (rule34 usually wants a key), add your own keys:

1. Copy `.dev.vars.example` to `.dev.vars`
2. Fill in what you have, one `KEY=value` per line:
   `RULE34_API_KEY`, `RULE34_USER_ID`, `E621_USERNAME`, `E621_API_KEY`, `E6AI_USERNAME`, `E6AI_API_KEY`
3. Restart the server.

The file stays on your computer, is never sent to the browser, and is ignored by git.

## 4. Image analysis (optional)
The app can tag pictures with a local AI model to improve "For you". It's off by default; see [[Image analysis|Image-analysis]] for how to turn it on.
