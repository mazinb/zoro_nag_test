## Scenario: Benchmark vs Peers

Run when the user asks “am I doing OK compared to others?”

### Goal
Give a quick, grounded comparison vs peers, highlight 1–2 gaps, and end with concrete next moves (30/90/12 months).

### Prompt
Say:

> Run **Benchmark → Benchmark vs Peers**.
>
> Read first (token, no writes): `orchestrator_summary`, `goals_detail` (focus: save + retirement if available).
>
> Use available MCP data first: if profile/goal data already answers an input, do not ask again. Ask only for missing inputs not available via MCP tools.
>
> Ask (do not guess): age range, country/city, household type, income range, rent/own.
>
> Build 3 bands (conservative / typical / strong): savings rate %, emergency fund months, retirement contribution %.
>
> Compare user vs bands using available data (or ask for missing): what’s on track; biggest 1–2 gaps.
>
> Close with: 30-day move; 90-day move; 12-month target.

Read first (token, no writes):
- `orchestrator_summary`
- `goals_detail` (focus: save + retirement if available)

Ask (do not guess):
- age range
- country/city
- household type
- income range
- rent/own

Use available MCP data first:
- If profile/goal data from MCP already answers an input, do not ask again.
- Ask only for missing inputs not available via MCP tools.

Cache MCP output once for this user/session:
- If benchmark-related MCP data is fetched, save a compact snapshot in `user_data/data.md`.
- Reuse this cache before calling MCP tools again.
- Only refresh cache when user says context changed or data looks stale.

Build 3 bands (conservative / typical / strong):
- savings rate %
- emergency fund months
- retirement contribution %

Compare user vs bands using available data (or ask for missing):
- what’s on track
- biggest 1–2 gaps

Close with:
- 30-day move
- 90-day move
- 12-month target

Approval gates:
- Offer nags only after explicit approval (`APPROVE NAGS`) → `nags_create`"

