# Work Run Club

A phone app for planning weekly runs for friends at work. The coach plans weeks ahead and publishes them; each runner signs in to see only their own plan, log runs and add notes for days they can't run.

## Open it

Once GitHub Pages is on, the app lives at:

**https://phase-xrunning.ciarandevine.uk**

### Add it to your phone's home screen
- **Android (Chrome):** open the link, tap **⋮ → Add to Home screen → Install**.
- **iPhone (Safari):** open the link, tap **Share → Add to Home Screen**.

It then opens full screen with its own icon, like a normal app.

## Set up the address (one time)
1. **Cloudflare:** in **ciarandevine.uk → DNS → Records → Add record**, add a `CNAME` with Name `phase-xrunning`, Target `ciaran-apps.github.io`, Proxy status **off** (grey cloud, DNS only).
2. **GitHub:** in this repository, go to **Settings → Pages**. Set **Source** to **Deploy from a branch**, choose **main** and **/ (root)**, then **Save**.
3. Under **Custom domain**, enter `phase-xrunning.ciarandevine.uk` and **Save** (it may already be filled in from the `CNAME` file).
4. Tick **Enforce HTTPS** once it becomes available (usually 15–30 minutes).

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
| `CNAME` | Tells GitHub Pages to serve the app at phase-xrunning.ciarandevine.uk |
