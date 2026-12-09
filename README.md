# Work Run Club

A phone app for planning weekly runs for friends at work. The coach plans weeks ahead and publishes them; each runner signs in to see only their own plan, log runs and add notes for days they can't run.

## Open it

Once GitHub Pages is on, the app lives at:

**https://ciaran-apps.github.io/Running/**

### Add it to your phone's home screen
- **Android (Chrome):** open the link, tap **⋮ → Add to Home screen → Install**.
- **iPhone (Safari):** open the link, tap **Share → Add to Home Screen**.

It then opens full screen with its own icon, like a normal app.

## Turn on GitHub Pages (one time)
1. In this repository, go to **Settings → Pages**.
2. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
3. Choose **main** and **/ (root)**, then **Save**.
4. Wait a minute or two, then open the link above.

## Logins (demo)
- Coach: `coach` / `coach`
- Runners: `mark` / `mark123`, `aoife` / `aoife123`, `ryan` / `ryan123`, `niamh` / `niamh123`

## Important: data is saved per phone for now
Plans, logs and notes are stored in the browser on each phone. That means a plan the coach makes on their phone **won't appear on a runner's phone yet**. To share plans between phones, the app needs a free online database (Firebase). That's the next step.

## Files
| File | What it is |
|---|---|
| `index.html` | The whole app |
| `manifest.webmanifest` | App name, colours and icons for installing |
| `sw.js` | Lets the app open offline and install; bump `VERSION` after changing `index.html` |
| `icons/` | Home-screen and browser icons |
