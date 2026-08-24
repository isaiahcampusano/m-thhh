# Mary & the Hot Hotty-Hots

A static, responsive replacement for [the band's current Google Sites page](https://www.thehothottyhots.com/). The site is a dependency-light single page built with semantic HTML, CSS, and a small amount of vanilla JavaScript.

Merch site: https://www.maryandthehothottyhots.com/merch?fbclid=IwY2xjawT5pK1wZG9mAWV4dG4DYWVtAjEwAGJyaWQRMUoxcVVPTTZvSGdGT3pZUEJzcnRjBmFwcF9pZBAyMjIwMzkxNzg4MjAwODkyAAEeb58pJ3Bjk37wuk-M4vjjYB2g60GmFw-GSB5mcna1lZthvUmGGigRPpvf65g_aem_J0uvnWQSA-5tQWy-tozfHg

## Preview locally

No installation or build step is required. Open `index.html` directly in a browser, or serve the folder with any static file server. For example:

```sh
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Deploy with GitHub Pages

1. Push the repository to GitHub.
2. Open **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select the `main` branch and `/ (root)` folder, then save.

## Content still needed

The design intentionally uses labeled monogram placeholders rather than hotlinking the current Google Sites images. Add downloadable, licensed band photos and a high-resolution hero image when the band supplies them.

To replace a member placeholder, put an optimized image in `assets/band/` and replace that member's `.member-avatar` block in `index.html` with an image such as:

```html
<img class="member-photo" src="assets/band/mary-sigalas.webp" alt="Mary Sigalas singing on stage">
```

The public Google Calendar embed URL/ID is also still needed. Replace the `.calendar-card` placeholder with the band's public iframe:

```html
<div class="calendar-embed">
  <iframe
    src="PASTE_PUBLIC_GOOGLE_CALENDAR_EMBED_URL_HERE"
    title="Mary & the Hot Hotty-Hots show calendar"
    loading="lazy">
  </iframe>
</div>
```

The existing page currently embeds a Flagpole event search rather than exposing a Google Calendar ID, so the redesigned site links to that listing until the band supplies the correct calendar URL.

## Project structure

```text
.
├── index.html
├── css/style.css
├── js/main.js
└── assets/
    ├── band/
    └── hero/
```

The mailing-list form and featured YouTube video use their existing embeds. The layout is ready for a future shop or news section without adding a framework.
