# Quizly — Frontend Quiz Platform

Responsive, keyboard-accessible quiz app for HTML, CSS, JavaScript and Git/Web.

## Files
- `index.html` — semantic app shell and SEO/social metadata
- `css/styles.css` — responsive design, matching the supplied teal/coral visual style
- `js/data.js` — separated question bank (20 questions per category, 5 per level)
- `js/app.js` — demo sign-in, navigation, timer, keyboard controls, scoring and answer review
- `assets/` — logo, favicon, Apple touch icon and Open Graph image
- `robots.txt`, `sitemap.xml`, `site.webmanifest` — search crawler and install metadata

## Run
Open `index.html`, or run `python -m http.server 8080` and visit `http://localhost:8080`.

## Deploy
Upload/import this folder as a static Vercel project. No build command is required; root is the output directory.

## Important
Sign-in/account creation is a front-end demo only. It does not create secure accounts or send passwords to a server. Scores are saved in browser localStorage. Connect a real authentication/database service for production accounts and cross-device syncing. Update canonical/OG URLs and sitemap if the domain changes.
