## Scenario: Raise Contributions (without lifestyle shock)

Run when the user wants to increase retirement contributions but keep it realistic.

### Prompt
"Run **Retirement → Raise Contributions**.

Ask:
- current monthly contribution
- maximum comfortable increase today
- any upcoming big expenses (next 6 months)

Output:
- contribution ladder (now, 3 months, 6 months)
- 1 fallback if cash gets tight
- 1 rule for automatic increases

Approval gates:
- Offer 1 monthly nag (contribution check) + 1 quarterly nag (review) only after `APPROVE NAGS` → `nags_create`"

