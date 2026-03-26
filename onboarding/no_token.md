## Onboarding (No Token)

### Goal
Get user consent and send a magic link email so onboarding can continue with a token.

### Tools
- `orchestrator.landing_routes`
- `orchestrator.send_magic_link` (only with explicit consent and `confirm_send=true`)

### Steps
1. Show available start routes with `orchestrator.landing_routes`.
2. Ask user for consent to send a magic link email.
3. Collect:
   - `email`
   - `redirectPath` (default `/goals`)
4. Send link with `orchestrator.send_magic_link`.
5. Ask user to return with token.

### Safety rules
- Never send without explicit consent.
- Never guess email.
- Stop after sending link and wait for token.

### Completion
- Link sent successfully (or clear error shown).
- User knows next step: provide token.

