# Fareha Birthday Surprise

Complete mobile-first React + TypeScript birthday website for Fareha, including the Gulaab background music file.

## Run locally
1. Install Node.js 20 or later.
2. Open a terminal in this project folder.
3. Run `npm install`.
4. Run `npm run dev` and open the local URL shown by Vite.

## Production build
Run `npm run build`. The production website is created in `dist/`.

## Deploy to Vercel
- Framework Preset: Vite
- Root Directory: `./`
- Install Command: `npm install`
- Build Command: `npm run build`
- Output Directory: `dist`

Make sure the full project folder is uploaded to the GitHub repository, not only selected files. In particular, keep `src/style.css`, `src/style-additions.css`, `src/main.tsx`, and `public/audio/Gulaab.mp3`.

## Music
The song starts after the visitor taps **Unwrap it**, loops, and can be paused/resumed with the sound control. Browser autoplay restrictions require this first interaction.
