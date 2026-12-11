# YAGAMI — portfolio starter

Responsive React + Vite implementation of the current YAGAMI Figma concept.

## Run locally

```bash
npm install
npm run dev
```

Production build:

```bash
npm run build
npm run preview
```

## Structure

- `src/App.jsx` — page sections, interactions, translations and cloud parallax.
- `src/styles.css` — visual system, responsive layout, motion and themes.
- `public/images/clouds/` — five matching-canvas cloud layers used in Method and Contact.
- `public/images/projects/` — add your project preview images here.

## Add project images

Put your files in `public/images/projects/` (suggested: `digital-experience.webp`, `visual-identity.webp`, `web-platform.webp`). The project cards currently use abstract preview panels until real images are supplied. Replace the preview markup in `src/App.jsx` when ready.

## Before launch

- Replace `hello@yagami.studio` with your real email.
- Update the location copy if needed.
- Add Telegram/social links when you decide which accounts to publish.
- Add real project case-study content and images. The current case cards open intentionally generic modal placeholders.

Cloud PNGs are 1141×1379 and share a common canvas. Parallax is subtle and responds to pointer movement; respect `prefers-reduced-motion`.
