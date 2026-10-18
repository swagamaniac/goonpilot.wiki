# Setup

**You need:** a computer (Windows, macOS or Linux) with **Node.js 18 or newer**, and a browser. Phones and tablets only open it, they don't run it (see [[Phone]]).

There is no build step. You install Node.js, get the code, and start the server.

---

## Windows

1. Install Node.js (LTS) from https://nodejs.org.
2. Get the code: green **Code** button on the repo page, then **Download ZIP**, and unzip it. Or use `git clone https://github.com/swagamaniac/goonpilot.git`.
3. Double-click `launchers\start.bat`.
4. Open **http://localhost:8787**.

To stop it, close the window or press `Ctrl+C`.

---

## macOS

<details>
<summary><b>Show macOS steps</b> (untested)</summary>

> ⚠️ **Untested.** These steps should work but nobody has tried them on a Mac yet. If something breaks, please [open an issue](https://github.com/swagamaniac/goonpilot/issues) with your macOS version, Mac type (Apple Silicon or Intel) and the error text.

**1. Install Node.js 18 or newer.** Pick one:
- Download the macOS installer (`.pkg`, LTS) from https://nodejs.org and run it.
- Or, with [Homebrew](https://brew.sh): `brew install node`

Check it in Terminal:
```
node -v
```
It should print `v18` or higher.

**2. Get the code.** Pick one:
- Download the ZIP (green **Code** button, then **Download ZIP**) and double-click it to unzip.
- Or in Terminal:
  ```
  git clone https://github.com/swagamaniac/goonpilot.git
  ```
  (If macOS asks to install the command line developer tools for `git`, say yes.)

**3. Open Terminal in the folder.** Type `cd ` (with a space), drag the unzipped folder onto the Terminal window, and press Enter.

**4. Start it:**
```
node server.mjs
```

**5. Open http://localhost:8787** in Safari, Chrome or Firefox.

If macOS asks whether `node` may accept incoming network connections, **Deny** is fine. The server only listens on your own computer.

To stop it, press `Ctrl+C` in Terminal. Next time you only need steps 3 to 5.

</details>

---

## Linux

<details>
<summary><b>Show Linux steps</b> (untested)</summary>

> ⚠️ **Untested.** These steps should work but nobody has tried them on Linux yet. If something breaks, please [open an issue](https://github.com/swagamaniac/goonpilot/issues) with your distro, Node version and the error text.

1. Install Node.js 18+ from your package manager or https://nodejs.org, and check it with `node -v`.
2. `git clone https://github.com/swagamaniac/goonpilot.git && cd goonpilot`
3. `node server.mjs`
4. Open **http://localhost:8787**.

</details>

---

## Logins (optional)

Every site is tried with public access first. If a site refuses (rule34 usually wants a key), add your own keys. The easy way: open **Settings** in the app on the computer running the server, fill in the fields for that site and press **Save**. Or by hand:

1. Copy `.dev.vars.example` to `.dev.vars` in the project folder.
2. Fill in what you have, one `KEY=value` per line:
   `RULE34_API_KEY`, `RULE34_USER_ID`, `E621_USERNAME`, `E621_API_KEY`, `E6AI_USERNAME`, `E6AI_API_KEY`
3. Restart the server.

The file stays on your computer, is never sent to the browser, and is ignored by git.

On macOS, Finder hides files that start with a dot. Press `Cmd+Shift+.` to show them, or create the file in Terminal with `cp .dev.vars.example .dev.vars && open -e .dev.vars`.

---

## Next steps (optional)

- **Image analysis:** local AI tagging that improves "For you". It needs one extra install step per system, covered in [[Image analysis|Image-analysis]].
- **Phone:** to use it from a phone or tablet, see [[Phone]].
