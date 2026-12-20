# Coronation — official website (GitHub Pages)

Static site, no build step: `index.html`, `devlog.html`, `style.css`, `images/` (94 devlog screenshots, WebP).

## Deploy on GitHub Pages

1. Sign in to GitHub, create a **public** repository (e.g. `coronation-website`). For a user site at `<username>.github.io`, name it exactly `<username>.github.io`.
2. Upload/push the contents of this folder to the repo root (`index.html` must be at root).
3. Repo **Settings → Pages → Build and deployment**: Source = *Deploy from a branch*, Branch = `main`, folder = `/ (root)`. Save.
4. Site goes live in ~1–10 minutes at `https://<username>.github.io/<repo>/` (or `https://<username>.github.io/` for a user site).
5. Updates: push changes; Pages republishes automatically.

Free on GitHub Free for public repos. Limits: 1 GB published site, 100 GB/month soft bandwidth. This site is well under both.

## Custom domain: coronationgame.com

1. In repo **Settings → Pages → Custom domain**, enter `coronationgame.com` first (before touching DNS, to prevent domain takeover), and save. This creates a `CNAME` file in the repo.
2. At the domain registrar's DNS settings:
   - Apex `coronationgame.com`: four A records → `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - Optional IPv6 AAAA records → `2606:50c0:8000::153`, `2606:50c0:8001::153`, `2606:50c0:8002::153`, `2606:50c0:8003::153`
   - `www` CNAME record → `<username>.github.io`
3. Wait for DNS propagation (up to 24 h), then tick **Enforce HTTPS** in Settings → Pages once available.
4. Note: check where coronationgame.com is currently registered/hosted and whether the domain registration is still active before switching DNS.

## To finish later

- Email signup: form is a disabled placeholder (GitHub Pages has no backend). Wire it to a form service (e.g. Formspree, Buttondown, Mailchimp embed) when chosen.
- Devlog content generated from the Drive marketing queue (`posts_edited.json`, 94 posts renumbered 2026-12-20).
