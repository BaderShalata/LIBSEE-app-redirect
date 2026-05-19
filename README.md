# LIBSEE — app store redirect

A one-page site that sends visitors to the right store based on their device:

- iPhone / iPad → App Store
- Android → Google Play
- Anything else → buttons for both

## Deploy on GitHub Pages (free)

1. Create a new GitHub repo (e.g. `app-redirect`) — public.
2. Push the contents of this folder to it:

   ```bash
   cd /Users/badershalata/LIBSEE/app-redirect
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/<your-user>/app-redirect.git
   git push -u origin main
   ```

3. In the repo on github.com → **Settings → Pages**:
   - Source: **Deploy from a branch**
   - Branch: **main** / **/ (root)** → Save

4. Wait ~1 minute. Your link will be:

   `https://<your-user>.github.io/app-redirect/`

   Share that URL anywhere (Instagram bio, business card, etc.) and visitors will land on the correct store automatically.

## Updating the store links

Edit the two constants near the top of the script in `index.html`:

```js
var IOS_URL = "https://apps.apple.com/sg/app/libsee/id6761719879";
var ANDROID_URL = "https://play.google.com/store/apps/details?id=com.libsee.app";
```

Commit and push — Pages redeploys automatically.

## Custom domain (optional)

In Pages settings, add a custom domain like `get.libsee.app`, then point a CNAME DNS record at `<your-user>.github.io`.
