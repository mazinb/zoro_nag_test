## Scenario: Update Expenses

Run when the user says spending changed and they want an updated plan.

### Prompt
"Run **Expenses → Update Expenses**.

Read first (token, no writes):
- `orchestrator_summary`
- `goals_detail` (focus: save + retirement if available)

Ask only:
- What changed? (category + old monthly + new monthly)
- When did it start?
- Temporary or ongoing?

Compute:
- monthly delta
- new surplus/deficit estimate (if inputs exist)
- which milestones slip, if any

Propose:
- revised monthly savings target
- 2 immediate cuts
- 1 optional income lever

Approval gates:
- If user wants to save updates: show payload preview → `goals_upsert_goal`
- If user wants reminders: show 2 nags table → require `APPROVE NAGS` → `nags_create`"

