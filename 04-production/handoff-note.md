# Engineering Handoff Note

> Module 4 · Production Specs. Open the black box, make the build legible to an engineer.

## What this is

**Who holds the keys?** is a read-only React prototype for one customer environment. It helps IAM and IT admins determine who can grant admin access or change workforce SSO settings, trace the evidence, and record whether to keep access, recommend removal, or verify a gap. The Executive dashboard shows aggregate progress and follow-ups. A decision with a nonblank rationale completes a review. IAM grants remain read-only. The [merged PRD](PRD.md) defines the scope, acceptance criteria, and pilot gates.

## Architecture (plain language)

- **Frontend.** Each React screen is grouped with its data preparation in `src/features/`. Pure review rules and counts live in `src/domain/reviews.js`. `src/app/useReviewApp.js` connects page navigation, focus, and draft state to those rules. Vite builds static assets.
- **Backend / data.** The prototype runs entirely in the browser. `src/data/northstar.js` supplies a fictional Northstar Production snapshot with eight cases, six confirmed and two undetermined. People, roles, group membership evidence, and effective-access statuses are fixtures. The two missing membership exports are intentional test cases.
- **Key flows.** Start at Executive dashboard, open Access review, choose an action, and search or filter the cases. Inspect a person's grant path and evidence, then record a decision and rationale. Review summary groups completed decisions and drafts. Verify access identifies the missing record and the next evidence check.

## What's solid vs. what's duct tape

| Area | State | Notes |
|---|---|---|
| Review workflow and counts | Working in the prototype | Five automated tests cover fixture counts, completion, search, finding the next case, and aggregation. Chrome checks exercised the built screens and navigation. |
| Effective access and evidence | Mocked | The fixture assigns access status. Saving a recommendation leaves the underlying evidence and access status unchanged. |
| Draft persistence | Demo-only | Decisions and rationales use tab-scoped `sessionStorage`, keyed by fixture person ID. If storage fails, drafts stay in memory and can disappear on refresh. |
| Live IAM and measurement | Pending | Live source integration, server-side access controls, durable reviews, and audit and telemetry collection are pilot work. |

## Risks & assumptions for the team

- **Build before a live pilot.** Resolve direct and inherited access from authoritative role and group records with source timestamps. Enforce tenant and environment scope on the server for viewing and saving. Persist reviews by environment, snapshot, action, and subject with reviewer attribution. Define conflict handling, retention, audit history, and visible save errors. Agree who owns verification and removal follow-up.
- **Validate feasibility.** In one authorized test environment, compare both supported actions against the authoritative records. Confirm that direct and inherited paths match, and that removing a required membership source yields **Undetermined**.
- **Validate customer value and usability.** Run the planned comparison with six admins. The PRD calls for at least five correct unaided reviews, at least 30% lower median review time, zero recommendations to remove justified access, and at least four voluntary follow-up bookings. If at least five succeed unaided and three or fewer book, pivot. The automated checks establish prototype behavior on fixtures. Customer outcomes and real-data feasibility are still unvalidated.

## How to run it

Use Node.js 22.12 or later on a supported release line. From the workspace that contains both the documentation repo and the companion prototype, enter `who-holds-the-keys/react-app`.

```sh
cd who-holds-the-keys/react-app
npm ci --ignore-scripts
npm run dev
```

Open the local address printed by Vite. To test and preview the production build, run these commands from the same directory.

```sh
npm test
npm run build
npm run preview
```

`npm run build` writes the static site to `dist/`. For a smoke check in a fresh tab, open Access review, search for Morgan Díaz, choose **Needs verification**, and enter a rationale. Review summary should show one completed case, and Verify access should still show the missing Regional IT membership export.
