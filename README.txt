JAMAICA CONSTITUTION — ANDROID WEB APP STARTER

CONTENTS
- index.html: app interface and local features
- manifest.webmanifest: installable PWA settings
- sw.js: offline cache for the app shell

IMPORTANT LIMITATIONS OF THIS FIRST BUILD
1. The app shell, chapter guide, rights learning notes, bookmarks and notes work offline after the app has been installed/loaded once from a secure website (HTTPS).
2. This package does NOT contain the full Constitution PDF. The app links to the Ministry-hosted consolidated text updated to 2024. Open that link while online and download the PDF to your Android phone for offline PDF reading.
3. The built-in search currently searches the chapter guide and rights notes, not the complete PDF text.
4. Ask AI prepares a prompt and opens ChatGPT online. A dedicated in-app AI service requires a secure backend; never put an API key in this HTML file.
5. The legal source is a 2024 consolidated version. Check later Acts and Gazette notices before treating it as current law. The 2024 Republic bill was reported as stalled/not reintroduced in 2026; it is not treated here as enacted law.

HOW TO USE ON ANDROID
- Extract this ZIP.
- Publish the folder to an HTTPS static host (for example, GitHub Pages or Netlify). A PWA service worker will not work from file://.
- Open the hosted address in Chrome, then use Chrome menu > Add to Home screen / Install app.
- Open the official PDF link while online and use the PDF viewer's download button to keep a copy in Downloads for offline reading.
- Open the installed app once while online so its app shell can be cached.

OFFICIAL REFERENCE
https://roadtorepublic.mlca.gov.jm/wp-content/uploads/2025/02/The-Jamaica-Constitution-Order-in-Council-1962-updated-to-2024-clean-v-2024.pdf

This independent educational app is not affiliated with the Government of Jamaica and is not legal advice.
