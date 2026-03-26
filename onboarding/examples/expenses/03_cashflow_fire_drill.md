## Scenario: Cashflow Fire Drill

Run when the user fears running out of cash this month.

### Prompt
"Run **Expenses → Cashflow Fire Drill**.

Ask first (fast):
- Cash on hand today?
- Next payday date + amount?
- Must-pay bills before payday (list + amounts)?

Then read (token, no writes) if available:
- `orchestrator_summary`

Output:
- 2-week cash runway table (today → payday)
- must-pay vs can-delay list
- 3 emergency actions (call, defer, negotiate)

Approval gates:
- If user wants reminders: propose 1 short-term nag (daily for 7 days) + 1 payday check-in → require `APPROVE NAGS` → `nags_create`"

