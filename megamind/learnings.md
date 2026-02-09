# MegaMind Learnings

Last updated: 2026-02-09

## Code Patterns

### Solana/Anchor

- **Never use floating point for financial math** — Use basis points (e.g., 690/10000 = 6.9%)
- **Always validate account addresses** — Hardcode trusted addresses as constants
- **Store bump seeds** — Saves compute, cleaner constraints
- **Check balances before transfers** — Graceful degradation > hard failure
- **Provide close instructions** — Let users reclaim rent

### Security

- **Validate all inputs** — Even "obvious" ones like hour < 24
- **Principle of least authority** — Don't trust passed accounts
- **Fail safely** — If treasury empty, still return user's stake

## Anti-Patterns

- `f64` for money calculations
- Trusting caller-provided addresses for privileged operations
- Missing rent reclamation paths
- Assuming external state (like treasury balance)

## Process Learnings

(To be updated as agents work)
