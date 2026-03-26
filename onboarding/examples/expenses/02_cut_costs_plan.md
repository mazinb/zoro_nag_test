## Scenario: Cut Costs Plan (30 days)

Run when the user wants to reduce spend quickly without changing income.

### Prompt
"Run **Expenses → Cut Costs Plan (30 days)**.

Read first (token, no writes):
- `orchestrator_summary`
- `goals_detail` (focus: save)

Ask only:
- What is your target reduction per month? (or pick one: 5% / 10% / 15%)
- Any non-negotiables to protect?

Output:
- 10 cut ideas (ranked by ease + impact)
- pick top 3 cuts
- 30-day checklist (weekly)
- expected monthly reduction range (low/base/high)

Approval gates:
- If user wants reminders: propose 2 nags (weekly review + midweek check) → require `APPROVE NAGS` → `nags_create`"

