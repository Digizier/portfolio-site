# CLAUDE.md — Digizier Portfolio Site

## Project Overview
Personal portfolio for **Nadir Habib**, founder of **Digizier**.
Single-page HTML/CSS/JS site based on the [vCard template by codewithsadee](https://github.com/codewithsadee/vcard-personal-portfolio) (MIT license).
Deployed on Vercel via GitHub push.

---

## Brand Identity
| Field | Value |
|---|---|
| Name | Nadir Habib |
| Brand | Digizier |
| Tagline | All In One Open Marketing Platform |
| Title | Performance Marketer & AI Agent Developer |
| Location | Karachi, Pakistan |
| Email | info@digizier.com |
| Phone / WhatsApp | +923222685868 |
| Website | https://digizier.com |
| YouTube | https://www.youtube.com/@Digizier |
| LinkedIn | https://www.linkedin.com/in/habib-nadir/ |
| Fiverr | https://www.fiverr.com/s/38rwkwL |
| Upwork | https://www.upwork.com/freelancers/~01b5235bf28b7d4ee0 |
| Brand Color | #ffc107 (golden yellow) |
| Dark Color | #1a1a1a / #32373c |

---

## Tech Stack
- **HTML5 / CSS3 / Vanilla JavaScript** — no framework, no build step
- **Ionicons 5.5.2** via unpkg CDN (YouTube, LinkedIn, WhatsApp, download-outline icons)
- **Google Fonts**: Poppins (300, 400, 500, 600)
- **EmailJS Browser SDK v4** — contact form (no backend needed)
- **Vercel** — static hosting (auto-deploy from GitHub)

---

## File Structure
```
Portfolio-site/
├── index.html              Main portfolio (About, Resume, Portfolio, Contact)
├── cv.html                 Printable CV — open in Chrome, Print → Save as PDF
├── CLAUDE.md               This file
├── .gitignore              Excludes .env, OS files, node_modules
├── .env.example            Documents all API keys needed
├── LICENSE                 MIT (original template)
├── README.md               Original template readme
└── assets/
    ├── css/
    │   └── style.css       All styles (template + custom: CV btn, WhatsApp float, etc.)
    ├── js/
    │   └── script.js       All JS (template + EmailJS contact form handler)
    ├── cv/
    │   ├── .gitkeep        Keeps folder tracked in git
    │   └── nadir-habib-resume.pdf  ← YOU must add this (save cv.html as PDF)
    └── images/
        ├── my-avatar.jpg   ← YOU must add this (your professional headshot)
        ├── project-1.jpg   ← Replace with real project screenshots
        ├── project-2.png
        ├── ...             (project-1 through project-9)
        ├── avatar-1.png    Client testimonial photos (or keep defaults)
        ├── ...
        ├── logo-1-color.png  Platform/tool logos (Meta, Google, GA4, GTM, etc.)
        ├── ...
        └── icon-*.svg      Service section icons
```

---

## Custom Features Added (beyond the template)
1. **WhatsApp floating button** — fixed bottom-right, green (#25D366), links to wa.me/923222685868
2. **Download CV button** — golden button in sidebar, downloads `assets/cv/nadir-habib-resume.pdf`
3. **EmailJS contact form** — sends emails without a backend server
4. **Updated social icons** — YouTube, LinkedIn, Fiverr (inline SVG), Upwork (inline SVG), WhatsApp
5. **Karachi, Pakistan** Google Maps embed on Contact page
6. **Blog section removed** — only 4 nav tabs: About, Resume, Portfolio, Contact
7. **Real content** — bio, 4 services, 8 skills, 9 portfolio projects, 4 testimonials

---

## APIs & External Services

### EmailJS (Required for contact form)
- **Dashboard:** https://dashboard.emailjs.com/
- **Free tier:** 200 emails/month
- **Keys needed:** Public Key, Service ID, Template ID

**Setup steps:**
1. Create account at emailjs.com
2. Add an email service: Email Services → Add Service → Gmail (recommended)
3. Create a template: Email Templates → Create Template
   - Subject: `New message from {{from_name}} — Digizier Portfolio`
   - Body: Include `{{from_name}}`, `{{from_email}}`, `{{message}}`
4. Copy your **Public Key**: Account → API Keys
5. In `index.html` (line ~43): replace `YOUR_EMAILJS_PUBLIC_KEY`
6. In `assets/js/script.js` (near bottom): replace `YOUR_SERVICE_ID` and `YOUR_TEMPLATE_ID`

### Google Maps
- Contact page uses a free iframe embed for Karachi, Pakistan
- No API key required

---

## Placeholders to Replace
Before going live, replace these in the code:

| Placeholder | File | What to put |
|---|---|---|
| `YOUR_EMAILJS_PUBLIC_KEY` | index.html ~line 43 | Your EmailJS Public Key |
| `YOUR_SERVICE_ID` | assets/js/script.js | Your EmailJS Service ID |
| `YOUR_TEMPLATE_ID` | assets/js/script.js | Your EmailJS Template ID |
| `my-avatar.jpg` | assets/images/ | Your professional headshot |
| `nadir-habib-resume.pdf` | assets/cv/ | PDF saved from cv.html |
| Project images | assets/images/project-*.* | Real project screenshots/mockups |
| Education names | index.html (Resume section) | Verify/update institution names |

---

## How to Generate the CV PDF
1. Open `cv.html` in **Google Chrome**
2. Click the yellow "Save as PDF" button at the top
3. Chrome Print dialog opens → Destination: **Save as PDF**
4. Set margins to **None** or **Minimal**
5. Enable **Background graphics** (for colors to print)
6. Click **Save** → save to `assets/cv/nadir-habib-resume.pdf`

---

## Local Development
No build process. Edit files directly.
- Use **VS Code Live Server** extension for hot-reload preview
- Open `index.html` in browser directly (note: EmailJS won't work without a server)

---

## Deployment
1. Create a GitHub repo named `portfolio-site`
2. Push this directory: `git push -u origin main`
3. Go to [vercel.com/new](https://vercel.com/new)
4. Import GitHub repo → Framework: **Other** (static site)
5. Build command: leave empty
6. Output directory: `.` (root)
7. Click **Deploy**
8. (Optional) Add custom domain in Vercel → Settings → Domains → add `nadir.digizier.com` or similar

---

## Git Workflow
```bash
# Make changes, then:
git add .
git commit -m "describe your change"
git push
# Vercel auto-deploys on push to main
```
