# Ai Cartel — Webinar Funnel

Static webinar funnel for the **Ai Cartel** masterclass with Daniel Baturin. Two-page funnel:

- **`index.html`** — Webinar registration page (live link, hero with portrait, WebinarJam embed in modal)
- **`confirmed.html`** — Post-registration confirmation page (Telegram CTA + check inbox)
- **`privacy.html`** + **`terms.html`** — Legal pages (linked from footers)

## Live URL

**[https://aicartel.co](https://aicartel.co)**

## Stack

Pure HTML + CSS + minimal JS. No build step. Deploy by uploading the folder.

- Fonts: Inter + Crimson Text via Google Fonts
- Form: WebinarJam embed (`r0wvkqh8`) inside a custom modal
- Photos: Daniel's HEIC originals converted via `pillow_heif` + `ImageOps.exif_transpose`
- Favicon: AI Cartel square gradient logo (`brand/favicon-*.png` + `.ico`)

## Local dev

```bash
python3 -m http.server 8080
# Open http://localhost:8080/
```

## Deploy (Vercel)

```bash
vercel --prod
```

`vercel.json` is configured with `cleanUrls: true` so URLs drop the `.html` extension.

## File map

```
index.html              Webinar registration (home — /)
confirmed.html          Post-registration       (/confirmed)
privacy.html            Privacy policy          (/privacy)
terms.html              Terms & conditions      (/terms)
vercel.json             Vercel config (cleanUrls + image cache headers)
brand/                  Logo + favicon set
daniel-photos/          Daniel portrait photos
```

## Date

Effective May 17, 2026.

## License

All content © DB Studio LLC.
