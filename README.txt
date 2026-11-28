Law Guide DZ — PWA package

Files:
- index.html: GitHub Pages entry point (same page as Law_Guide_DZ.html)
- Law_Guide_DZ.html: original page filename, with PWA metadata added
- manifest.webmanifest: app name, icon and install settings
- sw.js: service worker registration support
- icons/: 192px and 512px app icons

GitHub Pages:
Upload the CONTENTS of this folder to the root of your repository, keeping the icons folder.
Then enable Settings > Pages > Deploy from a branch > main > /(root).

After the site is live, open its HTTPS URL in Chrome on Android and choose
Install app / Add to Home screen.

Note: this package does not add a database, server, real login, payment processing,
or offline caching. The app remains a front-end prototype.
