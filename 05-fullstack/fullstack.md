# Full-Stack: Data, Access Rules, Edge Cases, Deploy

> Module 5 · Full-Stack. Add data schemas, access rules, and edge cases; stress-test and deploy.

## Deployed link

The **Who holds the keys?** React prototype runs locally against the hosted Supabase project. The local preview and signed-in workflows were verified. **Public frontend deployment is pending.** [Local Northstar preview](http://localhost:5173/) · [Hosted Supabase migrations](https://supabase.com/dashboard/project/dkynhjchglskopzwnmqk/database/migrations)

From the workspace, run `npm run dev` in `who-holds-the-keys/react-app` with `VITE_SUPABASE_URL` and `VITE_SUPABASE_PUBLISHABLE_KEY` configured in `.env.local`. The verified production build uses `npm run build` and outputs static files to `dist/`.

## Data schema

| Entity | Key fields | Notes |
| --- | --- | --- |
| `environments`, `access_snapshots` | `slug`, `active_snapshot_id`, `environment_id`, `captured_on`, `published_at` | A trusted operator publishes a snapshot and updates the environment’s active reference in one transaction. All four screens use the same snapshot for an open workspace. |
| `review_actions`, `snapshot_people`, `access_cases` | `snapshot_id`, `action_key`, `person_key`, `role_name`, `group_name`, `effective_status` | Northstar has eight cases across **Grant admin access** and **Change SSO settings**. |
| `case_evidence`, `snapshot_sources`, `case_gaps` | Case key, `source_key`, `observed_on`, `is_missing`, `coverage_state`, `reason`, `next_check` | The seed has 24 evidence records and two structured gaps for the missing Regional IT and Regional Support membership exports. |
| `app_users`, `environment_reviewers` | `id`, `email`, `environment_id`, `user_id` | The app owns its accounts. An environment assignment grants access to Northstar. |
| Private `app_auth` schema | `password_hash`, `token_digest`, `expires_at` | Stores password hashes, session token digests, and sign-in rate limits. |
| `review_decisions` | `snapshot_id`, `action_key`, `person_key`, `user_id`, `decision`, `rationale`, `review_state`, `updated_at` | One row per reviewer and case. A decision and a nonblank rationale complete the review. |

The hosted migrations were verified through `20261219173100`. People, effective-access statuses, and evidence are synthetic. Accounts, reviewer assignments, and saved decisions persist in Supabase. A removal recommendation records a reviewer decision. Applying it to an IAM system remains future work.

## Access rules

| Actor | Can see | Can do |
| --- | --- | --- |
| Signed-out visitor or unassigned account | Sign-in and account setup. Northstar data requires an assignment. | Create or sign in to an app account. A new account starts without an environment assignment. |
| Assigned reviewer | Published Northstar evidence, personal progress, and their own drafts and rationales. Shared review decisions shows other reviewers’ completed decisions, case, reviewer email, and update time. | Save, edit, or reset their own review records. |
| Trusted operator | Project data through an administrative database connection. | Assign or revoke reviewers, load evidence, and publish snapshots. |

Row-level security stays enabled. Browser roles have no direct access to the review tables. Database functions validate the app session and Northstar assignment, then derive the acting `user_id` from the session. Executive dashboard shows the signed-in reviewer’s progress. A separate executive-only role and tenant boundary remain open.

## Edge cases hardened

| Case | Before | After |
| --- | --- | --- |
| Empty / first-run state | Empty lists gave reviewers little direction. | **Get Started** opens the next unfinished case or clears a search with no matches. The workspace and shared list show loading skeletons. |
| Bad / malicious input | The browser form constrained inputs. | The save function checks the session, membership, published snapshot, case, allowed decision values, and patch fields and types. Blank or whitespace-only rationales keep a review incomplete. |
| Failure / offline | Failed requests left reviewers with limited recovery guidance. | Inline **Retry** handles failed loads and saves. Unsaved text stays visible after a failed save. The client adapter recovered after injected network loss and HTTP 429. An expired session blocks writes, and the open screen still needs a direct sign-in prompt. |
| Large lists and snapshot changes | Review lists loaded without pagination. | People and Grants pages filtered results. Shared decisions paginate in the database. All four screens stay pinned to the workspace’s published snapshot. |
| Two tabs editing one review | Two tabs could submit changes to the same fields. | The last successful write wins per field. Edits to different fields survive together. A losing tab stays stale until reload, and delayed writes or retries can still overwrite newer state. |

## Stress test results

| Test | Result |
| --- | --- |
| Hosted smoke and access rules | **Passed.** Both Northstar decisions and rationales survived reload, reset cleared the test reviewer’s values, and both evidence gaps remained. Anonymous, unassigned, expired, revoked, and other-environment identities were denied protected operations. |
| Two tabs and a second reviewer | **Persistence passed, live sync failed.** Both tabs edited Morgan Díaz’s review. One row remained with **Recommend removal**. A second reviewer saw the final decision and its author. The rationale stayed private. Both editing tabs showed the winner after reload and sign-in. |
| Concurrent saves and recovery | **50 of 50 passed** for each of first save, same-field edits, and different-field edits. **Recovery failed** when a delayed save restored a draft after reset and when a stale retry overwrote a newer rationale. |
| Load ramp | **1,380 of 1,380 requests passed** across the 1-, 5-, 15-, and 25-session stages with zero HTTP 429s. At 25 sessions, p95 was **238 ms** for API data and view-model preparation and **259 ms** for save acknowledgment. Browser rendering latency under load remains unmeasured. |
| Large snapshot and pagination | **Passed** in a hosted rollback-only transaction with 1,200 cases and 3,600 evidence records. Eleven shared-decision pages returned all 52 completed decisions in order. The original snapshot stayed active for users. |

All 13 automated tests and the production build passed. Temporary test accounts and review records were removed. Revision and request tracking, reset protection, audit history, and customer validation remain open before a pilot. [Integration Plan](integration-plan.md) · [Full stress-test report](northstar-stress-results.md) · [Living PRD](../04-production/PRD.md)
