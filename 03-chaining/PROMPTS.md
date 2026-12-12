# Living Prompt Pack

Module 3 · Prompt Chaining · **Who holds the keys?**

## How to use this pack

Run each prompt in order. Replace the `{{variables}}` with the actual source material or the named output from the previous step. Use the approved product brief as the reference through implementation and QA. If evidence or scope is missing, record the open item before it affects a build decision.

| Variable | Northstar input |
| --- | --- |
| `{{product_context}}` | Who holds the keys? helps customer IAM and IT admins trace and review privileged access in one environment. IT and security leaders need an aggregate view of progress and evidence gaps. |
| `{{approved_requirements}}` | The [Living PRD](../04-production/PRD.md) defines the screen names, scope, and acceptance criteria. |
| `{{fixture_source}}` | `who-holds-the-keys/react-app/src/data/northstar.js` in the companion prototype. Northstar Production is synthetic. It contains eight cases across two actions, with six confirmed and two undetermined. |
| `{{study_plan}}` | `who-holds-the-keys/facilitator.md` in the companion project. It supplies the task script, scoring, and facilitator-only expected decisions. The Living PRD also records the study targets and pivot rule. |
| `{{prototype_path}}` | `who-holds-the-keys/react-app` in the workspace that contains this documentation repo. See the [Module 4 handoff](../04-production/handoff-note.md) for run commands and implementation details. |

## Prompt chain · From a review hypothesis to a checked prototype

### Step 1 · Lock the problem, scope, and evidence

```text
Use {{product_context}}, {{approved_requirements}}, {{fixture_source}}, and
{{study_plan}} to write the product brief for an interactive access review.

State the change, the expected outcome, and how the study will measure it.
Write separate checks for value, usability, and feasibility and name the
single study result that would trigger a pivot. Label targets as planned.

List the primary user and job, action scopes, screen names, review states,
data sources, and requirements for keeping counts consistent. Describe the
two test scenarios using their direct paths, inherited paths, and missing
evidence sources. Keep the expected decisions in a facilitator-only section.

Distinguish prototype capabilities, synthetic input, and proposed pilot work.
Record any conflict between sources and follow the approved requirements
for prototype scope. Flag unresolved decisions as open questions.

Return PRODUCT_BRIEF with the hypothesis, risk checks, success criteria,
pivot rule, scenario inputs, screen flow, and observable acceptance checks.
```

**Northstar output to carry forward.** A read-only workflow for **Grant admin access** (environment-wide) and **Change SSO settings** (workforce sign-in). Compare six admins against their current workflow. Target at least five correct unaided reviews, at least 30% lower median review time, zero recommendations to remove justified access, and at least four voluntary follow-up bookings. **Pivot if at least five succeed correctly and unaided and three or fewer book a follow-up.** Feasibility requires a separate comparison of both actions against authoritative role and group records in an authorized environment.

### Step 2 · Build from the approved brief

```text
Use {{PRODUCT_BRIEF}} and {{fixture_source}} to build or update the React
prototype at {{prototype_path}}. Read the existing app and reuse its review
rules, data model, and navigation where they satisfy the brief.

Use the four approved screen names. Make Executive dashboard the default
landing page. Put Executive dashboard, Access review, and Review summary in
the header with a clear active state. Open Verify access from evidence gaps
and return users to the originating screen and case when they drill down.

In Access review, surface undetermined cases first and support search by
name or effective status. Show scope, grant path, and dated evidence.
Make Keep, Recommend removal, and Needs verification easy to find.
Count a review as complete after a decision and nonblank rationale. Support
Back to people, Next unreviewed person, and View review summary per the brief.

Group each screen with its view model. Read the shared fixture and derive
counts through shared review rules. Save drafts in tab-local session storage
and preserve the snapshot when recording recommendations. Keep facilitator
answers outside the participant UI. Leave live IAM and product telemetry out
of this build.

Return BUILD_HANDOFF with changed files, entry points, run commands, mocked
data and storage, and any acceptance checks still open.
```

### Step 3 · Check behavior across screens

```text
Use {{PRODUCT_BRIEF}} to define expected behavior and {{BUILD_HANDOFF}} to
locate the implementation at {{prototype_path}}. Run the available tests
and production build. Exercise the review flow in a browser when available.

Start in a fresh tab. Check the default landing page, header navigation,
active states, and direct entry to Access review. Run both Northstar actions.
Search for Morgan Diaz without the accent and search by Undetermined status.
Open an evidence gap, inspect the missing source, and check contextual return.

Record a decision without a rationale and check that it remains a draft.
Complete a removal recommendation and check that completion and recommendation
counts move together across screens. Verify that six confirmed cases, two
undetermined cases, and both missing-source follow-ups remain at baseline.
Check next-person navigation, same-tab draft restoration, and the link to
Review summary when the selected action is complete.

For each check, report expected and observed results, with Pass, Fail, or
Unchecked. Fix in-scope defects, rerun the affected checks, and list any
remaining gaps. Keep prototype behavior, peer feedback, customer outcomes,
and live-data feasibility distinct in the report.

Return QA_REPORT with the results, commands run, changes made, and any
remaining checks that require participants or authoritative IAM records.
```

## Reusable techniques learned

- Carry a named output into each step so the hypothesis, scope, and pivot rule travel with the implementation.
- Keep invariant data in one fixture. A review recommendation changes review progress and follow-up decisions. Effective access and missing evidence continue to come from the snapshot.
- Give QA a starting state and an expected state for each check. Keep the facilitator answer key available for scoring and outside the participant experience.

## What broke (and the fix)

The earlier validation brief described removing or downgrading access. The approved prototype scope records recommendations and leaves IAM grants read-only. That difference changes the decision buttons, the success measures, and the expected results after saving. Step 1 locks the approved scope. Step 2 builds recommendation recording against the snapshot. Step 3 checks that a completed recommendation moves review counts while the evidence and effective-access counts stay consistent. There is no recorded comparison between a single prompt and this chain. [Earlier validation brief](../02-validation/validation-brief.md) · [Living PRD](../04-production/PRD.md)

## Show & Swap read

Peer feedback is pending. For a cold read, give a partner this pack and ask them to identify each step's input and output, then swap in a different environment and two actions while preserving the review and evidence checks. Capture which variables they replaced, where they needed clarification, and one wording change to make before the next run. [Show & Swap notes](../02-validation/show-and-swap-notes.md)
