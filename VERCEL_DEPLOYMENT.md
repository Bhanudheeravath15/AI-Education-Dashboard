# Deploy to Vercel

## 1. Import the GitHub repository

In Vercel, choose **Add New → Project**, connect GitHub if prompted, and import `Bhanudheeravath15/AI-Education-Dashboard`. Keep the project root at the repository root, where `package.json` and `next.config.js` are located. The project uses Next.js and `npm run build`.

## 2. Prepare PostgreSQL

Create a hosted PostgreSQL database that accepts connections from Vercel and copy its connection string. This repository's migrations are not a complete baseline for a new database. For a new, empty database, apply the current Prisma schema from a trusted machine with `npx prisma db push`; review any prompts and do not accept data loss for a database containing data. Do not run schema changes from the Vercel build.

## 3. Add Vercel environment variables

Under **Project Settings → Environment Variables**, add these values for Production:

| Name | Value |
| --- | --- |
| `DATABASE_URL` | Hosted PostgreSQL connection string |
| `NEXTAUTH_URL` | The canonical HTTPS URL for the deployed app, such as `https://your-project.vercel.app` |
| `NEXTAUTH_SECRET` | A unique, random secret; generate one with `openssl rand -base64 32` |

For Preview deployments, use a separate database and matching auth URL/secret. Do not point unreviewed preview code at the production database.

`DETECTGPT_API_URL` is optional. Set it to the complete URL of a separately hosted endpoint that accepts JSON with `text` and `previousText`, and returns the detection fields consumed by the app. Without it, the app uses its built-in heuristic fallback. The bundled GPT-2 service is not deployed as part of the Next.js Vercel project; host it separately if you need model-based detection.

## 4. Deploy

Save the variables and deploy the `main` branch from Vercel. The build runs `prisma generate` through the package install/build lifecycle and then runs `next build`. Check the deployment logs for errors, then open the deployment URL and verify the login page loads.

## Notes

- Never commit `.env`; only `.env.example` belongs in Git.
- The app requires a reachable PostgreSQL database for login and database-backed pages.
- Adding or changing Prisma models requires applying the schema to the target database before the app uses those models.
- AI detection falls back to the built-in heuristic when no external endpoint is configured or the endpoint fails.
