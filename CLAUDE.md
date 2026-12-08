# Sankalp's portfolio — "Escape Velocity"

Personal portfolio for Sankalp, Business Analyst on GRAVTY® (Loyalty Juggernaut), Hyderabad.
Theme: Interstellar-style black hole + space-elevator "ladder" journey, ASCII art, orange-on-black.

## Structure
- `index.html` — the whole site: HTML, CSS and JS in one file. three.js r128 loads from cdnjs.
  - Hero: ray-traced black hole in a WebGL shader (`FS_HOLE`), RAW/ASCII toggle, drag to orbit.
  - `#space`: full-page parallax starfield that follows the cursor.
  - `#climb`: pinned scroll section; camera rides a pod up a space-elevator ladder over an ASCII Earth.
    Stops/altitudes live in `Y`, `P`, `KM` inside `startClimb()`. Station display cards are `.screen` elements.
  - `#work`, `#inventory`, `#signal` (contact form → Netlify Forms).
  - ORBIT AI guide: `FACTS` + `SYSTEM` prompt in the page; server copy in `netlify/functions/chat.mjs`.
  - `SFX`: Web Audio synthesized sound, off by default.
- `netlify/functions/chat.mjs` — calls Gemini with `GEMINI_API_KEY` (free tier) or Claude with `ANTHROPIC_API_KEY`, server-side only.
- `netlify.toml` — Netlify config. No build step.

## Run locally
- Quick look: `npx serve .` → open the printed URL (ORBIT falls back to offline answers).
- Full (AI guide + functions): copy `.env.example` to `.env`, add the key, then `npx netlify-cli dev` → http://localhost:8888

## Rules
- Never invent metrics, dates, tools or achievements. Placeholders are marked `[alpha: …]` / `[add …]`.
- Never name LJI's clients or ticket numbers anywhere on the site or in ORBIT's facts.
- When facts change, update `FACTS` in BOTH index.html and chat.mjs.
- Keep the black hole code original (inspired by JIN2's ASCII art; do not copy their code). Keep footer credits.
- Never put an API key in index.html or commit `.env`.
- Keep the orange/black palette (`--hot:#ff9a3c`, `--bg:#050507`) and the JetBrains Mono / Instrument Serif fonts.
- Test changes on desktop and a 390px-wide mobile viewport.
