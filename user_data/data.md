# MCP Cache (Persistent Notes)

Use this file to store compact MCP outputs so we can reuse them without repeated MCP calls.

## Cache Record Template
- `cached_at`:
- `source_tool`:
- `scope`:
- `stale_after`:
- `data`:

## Benchmark Cache
- `cached_at`: not set
- `source_tool`: `orchestrator_summary`, `goals_detail`
- `scope`: benchmark vs peers inputs and baseline metrics
- `stale_after`: refresh only when user context changes
- `data`:
  - profile:
    - age_range: unknown
    - location: unknown
    - household_type: unknown
    - income_range: unknown
    - housing_status: unknown
  - baseline_metrics:
    - savings_rate_pct: unknown
    - emergency_fund_months: unknown
    - retirement_contribution_pct: unknown
