# The Value Engineering Toolkit

Free, interactive tools for quantifying business value. Built for AEs, founders, and sales leaders.

**8 tools:** SaaS ROI Calculator, TCO Comparison, Business Case Builder, Sales Cycle Cost Analyzer, Unit Economics Dashboard, Negotiation Prep Calculator, Champion Enablement Scorecard, Value Hypothesis Generator.

## Deploy to Vercel (5 minutes)

### Step 1: Push to GitHub

```bash
# In this directory:
git init
git add .
git commit -m "Initial commit — all 8 tools"

# Create a new repo on github.com (e.g., ve-toolkit), then:
git remote add origin https://github.com/YOUR_USERNAME/ve-toolkit.git
git branch -M main
git push -u origin main
```

### Step 2: Deploy on Vercel

1. Go to [vercel.com](https://vercel.com) and sign in with GitHub
2. Click **"Add New Project"**
3. Import the `ve-toolkit` repo
4. Vercel auto-detects Vite — leave all defaults
5. Click **Deploy**
6. Done. Your toolkit is live at `ve-toolkit.vercel.app`

### Step 3: Custom domain (optional)

1. Buy a domain (Namecheap, Google Domains, etc.)
2. In Vercel dashboard → Project → Settings → Domains
3. Add your domain and follow DNS instructions
4. Vercel auto-provisions SSL

## Local development

```bash
npm install
npm run dev
# Open http://localhost:5173
```

## Build

```bash
npm run build
# Output in /dist — static files, deploy anywhere
```
