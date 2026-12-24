# GainMAXXING beta site
Local: `npm install`, copy `.env.example` to `.env`, `npm run dev`.

Deploy: push these files to GitHub, import the repo in Vercel (preset: Vite), add the env var
`VITE_WEB3FORMS_ACCESS_KEY` (free key from web3forms.com), then deploy. Redeploy after changing it.

Form page: `https://your-site/form`. Endpoint settings: `src/config/betaForm.ts`.
