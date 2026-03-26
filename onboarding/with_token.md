## Onboarding (With Token)

### Goal
Read user context, propose a practical plan, and only create follow-up nags with explicit consent.

### Tools
- Read:
  - `orchestrator_onboarding`
  - `orchestrator_summary`
  - `goals_overview`
  - `goals_detail`
- Write (approval required):
  - `goals_upsert_goal`
  - `nags_profile_set_timezone`
  - `nags_parse`
  - `nags_create`

### Flow
1. Read context with `token`:
   - `orchestrator_onboarding`
   - `orchestrator_summary`
   - `goals_overview`
2. Ask which goal to focus first:
   - save / home / invest / insurance / tax / retirement
3. Read details for focus goal with `goals_detail`.
4. Propose a simple plan:
   - north star
   - milestones
   - weekly actions
5. Ask user to approve plan.
6. Optional save-back:
   - only call `goals_upsert_goal` after explicit approval.
7. Ask if user wants reminder nags.
8. If yes:
   - confirm timezone, channel, reminder times
   - show proposed nags
   - only call `nags_create` after explicit approval.

### Safety rules
- No writes without explicit approval.
- No scheduling without timezone.
- Start with 2-3 nags max.

### Completion
- Plan approved (or intentionally declined).
- If approved for reminders: nags created and summarized.

