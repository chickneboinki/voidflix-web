# Voidflix Web Remake

Static web frontend reverse-engineered from Voidflix desktop (v1.4.9).

## Features
- Movies & TV (TMDB metadata + embed players)
- Anime (AniList + stream embeds)
- Live TV
- Sports
- Decades browser
- Continue watching / My Stuff
- Retro emulation (EmulatorJS)
- Dark UI, blue accent (`#1a8fff`)

## Players used
- Viduki, Mapple, VidLink, VidFast (movies/TV)
- animeplay / megaplay (anime)
- zlive.st (live TV)
- streamfree / cdnlivetv (sports)

## Run locally
```bash
npx serve -s .
# or just open index.html
```

## Deploy
- **Vercel / Netlify / Cloudflare Pages**: drop the folder or connect this repo
- **Lovable**: upload the zip

No backend required. TMDB calls go direct (key is in `voidflix.js` — rotate if rate-limited).

## Notes
Electron stubs are present but inert.  
This is a frontend remake for personal/educational use.
