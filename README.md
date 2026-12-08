# Sankalp — Escape Velocity (portfolio v0.2)

3D ray-traced ASCII black hole · cursor-reactive starfield · ladder journey · ORBIT AI guide · contact form that emails you.

```
index.html                  the whole site (HTML + CSS + JS, three.js from CDN)
netlify/functions/chat.mjs  ORBIT's backend: calls Claude with your key, server-side
netlify.toml                Netlify config
```

## Deploy (about 10 minutes)

1. **Put it on GitHub.** Create a repo (e.g. `portfolio`) and upload these files, keeping the folder structure.
2. **Connect Netlify.** app.netlify.com → *Add new site → Import from Git* → pick the repo → Deploy. No build command needed.
3. **Turn on the AI guide.**
   - Free option: get a key at aistudio.google.com/apikey and add it in Netlify → *Site configuration → Environment variables* as `GEMINI_API_KEY`.
   - Or use Claude: add `ANTHROPIC_API_KEY` instead (billing needed). Gemini wins if both are set.
   - Optional: `ORBIT_MODEL` to change the model (default `gemini-3.5-flash-lite`, or `claude-haiku-5-5` with the Claude key).
   - Redeploy. ORBIT's badge switches to "● AI · live".
4. **Get form messages in your inbox.**
   - Netlify → *Forms* → enable form detection, then redeploy. The `contact` form appears.
   - *Forms → Form notifications → Add notification → Email notification* → your email.
   - Every submission now arrives as an email. Netlify's spam filter plus a honeypot field are already on.
5. **Custom domain (optional).** If you add one, put it in `LIVE_HOSTS` in index.html so the form knows it's live.

## Edit before going public
Search index.html for `[alpha` and `your.email@example.com`: email, LinkedIn/GitHub/résumé links, Celebal dates, target roles, real impact numbers. If you change facts, update `FACTS` in **both** index.html and chat.mjs.

## How ORBIT picks its brain
1. Claude via the claude.ai preview (only inside the artifact)
2. `/api/chat` on your Netlify site
3. Offline keyword answers if neither is available, so the bot never just breaks.

Credits: black hole is original code, inspired by JIN2's ASCII art; ladder idea from Saurav Chaurasiya's portfolio.
