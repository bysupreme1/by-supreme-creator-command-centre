# BY SUPREME Creator Command Centre

A responsive starter website for the BY SUPREME content workflow.

## Run it
- Open `index.html` in a modern browser, or
- Upload the folder contents to a static host such as Netlify Drop, Cloudflare Pages, or GitHub Pages.

## Included
Overview, calendar, idea bank, script studio, voice vault, basic activity analytics, content coach prompt area, client list, publishing queue, social connection placeholders, Buddy integration placeholder, and local export/import.

## Important limitations
This is a front-end starter, not a fully integrated SaaS product:
- Data is stored in the current browser using localStorage. It does not sync between devices or users.
- Voice recordings are stored in browser local storage and can consume significant space. Export backups regularly.
- Scheduling currently saves a plan/queue entry only. It does not publish to TikTok, Instagram, Facebook, or LinkedIn.
- Social OAuth, live analytics, user login, cloud database, and direct AI integration still require secure backend services and platform API approvals.
- Do not put social passwords or secret API keys into this website.

## Recommended next technical phase
Add hosted authentication and database (e.g. Supabase), secure server-side secrets, OAuth integrations for each platform, and a server-side AI endpoint. Confirm each platform's current API permissions and publishing limitations before promising auto-publishing.
