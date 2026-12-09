# Training

Running plans for friends. The coach builds a 10–12 week plan for each runner; each runner signs in to see only their own plan, log runs and add notes for days they can't run.

**App:** https://phase-xrunning.ciarandevine.uk

### Add it to your phone's home screen
- **Android (Chrome):** open the link, tap **⋮ → Add to Home screen → Install**.
- **iPhone (Safari):** open the link, tap **Share → Add to Home Screen**.

## How it works
- **Coach:** signs in with their own email account from the `ciaran-apps` Firebase project. Adds runners (username + password), builds plans week by week or copies one runner's plan to another, edits run types, archives or removes runners, and sets new passwords.
- **Runners:** sign in with the username and password from the coach. They see every week of their plan straight away, log runs and add notes on future days.
- Data is saved in Firebase (Firestore), so it's the same on every phone. It also opens offline with the last data it loaded.
- Passwords aren't stored in the app. If a runner forgets theirs, the coach sets a new one.

## One-time setup
1. **Cloudflare:** in **ciarandevine.uk → DNS → Records**, a `CNAME` with Name `phase-xrunning`, Target `ciaran-apps.github.io`, Proxy **off** (DNS only).
2. **GitHub:** **Settings → Pages** → Deploy from a branch → **main** / **(root)**; Custom domain `phase-xrunning.ciarandevine.uk`; tick **Enforce HTTPS** when available.
3. **Firebase** (project `ciaran-apps`):
   - **Authentication → Settings → Authorised domains:** add `phase-xrunning.ciarandevine.uk`.
   - **Firestore Database → Rules:** paste the block from `firestore-training.rules` inside your existing `match /databases/{database}/documents { … }`, just before its closing brace, then **Publish**. Don't remove your other apps' rules.
4. **Become the coach:** open the app and sign in with your usual email and password (the same account as your other apps). Tap **Make me the coach**. Do this straight after publishing the rules: the first account to do it becomes the coach, and that can't be changed.

## Preview
Add `?demo` to the address to try the app with sample data saved only in that browser (`coach` / `coach123`, `mark` / `mark123`). It never touches the real data.

## Files
| File | What it is |
|---|---|
| `index.html` | The whole app |
| `firestore-training.rules` | Database rules to paste into Firebase |
| `manifest.webmanifest` | App name, colours and icons for installing |
| `sw.js` | Offline support; bump `VERSION` after changing `index.html` |
| `icons/` | Home-screen and browser icons |
| `CNAME` | Serves the app at phase-xrunning.ciarandevine.uk |
