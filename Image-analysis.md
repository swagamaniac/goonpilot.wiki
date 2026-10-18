Lets the app read the look and tags of pictures to improve "For you". It runs fully on your computer; the AI model (~470 MB) is downloaded once.

- **Windows:** double-click `maintenance\setup-vision.bat`
- **macOS / Linux:** start the server, then in a second terminal run
  ```
  npm install
  node maintenance/vision-setup.mjs
  ```

Turn it off any time with `node maintenance/vision-setup.mjs off`.
