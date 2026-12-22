# JASHN — CSB Freshers ’26

An event website for MGIT's CSB freshers celebration, combining a music-inspired landing page, activity schedule, photo memories, student registration, and downloadable PDF passes.

## Features and stack

- Responsive event pages with disco visuals and a photo timeline.
- Shared event details and schedule.
- Student identity validation, photo processing, and PDF pass generation.
- Google Drive photo and pass backup integrations.
- React 19 and TypeScript client, Express/tRPC server scaffolding, and Drizzle/MySQL persistence.
- Separate Vercel API handlers for registration, passes, and Google authorization.

## Run locally

Use Node.js 22 LTS and pnpm:

```bash
git clone https://github.com/NumairAITokens404/freshers-project.git
cd freshers-project
pnpm install
pnpm dev
```

The server starts at [http://localhost:3000](http://localhost:3000) or selects a nearby available port. Check its terminal output.

The event pages can be explored locally. The current registration UI calls `/api/register` and `/api/pass`, implemented in the Vercel `api/` directory. The Express entry point mounts tRPC separately and does not automatically mount those handlers. Use the Vercel runtime for the current registration flow, or explicitly wire the handlers into a local server.

## Service configuration

Google Drive handlers read these server-side environment variables:

| Variable | Purpose |
| --- | --- |
| `GOOGLE_CLIENT_ID` | OAuth client ID |
| `GOOGLE_CLIENT_SECRET` | OAuth client secret |
| `GOOGLE_REFRESH_TOKEN` | Token for Drive uploads |
| `GOOGLE_REDIRECT_URI` | Callback URL matching the deployed Google authorization handler |
| `GOOGLE_DRIVE_PHOTOS_FOLDER_ID` | Private photo destination |
| `GOOGLE_DRIVE_PASSES_FOLDER_ID` | Private PDF destination |

Configure folders accessible to the authorised Google account. Keep secrets in your runtime environment or an ignored local `.env` file.

The tRPC implementation uses `DATABASE_URL` for MySQL and `JWT_SECRET` for session scaffolding. When using that database path, run `pnpm db:push` to generate and apply Drizzle migrations. The separate Vercel registration handler uploads photos and returns an identifier; it does not use the tRPC database flow.

Inherited app-auth helpers also read `VITE_APP_ID`, `OAUTH_SERVER_URL`, and `OWNER_OPEN_ID`. Optional Forge helpers read `BUILT_IN_FORGE_API_URL` and `BUILT_IN_FORGE_API_KEY`.

## Commands

| Command | Purpose |
| --- | --- |
| `pnpm dev` | Express with Vite development middleware |
| `pnpm check` | TypeScript checks |
| `pnpm test` | Vitest suite |
| `pnpm build` | Client build and Node server bundle |
| `pnpm start` | Run the built Node server |
| `pnpm db:push` | Generate and apply database migrations |

## Structure

```text
client/src/pages/        Event and registration pages
client/src/components/  Schedule, memories, registration, and pass UI
shared/event.ts         Event details and schedule
shared/registration.ts  Identity validation
api/                    Vercel handlers used by the registration UI
server/                 Express, tRPC, Drive helpers, and database access
drizzle/                MySQL schema and migrations
```

A `vercel.json` is included. Verify registration and pass backup in the runtime you deploy. Use organiser-controlled private storage for student identities, photos, and passes. Update event wording, dates, and provisional activity times in `shared/event.ts` and the page components.
