---
name: unipile
description: Use when a GTM workflow needs LinkedIn profile, inbox, connection, or outreach capabilities through the GTM OS Unipile connector.
---

# unipile with GTM OS

## When to use this skill

Use when a GTM workflow needs LinkedIn profile, inbox, connection, or outreach capabilities through the GTM OS Unipile connector.

## What GTM OS uses it for

Messaging add-on (Unipile): LinkedIn invites and messages today; more channels are planned. A LinkedIn app connection cannot send invites or messages. LinkedIn channel adapter for profile/inbox/first-degree reads, connection requests, messages, and weekly connection refresh. Unipile v1 works as before; Unipile v2 is supported but not yet verified on a live account.

Capabilities and operation names are listed below as they appear in the connector package and
coverage map. Discover the live input and output schema with `gtm describe` before invocation;
the registry for the current organization is authoritative if it differs from this static guide.

- Connector capabilities (no operation of their own): read a profile, read the inbox, read connections, send a connection request, send a message. Sends go through `outreach.send_message` and its approval.
- A connector job keeps `unipile_first_degree_connection` current for suppression.
- `outreach.linkedin_seats` (Q) reports the seats of the activated LinkedIn lanes: caps per kind per UTC day and rolling 7 days, warm-up, usage, `noteMaxChars`, whether Unipile is connected and whether an owner accepted LinkedIn's high risk. `outreach.linkedin_webhook_secret` returns the Unipile webhook secret to humans only (owner / admin); agent keys are refused.

## Connect it

