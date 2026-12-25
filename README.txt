RYN — PHASE 04 / DECAP CMS (FREE-FIRST)

WHAT THIS PACKAGE DOES
- Adds Decap CMS at /admin/ for visual editing.
- Adds content files for the homepage/About/gallery, Discipline Diaries, Journal and Creations.
- The public site reads those JSON files and renders published items.
- Images uploaded in the CMS are committed into assets/uploads in your Git repository.
- No Supabase, paid database or service-role key is required.

IMPORTANT: THIS PACKAGE IS PREPARED, NOT YET CONNECTED
To make login and publishing work, you must create a GitHub repository and connect your Netlify site to it. The CMS config currently contains placeholders for the repository and Netlify URL. Do not deploy it before replacing those placeholders.

SETUP (ONE-TIME)
1. Create/sign in to a GitHub account at https://github.com/.
2. Create a NEW empty repository named ryn-website. Keep it private if you prefer.
3. Upload the CONTENTS of this ryn-v3 folder to the repository root (index.html, styles.css, script.js, admin/, content/, assets/). Commit to the main branch.
4. In Netlify, open your existing RYN site and connect it to the GitHub repository (Project configuration / Build & deploy / Continuous deployment; labels may vary). Set production branch to main. Leave build command blank and publish directory as the repository root.
5. Open admin/config.yml in GitHub and edit: backend.repo to YOUR_GITHUB_USERNAME/ryn-website; site_url and display_url to your exact Netlify URL. Commit the change.
6. In Netlify, open your site's OAuth / Authentication providers settings. Install a GitHub provider. If asked to create a GitHub OAuth App, use your Netlify site URL as Homepage URL and https://api.netlify.com/auth/done as Authorization callback URL. Keep the client secret inside Netlify only. Never put it in this repository.
7. In GitHub OAuth App settings, grant the minimum repository access needed for the CMS and keep your own GitHub account as the only repository writer. The Decap GitHub backend requires the editor to have push access to the repo.
8. Wait for Netlify's deploy to finish. Visit https://YOUR-SITE-NAME.netlify.app/admin/ and sign in with the GitHub account that has repository write access.

HOW TO USE THE CONTROL ROOM
- Site & About: edit hero copy, About paragraphs, gallery images, contact email and section introductions.
- Discipline Diaries: add/remove/reorder chapters, descriptions, YouTube links, cover images and visibility.
- Journal: create entries, write full notes, and toggle public visibility.
- Creations: manage projects, images, links and visibility.
- Save in Decap to commit changes. Netlify automatically deploys the updated site.

SECURITY / HONEST LIMITATIONS
- The /admin route is not a secret URL. Security comes from GitHub OAuth and repository permissions, not obscurity.
- Do not share your GitHub password, OAuth client secret, or personal access token.
- GitHub backend editors need write access to the repository. Keep the repo private and only grant access to yourself.
- Netlify Git Gateway is intentionally NOT used: Netlify documents it as deprecated for new configurations. This package uses Decap's GitHub backend and Netlify's OAuth provider instead.
- The CMS content files are public because the public website reads them. Never put private diary drafts or personal secrets in them. Use the CMS visibility toggle for content that should not appear on the public site; drafts are still stored in the private Git repository.
- This is a static site. Each CMS save commits to main and triggers a Netlify deploy. It is not a live database.
- YouTube links are opened externally; videos are not uploaded to this site.

FREE COST MODEL
Decap CMS is open-source. GitHub and Netlify have free tiers suitable for a small personal site, subject to their current limits and terms. No paid Decap plan is required.

IF YOU ONLY HAVE THE OLD MANUAL-DEPLOY NETLIFY SITE
Connecting GitHub is required for Decap to save changes. A manual ZIP upload alone cannot receive CMS commits. Do not delete your existing live site; connect the repository to that same Netlify site.

Useful documentation:
- https://decapcms.org/docs/github-backend/
- https://decapcms.org/docs/configure-decap-cms/
- https://docs.netlify.com/manage/security/secure-access-to-sites/oauth-provider-tokens/
