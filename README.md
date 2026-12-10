# RecipeBook React Website

Responsive React + Vite promotional website. It has no login, sign-up, database, or backend.

## Run locally
Install Node.js (LTS), open this folder in VS Code, then run:

```bash
npm install
npm run dev
```

Open the local URL printed by Vite (usually http://localhost:5173).

## Build
Run `npm run build`. Vite creates production files in `dist`.

## Deploy to Vercel
Push the project to GitHub and import it into Vercel. Use:
- Framework preset: Vite
- Build command: `npm run build`
- Output directory: `dist`

The privacy policy is in `public/privacy.html`, so it is copied to the site root and will be available at `https://YOUR-DOMAIN/privacy.html`.

## Important
Check the privacy policy against the actual app and its SDKs/services. Update it if the app uses analytics, ads, crash reporting, cloud sync, recipe APIs, or other data collection.
