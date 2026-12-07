JEMMY CBT ACADEMY — WEB APP

Files:
- index.html: the academy CBT website
- manifest.webmanifest: installable app settings
- service-worker.js: caches the main app files for offline reopening
- icons/: app icons

PUBLISH WITH GITHUB PAGES
1. Create a PUBLIC GitHub repository named jemmy-cbt-academy.
2. Upload every file and folder in this package (not just the ZIP).
3. In the repository, open Settings > Pages.
4. Under Build and deployment, choose Deploy from a branch.
5. Select branch main and folder /(root), then Save.
6. Wait for GitHub Pages to publish the site. Open the published HTTPS address in Chrome on Android.
7. In Chrome, open the menu (three dots) and choose Install app or Add to Home screen.

OFFLINE NOTE
Open the published app once while online and allow it to finish loading. The main app files are cached for later reopening. The selected past-paper PDF is loaded locally by the browser and is not automatically saved by the app for offline use.

CONTENT NOTE
The built-in questions are practice material, not a verified collection of official WAEC/JAMB past questions for every year. The year selector and local PDF library do not automatically include official past papers.

This package is a Progressive Web App (PWA), not an Android APK. It must be hosted on HTTPS (GitHub Pages provides HTTPS) for service-worker installation and reliable PWA install support.