Connect it on the Unipile card (Integrations > Other) and choose the version first. Unipile v2 (API key only): an Account API key from the v2 dashboard, a scoped one is best, never a Service Key; there is no DSN; the optional LinkedIn account id starts with `acc_`. Unipile v1 (API key and DSN): the API key, the DSN and the optional LinkedIn account id. The two versions are separate environments with separate sign-ups, logins and keys: a key from one does not work on the other. A connection saved before v2 support has no version and is v1. Replace on the card removes the old connection once the new one passes its test; to keep v1 and v2 side by side while it moves, a person adds the second one under another label (`connections.create`). Accounts copied from v1 to v2 get new ids, and GTM OS 0.3.3 maps them: `outreach.linkedin_v2_mapping` (Q) lists each v1 LinkedIn seat (a lane's seat, or the default account of a stored v1 connection) with the v2 account that names it as its v1 account, and which seats are unmatched or ambiguous (only a LinkedIn account, or one with no type, matches: a seat that only a mail or other account names stays unmatched and is never proposed); it only reads the v2 account list through the stored v2 connection, so that connection comes first. `outreach.propose_linkedin_v2_mapping` (M; you pass no ids) proposes the matched lane seat changes as one change set, then the usual path: a person approves and runs it in Approvals (never you) and a person signs the new lane versions in Environments > Go live. Until then the live lanes and the v1 connection are unchanged and v1 keeps sending. Unmatched and ambiguous seats are never changed, and the v2 connection's default account is set by a person on the Unipile card (the plan's `manualSteps` name it). Owners and admins find the same plan on the Unipile card (Check accounts, then Propose the change). Each LinkedIn send records the connection it went through, and reply capture reads each seat through the connection of its newest send (the default one if that connection was removed), never through the other version: after a Replace from v1, replies on threads last sent through v1 are not read until that seat sends through v2. On the instance, `.env.example` names `UNIPILE_API_KEY` and `UNIPILE_DSN`: the key alone means v2, the key with a DSN means v1, both unset means fixtures.

Unipile connection authorization is account-based; use the exact permissions shown by the Unipile account connection flow. The GTM OS connector declares the required API host and account binding, not an OAuth scope string. Do not request unrelated account access.

Use the provider's place in the console when present: Integrations > Apps for apps, Integrations > Agents for model keys, Integrations > Other for key cards and MCP servers, or Settings > Connected accounts for a Google or Microsoft sign-in. For CLI setup, inspect
`gtm connect --help` and use the provider name supported by the installed CLI; do not guess
flags or paste credentials into command history. Restart/reload the configured instance only
through its documented operator workflow.

## Canonical data

- Reads LinkedIn profiles, inbox, connections.
- Refreshes org-scoped `unipile_first_degree_connection`, used as a suppression source.
- Connector declarations include outreach capabilities; do not claim arbitrary LinkedIn profile data is stored in another `gtm.*` object without checking the operation output.

Read and write records through registered operations and `gtm.*` objects only. A vendor-side
record is not automatically a canonical GTM OS record; use the connector's declared mapping and
retain source provenance. Do not infer fields from the vendor API.

## Governance and safety

LinkedIn sends are high-risk and OFF by default: every LinkedIn send is refused until an owner or admin accepts the risk (`broker.accept_high_risk`: human only, an owner or admin accepts it directly). You cannot accept it: when asked, say plainly that a person (an owner or admin) accepts it in the console, in Settings > Safety > High-risk channels or on the Unipile card in Integrations > Other; `outreach.linkedin_seats` shows whether it is accepted, by whom and when. There is no operation to withdraw an acceptance. After that each send is proposed and follows the org's approval policy, inside the seat's caps and warm-up; a send over a cap is held until room opens, never dropped. Never bulk send, evade platform limits, or target a suppressed/opted-out person. The first-degree snapshot exists specifically to prevent connection requests to existing connections. Never ask for, print or store the webhook secret.

- E-class/customer-facing writes are proposed for approval; the org's approval policy decides who approves them (never the proposing agent).
- Respect consent, suppression, unsubscribe, and do-not-contact state before any person-level action.
- Honor configured spend/budget caps. Do not retry a billable request blindly after timeout.
- Keep connection secrets in the sealed connection or server environment. Never print or commit them.

## Common errors and recovery

- Fixture response: credentials or connected account are absent; don't mistake it for live data.
- Key rejected (401): a key from the other Unipile version, or a Service Key on v2. On v1 also check the DSN.
- "Unipile v2 has no DSN": a v2 connection was given a DSN. Remove it, or choose Unipile v1.
- Account id refused on v2: v2 ids start with `acc_`. Accounts copied from v1 to v2 get new ids: move the lane seats with `outreach.linkedin_v2_mapping` and `outreach.propose_linkedin_v2_mapping` (see Connect it), and a person sets the v2 connection's default account on the Unipile card; a seat that still holds a v1 id is refused when it is used.
- Rate limited (429) on v2: wait the time Unipile gives (`retryAfterSeconds` in the error details) before the next read; a send is never retried blindly.
- LinkedIn post reads on v2: not available yet. Use a Unipile v1 connection for post engagement.
- Account not found: reconnect the LinkedIn account and verify its account ID.
- Send disabled/rejected: keep the safety default; do not enable or retry without explicit human authorization.

- Check the connection state and provider health before retrying; use the connector's fixture mode only for development.
- Read the operation error and lineage/receipt before changing inputs or repeating a write.
- If the provider is not registered, stop and report that limitation; do not call the vendor directly as a workaround.

## Do

- Read the connector entry in `docs/gtmos/reference/connections.md` and the current `gtm describe` schema before a new integration action.
- Start with a read or one narrowly scoped test, confirm provenance, then scale within the approved budget.
- Ask a human to resolve missing consent, expired credentials, or approval-required actions.

## Don't

- Don't invent endpoints, scopes, operation names, or object fields.
- Don't bypass GTM OS governance with direct vendor writes or direct database edits.
- Don't send messages, change campaigns, or publish content without the operation's approval path.

## Official vendor documentation

https://developer.unipile.com/

GTM OS reference: `docs/gtmos/reference/connections.md` (installed by `gtm init`) and the live `gtm describe` schema.
