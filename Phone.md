**Only needed if you want to use it on a phone or tablet. Skip this on a desktop.** The server stays on your computer; the phone just opens it through [Tailscale](https://tailscale.com) (free), a private link between your own devices. Nothing is exposed to the internet.

**Once:**
1. Install Tailscale on the computer **and** the phone (App Store / Google Play) and sign in with the **same account** on both.
2. In the Tailscale admin page (https://login.tailscale.com/admin/dns) turn on **MagicDNS** and **HTTPS Certificates**.

**Each time:**
- **Windows:** double-click `launchers\start-phone.bat`
- **macOS / Linux:** in the project folder run
  ```
  tailscale serve --bg 8787
  PHONE_MODE=1 node server.mjs
  ```
  (When you're done: `tailscale serve reset`.)

It prints an `https://….ts.net` address. Open it on the phone with the Tailscale app switched on. Only devices signed in to your Tailscale account can get in.

**Tip:** in Safari (iOS) use Share, **Add to Home Screen**. In Chrome (Android) use the menu, **Add to Home screen**. It then opens like an app.

The computer must stay awake and the server running while you use the phone.
