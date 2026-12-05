# Ardine & Yami — Website

Static site: HTML, CSS and JavaScript. No build step. `index.html` is the homepage.

## Deploy on Vercel

**Option A — Vercel CLI (needs Node.js 18+ installed)**
1. Open a terminal in this folder.
2. Run `npx vercel` and log in when asked.
3. Answer the questions: set up and deploy → yes; framework preset → Other; build command → leave empty; output directory → `.`
4. When the preview link works, run `npx vercel --prod` to publish.

**Option B — GitHub + Vercel (no terminal)**
1. Create a new repository on github.com and upload every file. All files sit at the top level (no folders); upload `upload-1` first, then `upload-2`, because GitHub accepts at most 100 files per upload.
2. On vercel.com choose Add New → Project → import that repository.
3. Framework preset: Other. Build command: empty. Output directory: `.` → Deploy.

## Connect www.ardineandyami.com
In the Vercel project: Settings → Domains → add `ardineandyami.com` and `www.ardineandyami.com`.
Vercel then shows the DNS records to add at your domain registrar (usually an A record for the root domain and a CNAME for `www`). Add them exactly as shown; it can take a few minutes to a few hours to go live.

## Updating jobs later
Job listings are inside the page code. Ask Claude to update the design, then rebuild and redeploy this folder.

## Notes
- The application, CV, employer and contact forms do not send anywhere yet. Connect them to a form service (e.g. Formspree) before relying on them.
- Some country photos load from Wikipedia when the page opens; replace them with your own photos when available.
- Legal pages (privacy, terms, cookies) still contain placeholder text and should be completed before launch.
