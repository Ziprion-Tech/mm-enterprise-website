# M&M Enterprise — Digital Marketing Website

One-page portfolio website for **M&M Enterprise** ("Grow Together"), built from the
*M&M Enterprise Digital Marketing Portfolio* PDF. Plain HTML/CSS/JS, no build step.

## Sections
Hero · Stats (6 years, 18 brands, 9 sectors, 5 services) · About · Services ·
Clients (filterable by category) · Process (Discover → Grow) · Contact.

The enquiry form opens WhatsApp (+91 79806 54010) with the message pre-filled, so
no server or email service is needed.

## Service detail pages
`services/seo.html`, `social-media-management.html`, `google-ads.html`, `meta-ads.html`,
`google-business-profile.html`: overview, what's included, process, clients, FAQ and enquiry form.

Photos are free Unsplash images loaded from images.unsplash.com.

## Files
```
index.html
css/style.css
js/main.js
assets/logo-white.png          full logo (footer)
assets/logo-white-compact.png  logo without tagline (nav)
assets/logo-hero.jpg           gold 3D logo (hero image, social preview)
assets/favicon.png, apple-touch-icon.png
```

## Run locally
```
python -m http.server 8080
```
Then open http://localhost:8080 — or just double-click `index.html`.

## Deploy
Upload the folder as-is to Vercel, Netlify or GitHub Pages.

---

## Credits

**Developed by [Ziprion](https://ziprion.com)** — Kolkata, India  
📩 support@ziprion.com · 🌐 [ziprion.com](https://ziprion.com)
