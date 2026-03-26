## Scenario: Retirement Gap (How much more do I need?)

Run when the user asks “how much more money do I need for retirement?”

### Prompt
"Run **Retirement → Retirement Gap**.

Read first (token, no writes):
- `orchestrator_summary`
- `goals_detail` (focus: retirement)

Ask for missing inputs:
- current age
- target retirement age
- current retirement savings
- monthly contribution now
- target monthly spend in retirement (today’s money)

Assumptions (state clearly):
- inflation %
- return % (conservative / base / stretch)

Output:
- required corpus
- projected corpus at retirement age
- gap amount
- extra monthly contribution needed (3 options)

Approval gates:
- Save chosen plan only after approval → `goals_upsert_goal`
- Offer 2 nags only after `APPROVE NAGS` → `nags_create`"

