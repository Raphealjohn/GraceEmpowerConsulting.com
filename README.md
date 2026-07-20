# GraceEmpowerConsulting.com

Professional website for **GraceEmpower Consulting** — leadership coaching and culture consulting.

Live site (once deployed): **https://graceempowerconsulting.com**

## How this repository works

Everything is triggered through GitHub. Pushing to the `main` branch runs the pipeline in
`.github/workflows/deploy.yml`, which:

1. **Validates** every HTML page (broken markup blocks the deploy), then
2. **Deploys** the `site/` folder to GitHub Pages, which serves the live website on the
   custom domain `graceempowerconsulting.com`.

No servers to manage, no hosting bill — GitHub Pages hosts the site for free with HTTPS.

## Folder structure

```
GraceEmpowerConsulting.com/
├── .github/
│   └── workflows/
│       └── deploy.yml        # CI/CD: validate + deploy on every push to main
├── site/                     # ← the website itself (this folder is what gets published)
│   ├── index.html            # Home
│   ├── services.html         # Services
│   ├── about.html            # About
│   ├── contact.html          # Contact + consultation form
│   ├── 404.html              # Custom "page not found"
│   ├── CNAME                 # Tells GitHub Pages to use the custom domain
│   ├── robots.txt            # Search-engine directives
│   ├── sitemap.xml           # Sitemap for search engines
│   └── assets/
│       ├── css/styles.css    # All styling (brand tokens at the top of the file)
│       ├── js/main.js        # Mobile nav, scroll reveal, footer year
│       └── img/              # Logo and favicon (SVG)
├── docs/
│   ├── SETUP.md              # One-time setup: GitHub, GoDaddy DNS, contact form
│   └── CONTENT-GUIDE.md      # How to edit text, photos, and brand colors
└── README.md
```

## Making changes

Edit any file in `site/`, commit, and push to `main`. The site redeploys automatically in
about a minute. See `docs/CONTENT-GUIDE.md` for a non-technical editing guide.

## First-time setup

Follow `docs/SETUP.md` — it covers creating the GitHub repository, enabling GitHub Pages,
pointing the GoDaddy domain at the site, and activating the contact form.
