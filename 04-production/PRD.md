## Problem

Customer IAM and IT admins need to answer two questions during a privileged-access review. Who can make a sensitive change in this environment, and who still needs that access? Answering both requires tracing direct and group-inherited grants, reading the evidence for continued need, and recognizing when a source is missing. An unclear answer can leave unnecessary access in place or put justified access at risk.

**Approved hypothesis.** A read-only dashboard that puts effective access, scope, grant paths, and dated evidence in one place will help admins complete reviews faster and explain which access to keep, recommend removing, or verify. The React prototype implements this workflow, and all five automated domain tests in `react-app/src/domain/reviews.test.js` pass against synthetic cases. Customer usability, demand, time savings, and real-data feasibility remain unvalidated. [Evidence log](../06-iteration/iteration.md)

**Validation bar.** Compare the prototype with the current workflow for six admins who have an upcoming review. At least five should correctly identify who has access, explain its scope and path or evidence gap, and record the expected decision unaided. Target at least 30% lower median review time, zero recommendations to remove justified access, and at least four voluntary bookings for a real-review follow-up. Pivot if at least five succeed unaided and three or fewer book. The earlier validation brief frames actual removal as the desired outcome. This PRD follows the read-only study plan in the prototype's `facilitator.md`. [Earlier validation brief](../02-validation/validation-brief.md#hypothesis)

## Users & jobs

- **Primary user.** A customer IAM or IT admin responsible for privileged-access reviews in one environment.
- **Job to be done.** When preparing a review, identify who can grant admin access or change SSO settings, trace why they can do it, and record a decision and rationale that another reviewer can follow.
- **Secondary user.** An IT or security leader who needs an overview of coverage gaps, review progress, and removal recommendations to prioritize follow-up.

## Scope

- **In.** One environment and two actions. **Grant admin access** is environment-wide. **Change SSO settings** is scoped to workforce sign-in. The workflow covers Executive dashboard, Access review, Review summary, and Verify access, with read-only evidence and reviewer-recorded decisions.
- **Out.** Executing or approving removals, role downgrades, or SSO changes. Cross-environment reporting, automated access judgments, and automated remediation.
- **Prototype boundary.** The UI, navigation, search, review rules, counts, and tab-local saving work. Northstar Production and its access records are synthetic. Live IAM integration, production authorization, durable storage, and audit or telemetry collection are proposed work for a pilot.

## Requirements

Priorities are proposed. P0 covers the core review workflow and the minimum gate for a live pilot. P1 covers supporting views and navigation.

| Requirement | Priority | Acceptance criteria |
| --- | --- | --- |
| Trace access for a sensitive action | P0 | Selecting either action shows its scope and the relevant cases. Selecting a case shows the person, role, direct or group-inherited path, and dated source evidence. Possible inherited paths are labeled as possible. |
| Find a case and surface evidence gaps | P0 | Search matches a name or effective-access status, including mixed and accent-insensitive input. A status filter narrows the list, and undetermined cases appear first. Verify access identifies the missing source and the next evidence check. Clearing filters restores the action's full list. |
| Record and complete a review | P0 | Admins can choose **Keep**, **Recommend removal**, or **Needs verification** and enter a rationale. A valid choice plus a nonblank rationale counts as complete. Partial entries remain drafts under **Unreviewed**. Recorded decisions leave the snapshot and IAM grants read-only. |
| Reconcile summary and executive counts | P0 | A fresh review starts with eight cases, six confirmed, two undetermined, and zero completed reviews. Saving a complete removal recommendation increments the completion and recommendation counts across views. The same save leaves effective-access counts and missing-source follow-ups tied to the snapshot. The executive view shows aggregates and missing-source links. |
| Continue the review and return to context | P1 | **Back to people** returns focus to the selected row. **Next unreviewed person** stays in the current action, includes drafts, and skips completed cases. **View review summary** appears when every case in the action is complete. An evidence drill-down can return to the originating screen and case. |
| Recover or reset prototype drafts | P1 | Same-tab refresh restores drafts when browser storage is available. Canceling reset preserves them, and confirming clears decisions and rationales for both actions. |
| Gate a live pilot on source accuracy and authorized access | P0 before pilot | Compare both actions with authoritative role assignments and group membership in one authorized environment. Verify direct and inherited paths, scope, and timestamps. An absent source produces **Undetermined**. Server-side checks enforce tenant and environment boundaries for viewing or saving reviews. |

## Data & events

- **Mocked inputs.** The Northstar snapshot is dated December 4, 2026. Static fixtures in `react-app/src/data/northstar.js` supply people, roles, groups, effective-access status, and evidence source, date, and detail. The Regional IT and Regional Support membership exports are intentionally missing. The prototype reads preassigned statuses and computes review progress and counts from them.
- **Working storage.** The app saves the disposition and rationale by fixture person ID in browser session storage through `react-app/src/app/reviewStorage.js`. Review stage and aggregate counts are derived. If storage fails, edits remain in memory for the current page and can disappear on refresh.
- **Current measurement.** The app emits no product telemetry or audit events. The study plan calls for the facilitator to record task time, correctness, help needed, and follow-up bookings outside the prototype.
- **Proposed pilot events.** Capture review start, review completion, and evidence-gap opening. Use action, completion outcome, and elapsed time for product measurement. Keep names and free-text rationales in authorized review records. Define actor, tenant, environment, snapshot, case, and timestamp for any required audit event.

## Open questions

| Known from the prototype or study plan | Proposed assumption | Open question |
| --- | --- | --- |
| The facilitator plan defines targets, and the iteration log records no usage evidence. | Use the six-admin comparison to decide whether to continue the dashboard concept. | Who will recruit admins, run the comparison, and record the result against the pivot rule? |
| The fixtures supply access status and two missing sources. | A pilot will read one authorized environment's role assignments and group membership. | Which systems are authoritative for each action, and when should partial, stale, or conflicting evidence yield **Undetermined**? |
| The executive screen displays aggregates and the review screen displays case evidence. | Pilot access should follow least privilege and explicit tenant and environment scope. | Which roles can see aggregates, see case evidence, record decisions, or read rationales? |
| Decisions are stored per tab, and evidence gaps remain visible after a decision. | Live reviews need a durable record and an accountable handoff. | Who owns verification and removal follow-ups? What are the requirements for concurrent edits, retention, audit, and save-failure feedback? |

**Prototype usability question.** The contextual return link appears in the person detail panel. Should admins still see it when a filter hides that panel?
