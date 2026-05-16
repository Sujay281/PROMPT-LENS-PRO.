# PromptLens — AI Prompt Optimizer

Analyze, score, and optimize your AI prompts — powered by **Groq** (free, no credit card).

## 🚀 Deploy to GitHub Pages

1. **Create a new GitHub repo** at [github.com/new](https://github.com/new)
   - Name it e.g. `promptlens` — set to **Public**
   - Don't initialize with README

2. **Upload** `index.html` and `README.md` → commit

3. **Enable GitHub Pages**
   - Repo → **Settings → Pages**
   - Source: `main` branch, `/ (root)` folder → **Save**

4. **Your live URL:**
   ```
   https://<your-username>.github.io/promptlens/
   ```

## 🔑 Getting a Free Groq API Key

1. Go to [console.groq.com/keys](https://console.groq.com/keys)
2. Sign up (free, no credit card)
3. Click **Create API Key** — copy it (starts with `gsk_…`)
4. Paste into the PromptLens key modal when the app opens

Your key is stored in **sessionStorage only** — never saved to disk, cleared when the tab closes.

## ✨ Features

- Score any prompt 0–100 with letter grade
- 4-metric breakdown: Clarity, Specificity, Context, Effectiveness
- Issues list + fully rewritten optimized prompt
- Pro tips for improvement
- Voice input (Chrome / Edge)
- 3D animated globe, particles, glassmorphism UI

## 🛠 Tech

- Pure HTML/CSS/JS — no build step, no dependencies
- Model: llama-3.3-70b-versatile via Groq API
- CORS handled via corsproxy.io
