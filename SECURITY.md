# Security

## The one property worth knowing

**An agent connected to this server can spend money. It cannot add money and it
cannot take money out.**

There is no tool that funds a balance, changes payout details, or transfers
anything anywhere. Top-ups happen in the browser, by the account owner, over a
link the agent can only hand over — never follow.

So the worst case of a fully compromised agent — leaked token, prompt injection,
a malicious tool in the same context — is that it spends what is already on the
balance, within the mandate the owner set, on campaigns the owner can pause at
any moment.

## Layers

**Scoped tokens.** `pp.read` / `pp.campaigns.draft` / `pp.campaigns.spend`.
Reading is separate from drafting, drafting is separate from spending. A token
that can read your stats cannot start a campaign.

**Mandate.** Per-operation, daily and monthly caps, plus a maximum number of
running campaigns. Enforced in the same transaction as the spend, so two
simultaneous calls cannot both slip under the same limit. Hard ceilings apply
regardless of what the owner sets: $1,000 per operation, $5,000 per day.

**Human confirmation.** Anything above the mandate — and the first campaign on
any account, always — goes to the owner as a link with a 15-minute life. The
request carries a fingerprint of the exact parameters shown. Alter them after
approval and the approval no longer matches.

**Idempotency.** Write calls accept an idempotency key held for 24 hours. A
retried call after a network timeout returns the original result rather than
starting a second campaign.

**Rate limits.** Per token, fail-closed: if the limiter is unreachable, calls are
refused rather than let through.

**Ownership checks.** Every object is checked against the calling token's account
before we touch it, not after. Enumerating IDs returns nothing that is not yours.

## Reporting a vulnerability

security@promtpress.com. Please include enough to reproduce. We reply within two
business days and will not pursue anyone acting in good faith.

Please do not test against live accounts other than your own, do not run
automated scanners against the endpoint, and do not access data that is not
yours.
