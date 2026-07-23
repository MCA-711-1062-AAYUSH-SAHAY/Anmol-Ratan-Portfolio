# Personal Portfolio Website

A dark-themed, responsive portfolio site built with plain HTML, CSS, and JavaScript (no frameworks, no build step).

## Pages
- `index.html` — Home (hero section with photo, intro, socials, CV download)
- `about.html` — About
- `skills.html` — Skills
- `portfolio.html` — Portfolio / Projects
- `contact.html` — Contact (static form, no backend)

## Structure
```
portfolio/
├── index.html
├── about.html
├── skills.html
├── portfolio.html
├── contact.html
├── assets/
│   ├── css/style.css
│   ├── js/script.js
│   ├── images/profile.png   ← your photo (already added)
│   └── files/                ← put your CV.pdf here
└── README.md
```

## Before you deploy — customize these
Search each HTML file for the following placeholders and replace with your real details:
- `Your Name` — appears in the hero, about, and footer sections
- `you@example.com` — email address (index/about/contact pages)
- `+91 00000 00000` — phone number (contact.html)
- Social links `href="#"` in `index.html` — point to your real profiles
- Project cards in `portfolio.html` — replace with your real projects (and swap the placeholder thumbnails for screenshots if you'd like)
- Add your resume as `assets/files/CV.pdf` so the "Download CV" button works

## Deploy to GitHub Pages

1. **Create a repository**
   - Go to https://github.com/new
   - Name it anything, e.g. `my-portfolio` (or `<your-username>.github.io` if you want it at the root of your GitHub domain)
   - Keep it Public, don't initialize with a README (we already have one)

2. **Upload the files**
   - Easiest way (no git needed): open your new repo → **Add file → Upload files** → drag in everything from this folder (keeping the `assets` folder structure intact) → **Commit changes**
   - Or with git from your computer:
     ```bash
     cd portfolio
     git init
     git add .
     git commit -m "Initial portfolio site"
     git branch -M main
     git remote add origin https://github.com/<your-username>/<repo-name>.git
     git push -u origin main
     ```

3. **Turn on GitHub Pages**
   - In the repo, go to **Settings → Pages**
   - Under "Build and deployment", set **Source** to `Deploy from a branch`
   - Set **Branch** to `main` and folder to `/ (root)` → **Save**

4. **Visit your site**
   - GitHub will give you a URL, usually:
     `https://<your-username>.github.io/<repo-name>/`
   - It can take 1–2 minutes to go live the first time. Refresh the Pages settings page to see the link once it's ready.

5. **Updating later**
   - Just upload/commit new changes to the same branch — GitHub Pages redeploys automatically within a minute or two.

## Notes
- The contact form is static (front-end only) — it shows a confirmation message but doesn't actually send email. To make it functional, connect it to a service like Formspree or Getform (both offer free tiers and just need a form `action` URL, no backend code required).
- The site is fully responsive, with a mobile nav menu (hamburger) below 700px width.
