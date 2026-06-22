# Revanth Reddy Avuthu — Portfolio

A minimal, professional portfolio website built with plain HTML, CSS, and JS.

## 🚀 Deploy to Vercel (step-by-step)

### Step 1 — Push to GitHub

```bash
# In the portfolio folder
git init
git add .
git commit -m "Initial portfolio"

# Create a new repo on github.com, then:
git remote add origin https://github.com/YOUR_USERNAME/portfolio.git
git branch -M main
git push -u origin main
```

### Step 2 — Deploy on Vercel

1. Go to [vercel.com](https://vercel.com) and sign in with GitHub
2. Click **"Add New Project"**
3. Select your `portfolio` repo
4. Keep all defaults — Vercel auto-detects static sites
5. Click **"Deploy"**

Your site will be live at `https://portfolio-xxx.vercel.app` within ~30 seconds.

### Step 3 — Custom domain (optional)

In Vercel → Project → Settings → Domains → add your domain.

## 🛠 Local development

Just open `index.html` in a browser — no build step needed.

## 📁 File structure

```
portfolio/
├── index.html     # All sections
├── style.css      # Design tokens + layout
├── script.js      # Nav + scroll effects
├── vercel.json    # Vercel static config
└── README.md
```

## ✏️ Customizations to make

- Update the GitHub URL in `index.html` (search for `RevanthReddyAvuthu`)
- Add project GitHub links once repos are public
- Add a profile photo if desired (hero section, `.hero-inner`)
