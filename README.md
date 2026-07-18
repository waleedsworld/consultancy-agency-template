# Consultancy Agency Template

A clean, generic **immigration / education / consultancy agency website
template** — a static multi-page starter you can rebrand for your own firm.
It ships as a plain HTML/CSS/JS site with **no build step and no backend**, so
you can open it, edit the copy, drop in your assets, and deploy anywhere that
serves static files.

> This is a **generic starter template**. It is **not** affiliated with,
> derived from, or endorsed by any real company. All names, copy, contact
> details, logos, avatars, and photos in this repo are **neutral placeholders**
> intended to be replaced. See [`NOTICE`](NOTICE) for third-party asset notes.

## What's inside

```
index.html                 Home page (hero, services, about, testimonials,
                           destinations, blog teaser, footer)
About/About.html           About page
services/services.html     Services listing
blog/blog.html             Blog listing
contact/contact.html       Contact page (form + office details)
css/                       Bootstrap + template stylesheets
js/                        Swiper, GSAP, and other front-end scripts
fonts/                     Icon + web fonts
images/                    Placeholder imagery, icons, and shapes
logo-primary.png           Placeholder wordmark
logo-mark.png              Placeholder square logo / favicon
destination-1..4.png       Placeholder destination tiles
about-1..3.webp            Placeholder about-section images
slide1/2/4.jpg             Placeholder hero / feature images
```

## Quick start

Any static file server works. With Python installed:

```bash
# from the repo root
python3 -m http.server 6794
```

Then open <http://localhost:6794>. (Use a server rather than opening
`index.html` directly so that root-relative asset paths like `/logo-mark.png`
resolve.)

Deploy the folder as-is to GitHub Pages, Netlify, Cloudflare Pages, Vercel, or
any static host.

## Customize it

Search-and-replace the placeholders, then swap the images.

### Replace-these-placeholders checklist

- [ ] **Brand name** — replace `Northwind Consultants` /
      `Northwind Migration & Education` everywhere with your company name.
- [ ] **`<title>` and meta description** — set per page in each `*.html` head.
- [ ] **Logo** — replace `logo-primary.png` (wordmark) and `logo-mark.png`
      (square mark / favicon) with your own artwork (keep the filenames, or
      update the `<img>`/`<link rel="icon">` references).
- [ ] **Email** — replace `hello@example.com`.
- [ ] **Phone** — replace `+1 (555) 010-0199` and the `tel:+15550100199` links.
- [ ] **Address / offices** — replace `123 Example Street…` and
      `456 Sample Avenue…`, and the office labels in the footer/contact page.
- [ ] **Social links** — every social icon currently points to `#`; set your
      real Facebook / Instagram / LinkedIn / X / YouTube / WhatsApp URLs.
- [ ] **Services** — rewrite the service titles and descriptions.
- [ ] **Destinations** — rename `Destination One…Four` and replace the
      `destination-1..4.png` tiles with your own imagery.
- [ ] **Testimonials** — replace the placeholder quotes, names
      (`Alex Carter`, `Jordan Lee`, …) and the avatar images
      (`images/thumb-*.png`, `images/h1-test-*.webp`).
- [ ] **About story** — replace the `[Company Name]` / `[year]` placeholder copy.
- [ ] **Blog posts** — replace the sample post titles, dates, and thumbnails
      (`images/blog-thumb-*.webp`).
- [ ] **Contact map** — the contact page map embed is set to `about:blank`;
      drop in your own map embed (e.g. OpenStreetMap or Google Maps iframe).
- [ ] **Contact form** — the form has no backend wired up. Point it at your own
      handler (Formspree, Netlify Forms, your API, etc.).

### Optional: environment

The template is fully static and needs no environment variables. If you wire the
contact form to a hosted form service, copy `.env.example` to `.env` and fill in
your endpoint (or configure it directly in your host).

## License / assets

The layout is provided as a generic starter. Bundled third-party libraries under
`css/` and `js/` (Bootstrap, Swiper, GSAP, and others) remain under their own
respective licenses. Placeholder images are simple generated graphics — replace
them with your own licensed assets before going live.
