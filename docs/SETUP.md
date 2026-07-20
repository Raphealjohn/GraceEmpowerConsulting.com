# One-time setup guide

Three steps stand between this folder and a live website: publish the repository to
GitHub, enable GitHub Pages, and point your GoDaddy domain at it. Budget ~20 minutes,
plus up to an hour for DNS to propagate.

---

## 1. Create the GitHub repository and push

1. Sign in at https://github.com and click **New repository**.
2. Name it exactly: `GraceEmpowerConsulting.com`
3. Leave it **empty** (no README, no .gitignore — this folder already has them).
4. On your computer, from inside this project folder, run:

```bash
git remote add origin https://github.com/YOUR_USERNAME/GraceEmpowerConsulting.com.git
git push -u origin main
```

(Replace `YOUR_USERNAME` with your GitHub username. Git will prompt you to sign in.)

The push automatically triggers the pipeline in `.github/workflows/deploy.yml`. You can
watch it under the repository's **Actions** tab. The first run's deploy step will wait
until you finish step 2.

## 2. Enable GitHub Pages

1. In the repository, go to **Settings → Pages**.
2. Under **Build and deployment → Source**, choose **GitHub Actions**.
3. Under **Custom domain**, enter `graceempowerconsulting.com` and save.
   (The `site/CNAME` file already matches this.)
4. Once DNS is set up (step 3), check **Enforce HTTPS**.

If the first workflow run failed while waiting, open the **Actions** tab and click
**Re-run all jobs** — or just push any small change.

## 3. Point the GoDaddy domain at GitHub Pages

In GoDaddy: **My Products → your domain → DNS → Manage DNS**. Set these records:

| Type  | Name | Value              | TTL     |
|-------|------|--------------------|---------|
| A     | @    | 185.199.108.153    | Default |
| A     | @    | 185.199.109.153    | Default |
| A     | @    | 185.199.110.153    | Default |
| A     | @    | 185.199.111.153    | Default |
| CNAME | www  | YOUR_USERNAME.github.io | Default |

Notes:

- **Delete** any existing A record for `@` that points elsewhere (GoDaddy "parked"
  records are common) and any conflicting CNAME for `www`.
- **Do not touch MX records** — those run your professional email. Leaving them alone
  means email keeps working exactly as it does today.
- Propagation usually takes minutes but can take up to 48 hours. You can check progress
  at https://www.whatsmydnschecker.com or by visiting the domain.
- After DNS resolves, return to **Settings → Pages** and enable **Enforce HTTPS**.
  GitHub provisions a free SSL certificate automatically.

## 4. Activate the contact form (2 minutes)

The contact page posts to Formspree, a free form service for static sites:

1. Create a free account at https://formspree.io using your professional email address.
2. Create a new form; copy the endpoint it gives you (e.g. `https://formspree.io/f/abcdwxyz`).
3. In `site/contact.html`, replace `YOUR_FORM_ID` in the form's `action` attribute.
4. Commit and push — the site redeploys and form submissions arrive in your inbox.

Until then, the "Email us directly" link on the contact page works out of the box.

## 5. Verify

- https://graceempowerconsulting.com loads with a padlock (HTTPS)
- https://www.graceempowerconsulting.com redirects to the main domain
- All four pages and the mobile menu work on a phone
- A test submission of the contact form arrives in your inbox

---

## Ongoing: how deploys work

Any push to `main` triggers **validate → deploy** automatically. If a page has broken
HTML, the deploy is blocked and the Actions tab shows exactly which file and line to fix.
You can also trigger a manual deploy from **Actions → Deploy website → Run workflow**.
