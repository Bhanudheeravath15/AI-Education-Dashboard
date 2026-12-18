# Deployment

Use [VERCEL_DEPLOYMENT.md](VERCEL_DEPLOYMENT.md) for the current setup steps for the Next.js application, PostgreSQL, and Vercel environment variables.

The Python GPT-2 detection service is a separate optional service. It is not part of the Next.js Vercel build. The app uses its built-in heuristic when no compatible detection endpoint is configured. If you host the Python service separately, set `DETECTGPT_API_URL` in Vercel to the complete endpoint URL.
