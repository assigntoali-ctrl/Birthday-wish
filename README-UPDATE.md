# Fareha Birthday Surprise — music and finale update

This update uses the uploaded `Gulaab.mp3` as the actual background track.

## Apply this update to the existing repository

Copy the files from this update into the matching paths in the existing project:

- Replace `src/main.tsx`
- Replace `index.html`
- Add `src/style-additions.css`
- Add `public/audio/Gulaab.mp3`

Do not delete or replace the existing `src/style.css`; the new app imports it and then imports `style-additions.css`.

## Music behaviour

- Music starts from the **Unwrap it** tap, which is a user gesture accepted by mobile browsers.
- It continues across the birthday screens and loops at the end.
- The top-right control pauses/resumes the track.
- Audio is local to the website project; no external music URL is used.

If you publish the website publicly, make sure you have the rights or permission needed to use and share the song.

## Verify and deploy

Run `npm install` and `npm run build`, then push the updated files to the `main` branch. Vercel should deploy the new commit if its GitHub integration is configured for that branch.
