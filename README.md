# Consulting website

A static landing page for an independent consulting business. No build step and no dependencies.

## Files

- `index.html`: page markup
- `styles.css`: all styling
- `vercel.json`: Vercel configuration (clean URLs and basic security headers)

## Deploy on Vercel

1. In Vercel, choose **Add New > Project** and import this repository.
2. Leave **Framework Preset** as **Other**. Leave the build command and output directory empty.
3. Click **Deploy**.

Every push to `main` redeploys automatically.

## Preview locally

Open `index.html` in a browser, or run `npx vercel dev`.

## Before going live

Replace the bracketed placeholders in `index.html`: the testimonial, the client attribution, and the phone, email and location details. "Marlowe Advisory" is a working name.
