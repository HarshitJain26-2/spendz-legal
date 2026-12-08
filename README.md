# Spendz Legal & Account Website (`spendz-legal`)

Standalone static website for **Spendz** (published by **Harshit Jain**) designed for GitHub Pages hosting.

## Structure
- `index.html` — Landing page
- `privacy/index.html` — Privacy Policy (`/privacy/`)
- `terms/index.html` — Terms of Service (`/terms/`)
- `delete-account/index.html` — Account Deletion Request (`/delete-account/`)
- `assets/styles.css` — Responsive stylesheet

All links use relative paths (`./` and `../`) so the site works seamlessly under a GitHub Pages project base path (`/spendz-legal/`).

## GitHub Pages Deployment Steps
1. Create a new public GitHub repository named `spendz-legal`.
2. Copy the contents of this `legal-site/` folder into the root of `spendz-legal` and commit:
   ```bash
   cd legal-site
   git init
   git add .
   git commit -m "Initial Spendz legal and account deletion pages"
   git branch -M main
   git remote add origin https://github.com/<YOUR_GITHUB_USERNAME>/spendz-legal.git
   git push -u origin main
   ```
3. In GitHub, open the `spendz-legal` repository **Settings -> Pages**.
4. Under **Build and deployment**:
   - **Source:** `Deploy from a branch`
   - **Branch:** `main` / `/ (root)`
5. Click **Save** and wait 1–2 minutes for GitHub Pages to publish.

## Resulting URL Patterns
Replace `<YOUR_GITHUB_USERNAME>` with your GitHub username:
- Privacy Policy: `https://<YOUR_GITHUB_USERNAME>.github.io/spendz-legal/privacy/`
- Terms of Service: `https://<YOUR_GITHUB_USERNAME>.github.io/spendz-legal/terms/`
- Account Deletion: `https://<YOUR_GITHUB_USERNAME>.github.io/spendz-legal/delete-account/`

## Optional: Connecting a Web Form Backend (Delete Account)
Currently `delete-account/index.html` uses an email (`mailto:traksupportforyou@gmail.com`) request flow. If you also want an online submission form, create a Google Form (collecting only the registered email address — never passwords or OTPs) and link it in `delete-account/index.html`.
