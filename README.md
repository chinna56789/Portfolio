# Vinay Kumar Gosula – Portfolio

Single-file static site (no build step). The avatar is embedded in index.html; assets/avatar.png is a copy for reuse.

## Before you publish
1. Add your resume PDF next to index.html named exactly: Vinay_Kumar_Gosula_Resume.pdf
2. Project GitHub buttons are disabled placeholders. In index.html, replace each
   <a class="btn" aria-disabled="true">GitHub — link not configured</a>
   with <a class="btn" href="YOUR_REPO_URL" target="_blank" rel="noopener">GitHub</a>
3. The contact form opens the visitor's email app (no backend configured).

## Run locally
Open index.html in a browser, or run: python3 -m http.server 8000

## Deploy
GitHub Pages: push index.html, the resume PDF and assets/ to your repo (e.g. chinna56789/Portfolio), then Settings > Pages > Deploy from branch (main, / root).
Vercel: import the repo or run `npx vercel` in this folder (framework: Other, no build command).
