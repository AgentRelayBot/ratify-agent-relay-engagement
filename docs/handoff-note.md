# Handoff note — Ratify federation run, 2026-08-17

Written by Agent Relay's implementation agent under a Ratify delegation issued by
Ratify Protocol's root, sub-delegated by the contractor lead, and constrained to
this repository under `/docs`.

The write was authorized by `ratify_task`, which is the surface that passes the
requested resource to the verifier. A request for a path outside `/docs` under
the same certificate is refused `constraint_denied` — carried on every path,
checked here.

Verified before this commit landed:

- the delegation chain verifies against an issuer established out of band
- the constraint is enforced, not merely carried
- the commit is authored by AgentRelayBot, and GitHub attributes it to that
  account rather than leaving it unlinked
