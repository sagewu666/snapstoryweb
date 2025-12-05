<div align="center">
<img width="1200" height="475" alt="GHBanner" src="https://github.com/user-attachments/assets/0aa67016-6eaf-458a-adb2-6e31a0763ed6" />
</div>

# Run and deploy your AI Studio app

This contains everything you need to run your app locally.

View your app in AI Studio: https://ai.studio/apps/drive/1VTfTC11obFrZsrk6UwpbJaV75TQxPu67

## Run Locally

**Prerequisites:**  Node.js
<div align="center">
<img width="1200" height="475" alt="GHBanner" src="https://github.com/user-attachments/assets/0aa67016-6eaf-458a-adb2-6e31a0763ed6" />
</div>

# Run and deploy your AI Studio app

This repository contains a Vite + React app that uses the Gemini API. Below are step-by-step instructions to run locally and deploy.

**View in AI Studio:** https://ai.studio/apps/drive/1VTfTC11obFrZsrk6UwpbJaV75TQxPu67

**Prerequisites**
- Node.js (recommended v18+)
- npm (comes with Node)

## 1) Install dependencies

```bash
npm install
```

## 2) Environment variables

- Create a file named `.env.local` in the project root and add your Gemini API key:

```env
GEMINI_API_KEY=your_gemini_api_key_here
```

- For reference we include a sample file `.env.local.example` (do NOT commit your real key).

## 3) Run the dev server

```bash
npm run dev
# open http://localhost:5173 (Vite will print the exact URL)
```

## 4) Build for production

```bash
npm run build
npm run preview
```

## Deployment

- **Vercel (recommended):**
   - Push repo to GitHub.
   - Create a new project in Vercel and connect the GitHub repo.
   - In Vercel Project Settings → Environment Variables add `GEMINI_API_KEY` with your key.
   - Deploy — Vercel will run the build command `npm run build` by default.

- **Netlify:**
   - Connect your GitHub repo in Netlify.
   - Set Build command: `npm run build` and Publish directory: `dist`.
   - Add Environment variable `GEMINI_API_KEY` in Site settings → Build & deploy → Environment.

- **AI Studio:**
   - If you are deploying to AI Studio, follow AI Studio's app import process and set `GEMINI_API_KEY` in the app's environment variables.

## Security
- `.env.local` is ignored by `.gitignore` (we also include `.env.local.example`). Never commit real API keys.

## Troubleshooting
- If `npm install` fails: verify Node version `node -v` and retry.
- If dev server doesn't start: look for errors in the terminal, dependency issues, or port conflicts.

If you'd like, I can create the sample `.env.local.example` and add an explicit `.env.local` ignore entry in `.gitignore`，然后我可以帮你在本地执行 `npm install` 并在后台启动开发服务器以确认能否运行。
