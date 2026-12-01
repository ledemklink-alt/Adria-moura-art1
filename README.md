# Adria Moura — Structured Artist Archive & Catalogue

A structured, trilingual (`EN` / `DE` / `PT`) static website for Brazilian-German visual artist **Adria Moura**, built from the complete text, exhibition history, press archive, and all 121 available photographs and scans on [adriamoura.blogspot.com](https://adriamoura.blogspot.com/).

## Contents Structured

| Section | Count & Scope |
|---|---|
| **Hero & Biography (`#about`)** | Full 4-paragraph artist statement in German, English, and Portuguese; portrait (`Profile1`) and studio photograph (`Image36`); structured facts (origin in Coromandel, Minas Gerais; studio in Pulheim-Brauweiler near Cologne). |
| **Works (`#works`)** | **64 catalogued works** (`2005–2024`): **58 colored-pencil drawings on paper** and **6 sculptures** in Corten and stainless steel, filterable by medium and decade with instant search and high-resolution lightbox. |
| **Exhibitions (`#exhibitions`)** | **50 de-duplicated exhibitions** (`2010–2026`): **11 solo exhibitions** and **39 group exhibitions** across Germany, Austria, Hungary, and the USA (including MoMA Social Dada 2025 & ARTe Dortmund 2026). |
| **Moments (`#moments`)** | **19 photographic stories** (`2010–2025`) from vernissages, consular handovers, TV Rede Record (*Conexão Alemanha*), Art Market Budapest, and the participatory installation *Wünsche* with 200 children. |
| **Press & Archive (`#press`)** | Full text of Jürgen Kisters' *Kölner Stadt-Anzeiger* review (*„Tausend Striche für einen bunten Vogel“*, 14.10.2011), **15 newspaper & catalogue scans**, and all **11 chronological Blogger posts** (`2021–2025`). |

## Project Layout

```text
adria-moura-site/
├── index.html               # Semantic HTML5 entry point + Person JSON-LD
├── css/index.css            # Design system ("colored-pencil precision")
├── js/app.js                # Trilingual UI, filters, search, timeline, accessible lightbox
├── data/
│   ├── raw.json             # Raw scrape of widgets, posts, and image metadata
│   ├── content.json         # Structured single source of truth
│   └── content.js           # Offline / file:// bundle (window.CONTENT)
├── assets/img/
│   ├── large/*.webp         # 121 full-resolution WebP images (up to 1800px)
│   └── thumb/*.webp         # 121 responsive 640px WebP thumbnails
└── scripts/
    ├── extract.py           # Step 1: scrape Blogger widgets + feed & download images
    ├── build_content.py     # Step 2: parse captions, curate CV/moments/press -> content.json
    ├── serve.py             # Dual-stack HTTP/1.1 Keep-Alive local preview server
    └── verify_site.py       # Automated static + Pillow + Playwright E2E verification suite
```

## Local Preview & Rebuilding Data

```bash
# Serve locally on http://localhost:8123 (HTTP/1.1 Keep-Alive)
python3 scripts/serve.py 8123

# Re-harvest blog (use --force to re-download images) and rebuild structured JSON
python3 scripts/extract.py
python3 scripts/build_content.py

# Run automated data + Playwright verification
python3 scripts/verify_site.py
```

## Hosting on GitHub Pages (`www.adria-moura-art.com`)

1. **GitHub Pages Workflow**: `.github/workflows/pages.yml` and `.nojekyll` are pre-configured. Every push to `main` deploys automatically to **https://ledemklink-alt.github.io/adria-moura-art/**.
2. **Custom Domain (`www.adria-moura-art.com`)**:
   - Register `adria-moura-art.com` with any domain registrar (e.g., Cloudflare, IONOS, Strato, Namecheap).
   - Add DNS records at your registrar:
     - `CNAME` record: `www` → `ledemklink-alt.github.io`
     - Four `A` records for apex `@` (`adria-moura-art.com`): `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - Rename `CNAME.example` to `CNAME` (or enter `www.adria-moura-art.com` under **Settings → Pages → Custom domain**) and check **Enforce HTTPS**.

## Copyright Notice

All artworks, photographs, press clippings, and artist statements are **© Adria Moura** (*Urheberrecht / Kopierschutz*, originally published at [adriamoura.blogspot.com](https://adriamoura.blogspot.com/)). Public redistribution or deployment requires the artist's permission.
