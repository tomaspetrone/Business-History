# Business History: companion website

Static site, no build step and no server code. Upload the contents of this folder to any web host
(GitHub Pages, Netlify, Cloudflare Pages, university server).

Files
- index.html: page layout, styles and the script that renders the content
- data.js: ALL the content (editors, aims and scope, guidelines, review process, announcements, links, social posts).
  Editing this file is how the site is updated; index.html normally does not need to change.
- assets/: logo.png, hero.jpg, conference.jpg (from the journal brand guidelines)

Notes for tech
- Fonts (PT Serif, Open Sans, Kaushan Script) load from Google Fonts. Self-host them if the site must not call third parties.
- The content is drawn by JavaScript from data.js. Many search and AI crawlers do not run JavaScript, so for public
  discoverability the pages should be pre-rendered to plain HTML (a small build script that reads data.js and writes
  static HTML, plus schema.org JSON-LD, sitemap.xml and robots.txt). This is the planned next step.
- Check external links in data.js (links, announcements) after any change on the Taylor & Francis site.
- Contact and email addresses in data.js are written as "name [at] domain" on purpose to limit spam.
# Business-History
