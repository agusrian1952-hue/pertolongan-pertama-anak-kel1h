PediCare — Progressive Web App (PWA)
===================================

Files included:
- index.html
- manifest.json
- service-worker.js
- data.json (panduan pertolongan pertama)
- icons/

How to deploy on GitHub Pages:
1. Create a new repository on GitHub (e.g., pedicare).
2. Upload all files and folders to the repo root.
3. In repository settings -> Pages -> Select branch: main and folder: / (root).
4. Save and wait a few minutes. Your site URL will be: https://<username>.github.io/<repo-name>/

Notes:
- Test on a local server (e.g., `npx serve .`) to enable service worker.
- You can customize data.json with more topics or translate texts.
