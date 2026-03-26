## Scenario: Downshift Plan (reduce required retirement number)

Run when the user prefers to lower the retirement target by changing lifestyle assumptions.

### Prompt
"Run **Retirement → Downshift Plan**.

Ask:
- what spending category could be lower in retirement? (housing, travel, lifestyle)
- preferred retirement location (optional)

Output:
- 3 downshift ideas with monthly savings impact
- revised target monthly retirement spend
- updated gap impact (qualitative if missing inputs)

Approval gates:
- Offer reminders only after `APPROVE NAGS` → `nags_create`"

