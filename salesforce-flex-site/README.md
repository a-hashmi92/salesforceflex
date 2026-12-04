# Salesforce Flex — static website for GitHub Pages

A clean, static rebuild of https://www.salesforceflex.com (previously on Wix) so it can be hosted free on GitHub Pages. No Wix code was copied — the content and design were recreated as plain HTML/CSS.

## What's in here

- `index.html` — Home (hero, newsletter, featured projects)
- `about.html` — About Abdullah Hashmi + expertise
- `what-i-do.html` — Services (Consulting, Implementation, Platform Audit, User Training, Support) + Agile
- `projects.html` — All 8 projects
- `posts/*.html` — One page per project + the Summer '25 insight post
- `insight.html` — Insight / blog index
- `case-studies.html` — 7 downloadable case-study PDFs
- `contact.html` — Contact form + email / LinkedIn
- `styles.css` — Single shared stylesheet
- `assets/images/` — Images downloaded locally (see note below)
- `.nojekyll` — Tells GitHub Pages not to run Jekyll (so files/folders starting with `_` work)

## Host it free on GitHub Pages — step by step

1. **Create a GitHub account** (free) at https://github.com if you don't have one.
2. **Create a new repository** — click `+` → New repository. Name it e.g. `salesforceflex` (or `yourusername.github.io` if you want the site at `https://yourusername.github.io` with no extra path). Set it to **Public**.
3. **Upload these files** — on the new repo page click "uploading an existing file", drag in everything in this folder (including `.nojekyll` and `assets/`), then Commit.
   - Or from a terminal: `git init && git add . && git commit -m "Salesforce Flex site" && git branch -M main && git remote add origin https://github.com/YOURUSERNAME/salesforceflex.git && git push -u origin main`
4. **Turn on Pages** — repo → **Settings** → **Pages** → under "Build and deployment", Source: **Deploy from a branch**, Branch: **main**, Folder: **/ (root)** → Save.
5. **Wait a minute or two**, then visit the URL GitHub shows (e.g. `https://YOURUSERNAME.github.io/salesforceflex/`).

### Use your own domain (salesforceflex.com) — optional

1. In the same **Settings → Pages** screen, set **Custom domain** to `salesforceflex.com` and save. GitHub will show the DNS records you need.
2. At your domain registrar (where you bought salesforceflex.com), add these DNS records:
   - Four **A records** pointing `@` to GitHub Pages IPs: `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - One **CNAME** record for `www` pointing to `YOURUSERNAME.github.io`
   - Remove any old A/CNAME records that pointed to Wix.
3. Back in GitHub Pages settings, tick **Enforce HTTPS** once the certificate is issued (can take up to 24h).
4. Only cancel Wix **after** the new site is live on your domain and you've checked it.

## Forms (important)

GitHub Pages is static, so forms can't submit to Wix. The newsletter form (home) and contact form both use **Formspree**:

1. Create a free account at https://formspree.io and create a form — it will give you an endpoint like `https://formspree.io/f/abc123`.
2. In `index.html` and `contact.html`, replace `YOUR_FORM_ID` in `action="https://formspree.io/f/YOUR_FORM_ID"` with your real form ID (the part after `/f/`).
3. Until you do that, submitting a form will fail — the forms include an HTML comment explaining this.

Formspree's free plan covers a limited number of submissions per month; paid plans allow more.

## Images

All images were downloaded locally into `assets/images/` **except one**:

- **Abdullah's portrait** (`about.html`) — Wix returns **403 Forbidden** for direct download of `93bae5_67ff8519be124ce6ad0b0dfc9ba1cb5e~mv2.jpg`, so that page links to the original Wix URL instead. If it ever stops loading, replace it with your own portrait file saved as `assets/images/portrait-abdullah.jpg` and change the `src` in `about.html` to that path.
- Case-study PDFs are linked to their original Wix static URLs (they are not hosted in this repo).

## Editing

- Text/colours: edit the HTML files directly, and `styles.css` for colours/layout. Main colours: navy `#0B1F3A`, coral `#FF6B5E`.
- To add a project: copy a card in `projects.html` and a file in `posts/`, following the same pattern.
- After any edit, commit/push to `main` and GitHub Pages redeploys automatically in a minute or two.
