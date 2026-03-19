# Octavio Lorenzo Coaching — Website

## Live Site
**Primary:** octaviolorenzo.com  
**Alias:** reachfitlife.com (redirects to primary)

---

## File Structure

```
octavio-site/
├── index.html              ← Homepage
├── netlify.toml            ← Netlify config + redirect rules
├── css/
│   └── main.css            ← All styles (brand variables, layout, components)
├── js/
│   └── main.js             ← Shared JS (nav, scroll animations)
├── images/
│   ├── logo-black.jpg      ← Primary logo (black on white)
│   └── logo-gold.jpg       ← Gold/transparent variant
└── pages/
    ├── about.html          ← About Octavio
    ├── coaching.html       ← Coaching Services
    ├── veterans.html       ← Veterans Program
    ├── resources.html      ← Resource Library + Assessment
    └── book.html           ← Book a Call (TidyCal embed)
```

---

## Deployment: GitHub + Netlify

### Step 1: Push to GitHub
```bash
cd octavio-site
git init
git add .
git commit -m "Initial site build"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/octavio-site.git
git push -u origin main
```

### Step 2: Connect to Netlify
1. Log into netlify.com
2. Click "Add new site" → "Import an existing project"
3. Connect GitHub and select the `octavio-site` repo
4. Build settings: leave blank (static site, no build command)
5. Publish directory: `.` (root)
6. Click "Deploy site"

### Step 3: Add Custom Domain (octaviolorenzo.com)
In Netlify → Site settings → Domain management:
1. Add custom domain: `octaviolorenzo.com`
2. Netlify will give you DNS values — typically:
   - Type: A — Points to: 75.2.60.5
   - Type: CNAME — www → your-site-name.netlify.app

### Step 4: Update DNS in Google Domains / Squarespace
1. Log into your domain registrar (Google Domains was acquired by Squarespace)
2. Go to DNS settings for octaviolorenzo.com
3. Delete existing A records
4. Add the A and CNAME records Netlify provides
5. DNS propagation takes up to 48 hours (usually ~1 hour)

### Step 5: Configure reachfitlife.com redirect
1. In GoDaddy, go to reachfitlife.com DNS settings
2. Add a CNAME record pointing to your Netlify site
3. In Netlify → Domain aliases → Add reachfitlife.com
4. The netlify.toml file handles the 301 redirect automatically

---

## Ongoing Updates

After initial deployment, to update the site:
```bash
# Edit files locally, then:
git add .
git commit -m "Description of changes"
git push
```
Netlify auto-deploys on every push to main. No manual steps needed.

---

## Brand Reference

| Element | Value |
|---------|-------|
| Red | #CC1E1E |
| Gold | #C8960C |
| Black | #080808 |
| White | #F2F2F2 |
| Heading font | Barlow Condensed |
| Body font | Barlow |
| Booking link | https://tidycal.com/octaviolorenzo |
| Assessment | https://reachfitlife2051.github.io/reach-fit-assessments/agency-selfefficacy-assessment.html |
| LinkedIn | https://www.linkedin.com/in/octaviolorenzo/ |

---

## To Update TidyCal Link
In `pages/book.html`, update the `src` attribute of the iframe and the fallback link:
```html
<iframe src="https://tidycal.com/YOUR_LINK" ...>
<a href="https://tidycal.com/YOUR_LINK" ...>
```
