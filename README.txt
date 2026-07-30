BUDGET METER — SETUP NOTES

This folder is a self-contained app: index.html, manifest.json, service-worker.js, icon.png.
Each device stores its own data separately (nothing syncs between them, as requested).

QUICKEST WAY TO USE IT (works everywhere, no setup):
Just open index.html directly in a browser on any device. It works fully offline
because everything (styling, logic) is embedded in that one file.

TO GET A REAL HOME-SCREEN APP ICON (recommended for phone/iPad):
Browsers only allow the full "Install app" / offline-caching behaviour for pages
served over a real web address (https), not for a file opened straight off disk.
The easiest free way to get that:

1. Create a free GitHub account if you don't have one.
2. Create a new repository and upload these four files (index.html, manifest.json,
   service-worker.js, icon.png) to it.
3. In the repo settings, turn on "GitHub Pages" for that repository.
4. GitHub gives you a URL like https://yourname.github.io/budget-app/ — open that
   on your phone, computer, and iPad.
5. On each device, use the browser's "Add to Home Screen" (iPad Safari) or
   "Install app" (Android Chrome, desktop Chrome/Edge) option. That gives you a
   real app icon that opens full-screen and works offline.

Because each device is a separate install, none of them share data — exactly as
you wanted. If you ever change your mind and want syncing later, that would need
a small free cloud database (e.g. Firebase) wired in.
