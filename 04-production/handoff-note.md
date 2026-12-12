# Engineering Handoff Note

> Module 4 · Production Specs. Open the black box, make the build legible to an engineer.

## What this is

**Who holds the keys?** is a React prototype for privileged-access reviews in one customer environment. IAM and IT admins trace who can grant admin access or change workforce SSO settings, then record whether to keep access, recommend removal, or verify an evidence gap. A decision with a nonblank rationale completes a review. The Executive dashboard shows progress for the signed-in reviewer and follow-ups from the snapshot. The [Living PRD](PRD.md) records the original scope, acceptance criteria, and pilot gates. This note records the current implementation.

## Architecture (plain language)

- **Frontend.** `src/features/` groups each screen with its view model. `src/domain/reviews.js` holds review completion and count rules. `src/app/HostedApp.jsx` gates the workspace on Supabase Auth, `src/app/useReviewApp.js` handles navigation and focus, and `src/app/useHostedReviews.js` coordinates saves and retries. Vite builds static assets.
- **Hosted database.** Migration `20261212000000` creates eight tables for environments, reviewer assignments, snapshots, actions, people, cases, evidence, and decisions. The deployed Northstar snapshot contains eight synthetic cases, six confirmed and two undetermined, and 24 evidence rows. The intentionally missing exports are Regional IT for **Grant admin access** and Regional Support for **Change SSO settings**. [Hosted Supabase migration history](https://supabase.com/dashboard/project/dkynhjchglskopzwnmqk/database/migrations)
- **Access and saves.** `src/data/supabaseClient.js` uses the browser publishable key and the signed-in user's token. `src/data/supabaseReviews.js` reads the shared snapshot and writes decisions through PostgREST. Row-level security limits each reviewer to assigned environments, with read-only evidence and write access to their own decisions. A decision is keyed by snapshot, action, person, and reviewer. Tab storage holds the Auth session. Review drafts and completed decisions load from Supabase.
- **Key flows.** After sign-in, Executive dashboard opens by default. Access review supports action selection, search, evidence, and decision entry. Counts update after the database acknowledges a save. Review summary groups completed decisions and drafts. Verify access shows the missing source and next check. Reset review clears the signed-in reviewer's decisions for the current snapshot.

## What's solid vs. what's duct tape

| Area | State | Notes |
|---|---|---|
| Hosted schema and fixtures | Deployed and checked | Both actions have four cases, three confirmed and one undetermined, with 12 evidence rows each. All eight tables have row-level security enabled and deny anonymous reads. |
| Review workflow and persistence | Implemented and tested | Six domain tests and the Vite build passed. Integration checks used a simulated HTTP transport backed by the migrated PostgreSQL schema. They exercised both actions, all four view models, save and reload, reviewer isolation, and reset. |
| Signed-in hosted workflow | Live check pending | Chrome reached the hosted sign-in endpoint and displayed its rejected-login response. At handoff, the project had no Auth reviewer account. Create and assign a reviewer, then run the live smoke check below. |
| Effective access and evidence | Synthetic | The seeded snapshot supplies case statuses and source records. Recommendations change review records while access and evidence remain read-only. |
| Frontend hosting, live IAM, and measurement | Pending | The React build is available locally. Frontend hosting, authoritative IAM ingestion, and audit and telemetry collection are pilot work. |

## Risks & assumptions for the team

- **Build before a live pilot.** Resolve direct and inherited access from authoritative role and group records with source timestamps. Define production role and tenant boundaries, including who can see executive aggregates and other reviewers' decisions. Agree on concurrent edits, retention, audit history, telemetry, and who owns verification and removal follow-up.
- **Validate feasibility.** In one authorized test environment, compare both supported actions against the authoritative records. Confirm that direct and inherited paths match, and that removing a required membership source yields **Undetermined**.
- **Validate customer value and usability.** Run the planned comparison with six admins. The PRD calls for at least five correct unaided reviews, at least 30% lower median review time, zero recommendations to remove justified access, and at least four voluntary follow-up bookings. If at least five succeed unaided and three or fewer book, pivot. The automated checks establish prototype behavior on fixtures. Customer outcomes and real-data feasibility are still unvalidated.

## How to run it

Use Node.js 22.12 or later on a supported release line. From the workspace that contains both the documentation repo and the companion prototype, enter `who-holds-the-keys/react-app`. Use `.env.example` as a template for `.env.local` and set `VITE_SUPABASE_URL` and `VITE_SUPABASE_PUBLISHABLE_KEY` from the hosted Supabase project. [Supabase API key setup](https://supabase.com/docs/guides/getting-started/api-keys)

```sh
cd who-holds-the-keys/react-app
npm ci --ignore-scripts
npm run dev
```

Open the local address printed by Vite. Create a confirmed email-and-password reviewer in Supabase Auth and add their user ID to `public.environment_reviewers` for the environment with slug `northstar-production`. Sign in with that reviewer account. [Hosted Auth users](https://supabase.com/dashboard/project/dkynhjchglskopzwnmqk/auth/users)

To test and preview the production build, run these commands from the same directory.

```sh
npm test
npm run build
npm run preview
```

`npm run build` writes the static site to `dist/`. For the live smoke check, use a fresh reviewer account. Confirm Executive dashboard shows zero of eight reviewed. In **Grant admin access**, record **Needs verification** and a rationale for Morgan Díaz. Repeat in **Change SSO settings** for Casey Nguyen. Wait for each save to finish. Reload the app and confirm both decisions and rationales appear in Review summary, Executive dashboard shows two of eight reviewed, and Verify access still shows both missing exports. A complete check includes confirming the two rows for that reviewer in `public.review_decisions`.
