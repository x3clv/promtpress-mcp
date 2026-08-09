# Privacy

This covers the MCP server at `mcp.promtpress.com`. The PromtPress account and
dashboard are governed by the main privacy policy at promtpress.com.

## What we store

**Account** — email, company name and country, if provided. Needed to create and
identify the account.

**Access** — a hash of each access token, its scopes, and when it was last used.
We never store the token itself: a copy of our database does not grant access to
anything.

**Activity** — every tool call: which tool, when, by which token, and the
outcome. This is what makes an agent's spending auditable after the fact, and it
is the record we use if a charge is disputed.

**Campaigns and spending** — what you launched and what it cost.

**Connected clients** — the name and callback address an OAuth client registered
with.

## What we do not store

Passwords (there are none — access is by one-time email link), payment card
details (payments are handled by the payment provider and never pass through
this service), and the contents of anything your agent says to you.

## Who else sees it

Nobody, other than what is technically required to run the service: our own
infrastructure, the payment provider for payments, and the email provider for the
confirmation links we send you. We do not sell data and we do not share it for
advertising.

Campaign data goes to advertising platforms only in the form needed to run the
campaign you asked for.

## How long

Activity records: 3 years — they are the audit trail for money that moved.
Expired authorization codes and login links: 24 hours. Revoked refresh tokens:
30 days. Account data: for as long as the account exists, then deleted on request.

## Your controls

Revoke any token, freeze the mandate, or disconnect an agent entirely — all from
the dashboard, taking effect immediately. Write to hello@promtpress.com to export
or delete your data.

## Contact

hello@promtpress.com
