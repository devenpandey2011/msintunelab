
# MSIntune Lab — Hugo + PaperMod Starter

A clean, CloudInfra-style tech blog for Intune / Microsoft 365 content.

## One-time setup (Cloudflare Pages — ₹0)

1. **Create a GitHub repo** and upload these files.
2. In **Cloudflare Pages** → *Create a project* → Connect to your repo.
3. Set **Framework** = *Hugo*.
4. **Build command**: `hugo --gc --minify`
5. **Build output directory**: `public`
6. **Environment variables**:
   - `HUGO_VERSION` = `0.129.0` (or latest stable)
   - `HUGO_ENV` = `production`

> This starter uses **Hugo Modules** to pull the PaperMod theme automatically. No submodules required.

7. After the first successful build, add your domain **msintunelab.online**:
   - Cloudflare → *Pages* → your project → *Custom domains* → add `msintunelab.online`
   - Update DNS records as Cloudflare instructs (CNAME to `pages.dev` endpoint).
   - Ensure SSL/TLS is **Full** and **Always Use HTTPS** is on.

## Local preview (optional)
- Install Hugo Extended: https://gohugo.io/getting-started/installing/
- Run:
  ```bash
  hugo mod get
  hugo server -D
  ```

## Writing a post
Create a Markdown file under a section, e.g. `content/intune/autopilot-zero-touch.md` with front matter:
```yaml
---
title: "Windows Autopilot — Zero Touch Setup"
date: 2025-09-28
draft: false
summary: "Step-by-step Autopilot setup with ESP and policy checklist."
tags: ["Intune", "Autopilot"]
categories: ["Intune"]
---
```

## Menus & Sections
Top navigation is preconfigured to mirror CloudInfra's style: Home, Blog, Intune, Microsoft 365, PowerShell, Windows 11, Windows 365, Azure, About, Contact, Privacy.

## Analytics & Comments
- Swap `params.analytics` with your Plausible site id (or set to empty to disable).
- Giscus (GitHub Discussions) is pre-wired but **disabled by default**. Fill `giscus.*` in `config.yml` to enable.

## GitHub Actions (optional alternative to Cloudflare)
If you prefer GitHub Pages, there's a workflow at `.github/workflows/hugo.yml`. Enable it, then set Pages to deploy from `gh-pages` branch.
