# 👗 Outfit Advisor

AI-powered daily outfit suggestions based on live weather forecasts — for any city in the world.

**Live demo stack:** HTML + Vercel Serverless Functions + Open-Meteo (free weather API) + Anthropic Claude API

---

## Project structure

```
outfit-advisor/
├── api/
│   └── generate.js       ← Vercel serverless function (proxies Anthropic API)
├── public/
│   └── index.html        ← Frontend app
├── vercel.json           ← Routing config
├── package.json
└── README.md
```

---

## Deploy to Vercel (5 minutes)

### Step 1 — Push to GitHub

```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/outfit-advisor.git
git push -u origin main
```

### Step 2 — Import to Vercel

1. Go to [vercel.com](https://vercel.com) → **Add New Project**
2. Click **Import** next to your `outfit-advisor` repo
3. Leave all build settings as default (no framework, no build command)
4. Click **Deploy**

### Step 3 — Add your Anthropic API key

1. In your Vercel project, go to **Settings → Environment Variables**
2. Add a new variable:
   - **Name:** `ANTHROPIC_API_KEY`
   - **Value:** `sk-ant-your-key-here`
   - **Environments:** Production, Preview, Development ✓
3. Click **Save**
4. Go to **Deployments** → click the three dots on your latest deploy → **Redeploy**

Your app is now live at `https://outfit-advisor-xxx.vercel.app` 🎉

---

## Local development

```bash
npm install -g vercel
vercel dev
```

Then add your API key to a `.env.local` file:

```
ANTHROPIC_API_KEY=sk-ant-your-key-here
```

Visit `http://localhost:3000`

---

## How it works

| Layer | Technology |
|---|---|
| Frontend | Vanilla HTML/CSS/JS (no framework needed) |
| Weather data | [Open-Meteo](https://open-meteo.com) — free, no API key |
| Geocoding | Open-Meteo Geocoding + Nominatim |
| AI outfits | Anthropic Claude Sonnet via `/api/generate` |
| Hosting | Vercel (free tier) |

The serverless function at `/api/generate` keeps your Anthropic API key secure on the server — it's never exposed to the browser.

---

## Get an Anthropic API key

1. Sign up at [console.anthropic.com](https://console.anthropic.com)
2. Go to **API Keys** → **Create Key**
3. Copy and add to Vercel environment variables (see Step 3 above)

Free credits are included on signup.

---

## Customisation

- **Add more occasions** — edit the `.occ-btn` buttons in `public/index.html`
- **Change the AI model** — edit `model` in `api/generate.js`
- **Style changes** — all CSS is in `public/index.html` under `<style>`
- **Temperature units** — change `temperature_2m_max` queries to use `&temperature_unit=fahrenheit`
