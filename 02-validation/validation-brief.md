# Validation Brief

> Module 2 · Validation. Frame the riskiest assumption, then build to test it. **This locks your scenario, no switching after M2.**

## Scenario

"Who holds the keys?" dashboard (own product)

## Riskiest assumption

_The one belief that, if false, sinks the idea._

An admin who sees unneeded admin access, and what removing it would break, will remove it.

## Hypothesis

> We believe **Introduce a new analytics dashboard with users with admin access to users in the orgnization** will cause **Admin access nobody needs gets removed within days instead of lingering for months, and removing it doesn't break anyone's work.** for **IAM, IT administrators**. We'll know we're right when **Number of users with admin access is reduced, making environment secure.**.

## Risk type

- [x] Value (do they want it?)
- [x] Usability (can they use it?)
- [x] Feasibility (can we build it?)

## Kill switch

_The result that would make you stop or pivot._

A participant clears the bar if they choose "Remove admin role" or "Downgrade" for at least 6 of the 8 safe findings AND answer "Yes, all of them" to "Could you make these changes in your real environment without asking anyone?"

## The three ingredients

- **Real data (domain metrics):** _____
- **User voice (verbatim quotes):** _____
- **Hypothesis (above):** ✓
