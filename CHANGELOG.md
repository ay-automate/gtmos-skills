# Changelog

All notable changes to this repository. Versions follow [Semantic Versioning](https://semver.org/); each release is a git tag with `manifest.json` attached.

## 0.6.5 (for GTM OS 0.3.3)

Built on 0.6.4 as released. Every behaviour documented here is merged on GTM OS main (`22a1e01be`: PRs #222, #224, #225, #226, #227, #228, #229, #230, #231, #232, #233, #234, #235, #236, #237, #238, #239, #240, #241, #242, #243, #244, #245, #246, #247, #248, #249, #250, #251, #252, #253, #254, #255, #256, #257, #258, #259 and #260). Skills marked as rendered by the CLI are generated from the GTM OS CLI source; their new text reaches that source with the GTM OS change that moves the CLI to this release (the 0.6.5 CLI patches), so they match the CLI once that change merges. #222 (upgrade help), #227 (new organizations start with Dry Mode on, every engine dry and paid or outward job kinds off, as the skills already say), #228 (the workspace colour in the console), #234 (the console's upgrade banner names the commands, and `gtm upgrade` ends with a restart checklist) #235 (the held-reindex banner's colours), #239 (a Next step card on Mission Control > Today, with no new operation), #241 (small fixes in the console and in the CLI's restore help), #245 (internal checks), #254 (a CLI test now reads `review.csv` and `review.html` as file names), #258 (the console's merge-field picker lists custom fields) and #259 (a test fix) needed no skill change.

Console locations, as GTM OS main names them:

- `gtmos-onboarding` sends the user to the items of the console's Setup rail (Welcome, Connect your AI, Your company, Starting point, Connect your data, Your definitions, Rules and people, Build and launch) instead of the old screen names, and maps its seven runbook screens to the eight rail items. `composio` names Setup's Connect your data step.
- `gtmos-setup` sends the model key to Setup > Connect your AI or Integrations > Agents and names the eight-step Setup rail.
- The connector skills say where each provider connects now that the Connections page only redirects: Integrations > Apps, Agents or Other, or a Google or Microsoft sign-in on Settings > Connected accounts (`hubspot`, `salesforce`, `cal-com`, `gmail`, `google-calendar`, `ga4`, `gsc`, `ads`, `resend`, `webform`, `nango`, `output-docgen`, `slack`, `model-providers`, `unipile`); `gtmos-mcp` and `composio` place MCP servers under Integrations > Other. `gtmos-onboarding` sends a new app's sign-in to Integrations > Apps, and `gtmos-source-mapping` maps an app from its Data tab (a mapping pack, or Map by hand). All are rendered by the CLI.

Unipile v1 and v2 (GTM OS 0.3.3, PR #225):

- `unipile` says v1 works as before and v2 is supported but not yet verified on a live account, and how to connect each version on the Unipile card (Integrations > Other): v2 takes an Account API key only (no DSN, an optional `acc_` account id), v1 the API key and the DSN, and a key from one does not work on the other. A connection saved before v2 support is v1. Replace on the card removes the old connection once the new one passes its test; to keep v1 and v2 side by side while it moves, a person adds the second one under another label. Reply capture reads each seat through the connection of its newest send, never through the other version, so after a Replace from v1 the replies on threads last sent through v1 are not read until that seat sends through v2. Its errors cover a key from the other version, a DSN given to v2, a v1 account id on v2, the v2 rate limit and LinkedIn post reads, which are not on v2 yet. The docs link is Unipile's developer documentation. `gtmos-setup` step 6 names both versions. Both are rendered by the CLI.

Who approves, and who runs an approved change (GTM OS 0.3.3, PR #226):

- `GTMOS-RULES` rule 2, `gtmos-onboarding` rule 7 (Four-eyes), the approval policy lines of `gtmos-setup` (step 7) and the definition lifecycle of `gtmos-engine-catalog` say it per policy. Under "A second person must approve" (`second_person_required`, the default) another owner or admin approves, then the approver or any other member runs it (never the proposer nor the person whose agent proposed it). Under "I can approve my own changes" (`self_approval_allowed`) an owner or admin signed in as themselves may approve their own change and their own agents' changes, and run them. Approving does not run a change: running is a separate step ("Run it now"). Who may approve and run is unchanged since GTM OS 0.3.2; only the wording is new. Rule 2 adds that an agent approves or runs only under a solo approval grant, inside its limits; outside Dry Mode a send or any other outward effect stays a person's under such a grant. `gtmos-onboarding` also says signing per policy, at Launch and in the `definition.sign_many` row: under the default a teammate other than the proposer signs (and approves each promotion); under self-approval an owner or admin signed in as themselves may sign their own (and approve their own promotions). The other "a different person approves" lines describe the default policy. `gtmos-onboarding`, `gtmos-setup` and `gtmos-engine-catalog` are rendered by the CLI.

Recommendations (GTM OS 0.3.3, PR #224):

- `recommendation.withdraw` ends a recommendation whose premise turned out false, with a reason, even one already acted on. It cancels nothing: it returns the tasks the approved action created, for a person to cancel. It is a person's (an owner or admin signed in; agent keys are refused): `GTMOS-RULES` rule 9, `gtmos-onboarding` (operation row, what an agent does instead, the recommendation loop) and `gtmos-engine-catalog` (rendered by the CLI from the PR's own text).

A company without a website (GTM OS 0.3.3, PR #229):

- `gtmos-onboarding`: with no website, the agent asks what the company sells, who it sells to and the problem it solves (proof and notes are optional), shows the user the text and, once they agree, saves it with `research.workspace_profile.set` (an owner or admin, or their agent with the `build` scope; it spends nothing). The build and the definition cards read it like a website profile ("used your description", cited as "your company description"); in the console it is "No website yet? Describe your company" on Setup > Your company. Over a typed description `research.workspace_profile.refresh` answers CONFLICT until the person agrees to pass `replaceTyped: true`. The `site` build step now reads the typed description too. `gtmos-marketing-positioning` notes that the profile's `source` says whether it was read from the website or typed.

LinkedIn in sequences (GTM OS 0.3.3, PR #230):

- `gtmos-engine-catalog` (Outreach): one sequence can mix email and LinkedIn steps. `sequence.create` and `sequence.update` take `lanes: { email, linkedin }`, and each step's draft binds the lane of its channel. A sequence whose steps use a channel without a lane is refused with the plain reason ("needs a LinkedIn lane for steps 2 and 4"), and at run time such a step is held with the fix. A reply on either channel ends the sequence for that person. `sequence.members` returns `heldDraft` for a held step, and an explicit `laneKey` on `outreach.send_message` wins over the lane stamped on the draft (recorded as `laneChange`) and must be of the message's channel. `outreach.linkedin_seats` now shows who accepted LinkedIn's high risk and when. `gtmos-outreach-sequences` binds a plan with email and LinkedIn steps with `lanes` instead of `lane`.
- `unipile` and `gtmos-engine-catalog`: an agent cannot accept LinkedIn's high risk. Asked to, it says that an owner or admin accepts it in Settings > Safety > High-risk channels or on the Unipile card (Integrations > Other). There is no operation to withdraw an acceptance. Both are rendered by the CLI.

CRM sync status (GTM OS 0.3.3, PR #231):

- `composio` (rendered by the CLI) lists a CRM sync run's statuses, with the new `partial` ("Partly synced": some objects synced, and `failedObjects` names each object that could not be read, with the plain reason; the next run reads it again). A failure of one object leaves the others synced; a key, expiry, rate-limit or setup failure stops the whole run. `key_missing_permissions` on a sync (the integrations service answered 403) means the project key cannot run tools: a person creates a key with full project access and pastes it in Integrations > Apps. `connection` in `crm.sync_status` is the account the sync uses, and a `rollbackNote` only says an earlier connection is kept for rollback safety. The run's `externalLogId` is for support. Verifying live now asks for a recent `succeeded` run.

Dry Mode holds the search reindex (GTM OS 0.3.3, PR #232):

- `GTMOS-RULES` rule 1, `gtmos-engine-catalog` (Dry Mode and the AI hold; Search index; rendered by the CLI) and `docs/connecting-gtmos.md` no longer say that search indexing is outside the hold. Embeddings are still outside the AI hold, but Dry Mode itself holds every search reindex, with the AI hold on or released: no embedding provider is called and nothing is spent, `search.reindex_now` answers `held_by_dry_mode`, and `search.index_status` lists what is held (`heldByDryMode`). Turning Dry Mode off does not start the held work: the next `search.reindex_now` does. Embedding a search query is not held. A definition change in dev or staging no longer queues a reindex; the same change reaching prod does.

The owner password leaves `.env` (GTM OS 0.3.3, PR #233):

- `gtmos-setup` (rendered by the CLI) no longer says that the instance `.env` holds the passwords. `gtm setup` keeps the owner password, and a team approver's, in the OS credential store or, where there is none, in a sealed private file in the CLI's config folder (`owner-secrets`), outside the workspace; the agent never opens that folder or reads the password from the OS store. `<instance dir>` is the folder `gtm setup` ran in, and `gtm login --instance` finds the password itself and never prints it. The setup summary tells the person to see their console password with `gtm login --instance instance --as owner --reveal`, run in their own terminal (it refuses agents and pipes), and, for a team, to hand the approver theirs with `--as approver --reveal-once`, which shows it once. An install from before 0.3.3 still signs in with its `.env` value, and the person is told that `gtm doctor --dir <instance dir>` (or `gtm up` in that folder) moves it into the store. When no password is stored, the person stores it again with the `gtm setup` command the CLI names; the agent never asks for it.
- `gtmos-setup` step 4 (rendered by the CLI, PR #238) names the fallback when the agent should not run the one `gtm login --instance` call that mints its key (no instance folder on this machine, or the person keeps the owner sign-in to themselves): the person creates the key in the console (Settings > Developer > Create agent key) or with `gtm token create --name claude-code --client claude-code` in their own terminal, passes it to `gtm init --key` themselves and sets `GTMOS_AGENT_TOKEN`. The workspace `CLAUDE.md` that GTM OS writes now allows that one call only, never with `--reveal` or `--reveal-once`.

Paid lookups and signal scans (GTM OS 0.3.3, PRs #236, #237, #238, #247 and #250):

- `gtmos-looot` (rendered by the CLI): a `capability.acquire` with an `idempotencyKey` claims the key before anything is quoted or held. The same call again returns the first result at cost 0 (`replayed: true`, `firstCostUsd`), a call made while the first is still running is refused as in progress, and the same key with other args is a `CONFLICT` (a new row in its errors table); a lookup that fails or needs approval frees the key. The stored answer is removed after 30 days (#250): a replay then still costs 0 but returns no data (`answerExpired: true`). Since #247 a lookup sent for approval carries its key into the approval, so the approved run is booked once under it; `capability.submit_async` takes the key the same way (a repeat returns the first job, and the key stays with a job the provider accepted); a key reused across the two calls is a `CONFLICT` (`idempotency_key_mode_mismatch`), and an async job past its 30 days is refused (`idempotency_record_expired`), both in its errors table. A cached field older than `maxCacheAgeDays`, or answered by a different provider binding, is looked up again and the result says why (`cacheMiss`). Its table of upstream skills says, as GTM OS main does since #238, that signals come from `signals.scan_now` and that a `capability.acquire` of `research.jobs` or `research.news` only returns data and records no signal.
- `gtmos-engine-catalog` (rendered by the CLI): `signals.scan_now` takes `capabilities`, runs and pays for only the ones named (an unknown name is refused), and takes `maxAccounts`; `signals.scan_status` lists a `disabled` run. An owner or admin pauses or resumes the daily scan on the Signal scan card, which sets `enabled` in the scan's feature flag and keeps the rest of it (through the API: `flags.list` to find it, `flags.get`, then `flags.set` with the whole value); a paused scan spends nothing. Enrichment: a lookup that answered but filled nothing says why (an empty payload, or the payload's top-level keys).
- `gtmos-signals-hiring` scans only the jobs lookup (`capabilities: ["research.jobs"]`), `gtmos-signals-funding` only the news and company lookups, and `gtmos-signals-account-digest` names `capabilities` and the paused scan. `gtmos-leads-prospecting` no longer says that `research.jobs` and `research.news` lookups record triggers: the signal scan does.

Passkeys for sensitive grants (GTM OS 0.3.3, PR #240):

- `gtmos-setup` (rendered by the CLI) says that the step-up factors in the console's Settings > Security (passkeys, new in GTM OS 0.3.3, and the authenticator app) are the person's own: the agent never adds, uses or removes one for them, not even with a browser tool or a virtual authenticator, and never asks for an authenticator code. Their operations refuse agent keys. Passkeys are opt-in, never asked at sign-in, and nothing requires one yet.

Sequences, the Unipile v2 move and the signal scan (GTM OS 0.3.3, PRs #242, #243, #244, #246 and #248):

- `gtmos-outreach-sequences` lists the merge fields a step template takes, now with the org's custom fields (`{{custom.<field>}}` from the contact, `{{account.custom.<field>}}` from its company, in email and LinkedIn steps), the `{{field|default}}` default, the refusal of an unknown or undefined field when the plan is written or signed, and the held step when a contact has no value and no default. Every merge value, built-in or custom, is sent as one line of at most 500 characters (#248). Its worked example used `{{companyName}}`, which GTM OS refuses; it is `{{company}}` now. `gtmos-outreach-linkedin` says a LinkedIn note and message take the same merge fields. The GTM OS CLI's skill contract test lists `account.custom` as the prefix of a merge token, not an operation (in the 0.6.5 CLI patches).
- `unipile` (rendered by the CLI): accounts copied from v1 to v2 are matched by `outreach.linkedin_v2_mapping` (read only) and moved by `outreach.propose_linkedin_v2_mapping`, which proposes the matched lane seat changes as one change set that a person approves, runs and signs. v1 keeps sending until then, unmatched and ambiguous seats are never changed, and a person sets the v2 connection's default account on the Unipile card, where owners and admins also find the same plan. This replaces copying the new ids by hand. Only a LinkedIn account (or one with no type) matches a seat: a seat that only a mail or other account names stays unmatched and is never proposed (#248).
- `gtmos-engine-catalog` (rendered by the CLI): the Signal scan card is on the console's Signals page (#243), and a `capabilities` filter only narrows the workspace's configured scan, so a lookup the scan is not configured to run is refused (#244). `gtmos-signals-hiring` and `gtmos-signals-funding` say the same.

Envelopes for agents' record edits (GTM OS 0.3.3, PRs #251 and #256):

- `GTMOS-RULES` rule 2: an owner or admin signed in as a person may grant an agent an envelope for record edits (`envelope.grant` with `recordEdits`, or since #256 the console's Settings > Safety, "Let an agent edit records"). The agent's `canon.edit` or `canon.edit_many` that only updates the fields it names (`researchStatus` or named custom fields) on existing accounts and contacts, within its limits and a window of at most 7 days, is approved by the envelope and applied in the same call; Approvals names the envelope and who granted it, and the agent says the edit was applied under that envelope. Everything else still waits for a person. Rule 9 lists `envelope.grant` and `envelope.revoke` with the operations that refuse agent keys.
- `eval-reviewer`: a record edit approved by an envelope is not a self-approval; the reviewer checks that it stayed inside that envelope (`envelope.get`, `recordEditUsage`).

Research outcomes (GTM OS 0.3.3, PR #252):

- `gtmos-research-account` and the `sales-researcher` agent read `lastOutcome` from `research.subject.get`: why the last finished research found what it did, with a named reason when it found nothing (`no_company_object`, `empty_payload`, or why the run was skipped), the answer's keys (never its values) and a detail line. The agent reports that reason instead of guessing.

What is due today (GTM OS 0.3.3, PR #253):

- `gtmos-outreach-sequences` and the `gtm-operator` agent read `outreach.touches_due_today`: the held sequence drafts, members due a step and open tasks due by the end of today in the org's time zone (overdue included), with the oldest one, a title and never message text. From an agent it always answers for the person the agent works for, so touches on accounts and contacts nobody owns are left out. The operator's brief now says what is due today.

The Approver seat (GTM OS 0.3.3, PR #249):

- `GTMOS-RULES` rule 2: an owner or admin may give a person the Approver seat (Settings > Members). An approver decides only waiting outbound messages in the console's Review (approve, edit the text then approve, or reject with a reason), never one they proposed, even under "I can approve my own changes", never a config change and never the run; the seat's operations refuse agent keys.
- `gtmos-setup` step 7 (rendered by the CLI) explains the seat: invited, or a member moved to it, in Settings > Members (`gtm member add` gives only member or admin), deciding in Review, and a team still needs an owner or admin approver for config changes. `gtmos-onboarding` (rendered by the CLI) adds the built-in Approver profile to the seats it warns about: only for a member whose role is Approver.

The headcount binding refresh (GTM OS 0.3.3, PR #255):

- `gtmos-engine-catalog` (rendered by the CLI), Enrichment: an org that applied a blueprint before 0.3.2 still holds the older `enrich.headcount` binding. `blueprint.refresh_check` says per environment whether it is current, an older shipped version, customized or absent; only an older shipped version is refreshed, by `blueprint.refresh_propose`, which proposes the shipped version in dev for a person to approve, sign and promote. A customized binding is reported with its differences and never written.
- `gtmos-setup` (rendered by the CLI), step 4: what the `gtm doctor` line about the headcount binding means, and `gtm blueprint refresh-check` then `gtm blueprint refresh-propose`.

Sends follow the approval policy (GTM OS 0.3.3 wording; PRs #257 and #260):

- No text claims any more that every send always needs a person: a record-edit or gate-rule envelope and a solo agent grant can approve under some policies. `GTMOS-RULES` rule 2 says who approves follows the organization's approval policy (by default a person), that outside Dry Mode a send or any other outward effect stays a person's under a solo grant, and that an agent reports a proposed send as following the policy, with the approval's state, never promising a review. The same wording replaces the absolute lines in `gtmos-outreach-cold-email`, `gtmos-outreach-linkedin`, `gtmos-lifecycle-email`, `gtmos-marketing-launch`, `gtmos-marketing-lead-magnets`, `gtmos-sales-enablement`, `gtmos-sales-follow-up`, `gtmos-signals-funding`, `gtmos-leads-inbound-triage`, `gtmos-content-social`, `gtmos-ops-marketing-loops`, the eleven subagents' rules line, `docs/connecting-gtmos.md`, `docs/authoring.md`, the README and the catalog summaries.
- Rendered by the CLI: the governance line every connector skill shares, `resend`'s send line, `unipile`'s LinkedIn send line, and `gtmos-setup` (the team question and step 7) say the same.
- #260 moved the console and the GTM OS docs to the same wording. Rule 2 also states the one fixed kernel rule they keep: a first message to a net-new contact (never contacted before) always waits for a human approval, at every autonomy level, envelope and policy; and a record-edit envelope never approves a send. The README FAQ and envelope bullet and `gtmos-ops-marketing-loops` (description and catalog summary) say the same.
- #257: `GTMOS-RULES` rule 2 adds that `envelope.grant` warns, never refuses, when a listed custom field feeds a sequence, scoring model, play, segment or predicate.

Content fixes:

- `gtmos-marketing-plan`: row #134 of `idea-cross-reference` drops a cross-cut note that had no Referral row.
- `gtmos-content-social` (body and description) and the `unipile` catalog summary: LinkedIn messages and connection requests through Unipile are no longer called human-only sends. Once an owner or admin, signed in as a person, accepts LinkedIn's high risk (`broker.accept_high_risk`, itself approved), an agent proposes each one (`outreach.send_message`) and it follows the approval policy.

## 0.6.4 (for GTM OS 0.3.1 and 0.3.2)

Rebased on 0.6.3; the 0.6.3 change (rule 8 names `proof.draft_from_sources`, `seo_geo.accuracy_fix` and `seo_geo.suggest_tracked_prompts` in the spends-inline list) is kept as released.

GTM OS 0.3.2 content (refresh, nothing new is documented that is not merged on GTM OS main):

- Outreach draft quality: `gtmos-outreach-cold-email` (new step 3b), `gtmos-outreach-sequences`, `gtmos-outreach-first-lines` and `gtmos-engine-catalog` state the send-ready rubric (at most 90 words, one low-friction ask, one verified fact or no personal opener, no outcome promise, subject of at most 6 words, one language), the best-effort send-gate lint (blocks and warnings, brand safety checked before hygiene) and `outreach.lint_drafts` with its `quality` input (default false).
- Bulk discard is a person's: `GTMOS-RULES` rule 9, `gtmos-engine-catalog`, `gtmos-outreach-cold-email`, `gtm-operator` and `customer-success-manager` say an agent never discards held drafts in bulk (Approve lane, `actions.undo`); `sales-researcher` and rule 9 say a status on `signals.record` is a review a person makes.
- Signals: `gtmos-engine-catalog` and `docs/connecting-gtmos.md` describe `signals.record` (unverified for agents; a person's `supported` or `disputed` runs the audited review, `disputed` needs a `reviewNote`, `retracted` is refused in favour of `signals.retract_signals`), the console Record a signal form and its gate sentence, and the signal date rule (real date, not before 1990-01-01, not more than 24 hours ahead; also in `gtmos-signals-funding`, `-hiring`, `-job-changes`).
- Score: only prospect and customer accounts are scored (`gtmos-engine-catalog`, `gtmos-score-icp`, `gtmos-leads-inbound-triage`); the console shows the engine as Qualification.
- Scoring exclusive groups and the editable Setup scoring card (GTM OS PR #219): `gtmos-engine-catalog`, `gtmos-score-icp` and `gtmos-onboarding` say a scoring rule takes an optional `exclusiveGroup` (of the matching rules in one group only the highest counts, ties go to the first; a group needs at least two rules that add points; none on a signal-strength model; models without groups score as before), that the "How we rank accounts" card edits each signal's points (-500 to 500), group name and the fade days per signal family (1 to 730) and only proposes a version a person signs (a model with its own segments stays locked), and that the ICP card has an optional group per trait.
- CRM sync: `composio` and `docs/connecting-gtmos.md` name `crm.sync_preview`, the prospect-only-with-evidence rule and the "archived in GTM OS" wording.
- UI truths: `slack` (app connection posts alerts only), `gtmos-routing-lead-ownership` (one member), `gtmos-seo-geo` (no claim that structured data makes a page citable or any change guarantees a citation; readiness is a rough check).
- `gtmos-engine-catalog`, `gtmos-onboarding`, `composio` and `slack` are rendered by the CLI: re-vendor with the matching CLI text (`cli-source-0.6.4-refresh.patch`, then `cli-source-0.6.4-refresh-219.patch`).

Neutral examples and ownership (no client, company or person is named):

- `gtmos-marketing-plan`: the reference example is now an invented company, Example Co (example.com), in `references/example-plan.md`, replacing the earlier example (`plan-template`, `client-types` and `ops-stack-mapping` point to it). The worked examples, metrics and page lists in `aarrr-framework`, `client-types`, `current-state-rubric`, `funding-stage-unlocks`, `idea-cross-reference` (143 entries, four cross-cut ideas), `measurement-framework`, `ops-stack-mapping`, `plan-template` and `SKILL.md` describe no real company, person or engagement.
- `ga4`: the purpose line names no pilot. It is rendered by the CLI; GTM OS main already renders the same line, so the re-vendor needs no extra CLI change for it.
- `webform`: the description names no product of another company; the skill is byte-equal to what the GTM OS CLI renders.
- Subagents: the human-only lines name only operations GTM OS keeps for a person. `customer-success-manager` may edit its own held draft (`outreach.edit_draft`), `gtm-operator` lists flagged drafts (`outreach.lint_drafts`) and never discards them in bulk, and `sales-researcher` may record a signal (`signals.record`) only unverified, since verifying is a person's review in Signals > Review.
- Sample email addresses on real domains use example.com (`gtmos-analytics-attribution`, `gtmos-marketing-cro`, `gtmos-routing-lead-ownership`, `gtmos-sales-enablement`); the generic Acme placeholder stays.
- The README, `docs/connecting-gtmos.md` and `llms.txt` link GTM OS to its documentation and releases; the marketplace owner and the third-party notices name the GTM OS project.

Docs and discoverability (no skill, subagent, notice or licence file changed, so `manifest.json` is unchanged):

- README rewritten in the GTM OS design: the GTM OS logo for light and dark themes, a one-sentence definition, badges, a value table, install for the Claude Code plugin marketplace, Codex, the `gtm` CLI and a manual copy, *Skills by job*, *How it works with GTM OS* and an FAQ. The Codex user folder is now `~/.agents/skills` (as the Codex docs name it), not `~/.codex/skills`.
- `CONTRIBUTING.md`, `SECURITY.md`, `docs/authoring.md` and `docs/connecting-gtmos.md` share the same header. `docs/authoring.md` no longer tells authors to mark operations "(when available)", which lint refuses, and explains how to write a description agents can match. `docs/connecting-gtmos.md` rules 4 and 7 match `GTMOS-RULES` (new organizations start with Dry Mode on; a person's yes for each paid run).
- `build` also writes `llms.txt` (an index of the repository for AI agents, see llmstxt.org), a *Skills by job* table at the top of the README index, the count badges, and `keywords` on each marketplace plugin. `catalog.json` gets sharper category blurbs and keywords; two labels change (*Outbound and lead generation*, *Paid ads*), plugin names do not.
- Lint also checks image paths (`src`, `srcset`) and `#anchor` links in the repository's own docs.
- Brand files: `.github/assets/brand/` (the GTM OS lockups, unchanged) and `.github/social-preview.png` (1280x640, for the repository's social preview).
- Checked against GTM OS main: the README, `catalog.json` and `llms.txt` say a person approves every send by default (an owner or admin can give an engine autonomy to act within caps); going live takes an owner or admin turning Dry Mode off and setting each engine live; an agent may turn Dry Mode on or set an engine dry; a sole owner can let one agent sign reviewed definition kinds or approve some setup work in solo mode, never a send. The badges use the GTM OS ember and ink colours. The Codex manual copy is one `cp`.

- `GTMOS-RULES` rule 8 (decision, 2026-11-29): an operation that spends inside its own call runs from an agent working with a person (a Claude Code or Codex session, or one of the role subagents) only after that person approved a quote for that exact run (quote, show the price, wait for the yes, pass the quoted amount as the cap); without that yes the agent hands the run to the person. The runtime pack agents (`packages.agents`) stay never granted these operations: the registry refuses the grant. This matches what the eight role subagents already did and what the ten skills with a Spend note, `gtmos-leads-prospecting`, `gtmos-looot` and `gtmos-engine-catalog` now say; it replaces "never granted to pack agents", which was wrong for a session working with a person.
- `GTMOS-RULES` rule 1 and `gtmos-engine-catalog`, `model-providers`: the AI hold. AI calls (`model.call`, AI field fill, Studio drafting, the journey stage-map suggestion, the adapter AI mapping) are held only while Dry Mode is on, unless an owner or admin released the hold (`policy.dry_mode.ai_hold.set`, human only; read as `aiHold`). Embeddings and search indexing are outside the hold. Rule 2 covers the solo workspace, rule 9 `model.connect` and the AI-hold switch, rule 11 the real default: the justification and risk-tier flags are off at 0.3.1.
- `gtmos-onboarding`: the `scoring` (How we rank accounts) row is in the build-steps table (the whole drift that failed the CLI `skills-release` test); the justification and risk-tier lines no longer claim the flags are on by default.
- `gtmos-setup`, `gtmos-source-mapping`, `docs/connecting-gtmos.md`: the justification sentence says required only where the instance enforces it (off by default as of 0.3.1), not "from 0.2.7". `gtmos-setup` is rendered by the CLI: re-vendor and refresh the released-skill hashes with it.
- `gtmos-mcp`, `gtmos-source-mapping`: `mcp_servers.add` is not human only (an agent key may add, test and remove a server, never with `toolEffects`); `mcp_servers.set_tool_effects` is.
- `gtmos-engine-catalog`: `outreach.edit_draft`; `sequence.step.skip` and `.snooze` (a signed-in owner or admin only); the agent lifecycle (`agent.history` and `agent.cost` reads; `agent.pause`, `.resume`, `.deploy`, `.rollback` human only); a Dry Mode and AI hold bullet; `enrichment.policy.set` is a proposal for an agent.
- `composio`: never accept the project key pasted in chat. `gtmos-looot`: quote and a yes before any paid call (replaces "~100 paid calls"). `output-docgen`: wrong repository URL replaced. `model-providers`, `hubspot`, `gmail`, `resend`, `cal-com`: AI hold, API limits and restricted-scope facts, trigger description.
- Content and method fixes: A/B sample-size table, ops-marketing-loops (no unattended publish, send or spend), unproven copywriting statistic removed, content-social publishing, FAQPage and HowTo rich results, llms.txt claim, missing `assets/` templates in seo-plan, standing "yes" in signals-account-digest, FTC Click-to-Cancel (vacated in 2025) no longer cited as current law, speed-to-lead SLAs, first-name subject, and more.

## 0.6.3 (for GTM OS 0.3.1)

- `GTMOS-RULES` rule 8: the spends-inline list now names `proof.draft_from_sources` (it reads the website through `capability.acquire`), `seo_geo.accuracy_fix` and `seo_geo.suggest_tracked_prompts` (each calls the org's model inside its own call). The list matches every operation the GTM OS registry flags `spendsInline` that an agent could call.

## 0.6.2 (for GTM OS 0.3.1)

- `gtmos-setup`: `connections.test`, `connections.preflight` and `crm.sync` run directly with a granted agent key (rate-limited); `mode: "propose"` keeps the approval path.
- Go live signing: running the approved `config.apply` already sends the new definitions for signing, so skills no longer tell a person to call `definition.propose_for_signing` after it. A human then runs `definition.sign` / `definition.sign_many` (older drafts: `definition.propose_for_signing` or the Drafts group in Go live). The lifecycle line is now: ChangeSet approved and run (proposed for signing in the same step) -> a different human signs (a solo owner under `self_approval_allowed` signs their own). Touches `gtmos-engine-catalog`, `gtmos-outreach-sequences`, `gtmos-revops-lifecycle`, `gtmos-score-icp`.
- `gtmos-onboarding` wizard lines: `onboarding.card.skip` is a person only (agents are refused; tell the person to press Later), and `onboarding.get` `satisfiedCards` are definitions signed in dev or prod and settings a person saved, never a proposal.
- OpenRouter embeddings: `model-providers` and `gtmos-engine-catalog` say embeddings come from OpenAI, Gemini or OpenRouter (`openai/text-embedding-3-small`, width-checked; OpenRouter rejects any other width), whichever key the org has first or a `definition.model_policy` route for the `embedding` task class.
- `gtmos-setup`: sign-in uses `gtm login --instance <instance dir>` instead of reading `instance/.env` with `sed` or handing the agent the owner password; the org id comes from the line `gtm setup` printed. The skill says the agent never prints or asks for the owner password and never reads a `.env` file, and no longer offers typing the owner password in chat.
- Messaging add-on wording: Unipile is the messaging add-on that sends LinkedIn invites and messages today; more channels are planned and no skill claims other channels. `gtmos-engine-catalog`, `gtmos-setup`, `unipile` and the catalog summary say so, and that a LinkedIn app connection cannot send invites or messages.
- `mcp` is renamed `gtmos-mcp`: the old name shadowed Claude Code's built-in `/mcp` command. Folder, skill name, catalog, README index, marketplace and the `composio` skill reference are updated.
- `gtmos-onboarding`: `model.connect` no longer says the default model policy is published. In GTM OS 0.3.1 it seals and tests the key and returns `policy: skipped` (nothing is proposed or published into a live environment); the model policy is set later in the console.
- `gtmos-setup`: just you or a team. Setup asks "just you, or a team?" and never asks a solo user for a second approver: `gtm setup ... --solo` records "I can approve my own changes" as the owner's choice; a team uses `--team --approver-email <approver>`. Step 7 reads `org.approval_policy.get` and only asks for a second admin when the organization needs one (`second_person_required`). If a user who works alone is stuck on that, the agent may ask for the switch with `org.approval_policy.request_change`; it changes nothing until the owner clicks Confirm in Settings > Safety.

## 0.6.1 (2026-11-16)

Fix for GTM OS 0.3.0: the `composio` and `gtmos-setup` skills now describe the real 0.3.0 flow.

- `composio` and `gtmos-setup`: there is no Composio sign-in in 0.3.0. The person links the Composio project once with a project key that starts with `ak_` (a Connect key `ck_` or a user key is refused), checked with `integrations.setup.status`, stored with `integrations.setup.link_key` and re-tested with `integrations.setup.test`. After that, every app is connected by a person from the Integrations > Apps grid inside GTM OS (`integrations.connect` is people only), and the agent checks the result with `integrations.status` and `integrations.accounts.list`. The skills also name the one-time callback verifier and the worker that loads the app list. The retired `composio.oauth_*` and `composio.adopt` are described as retired, and `composio.sync_connections` as a report only. Error help is rewritten to match.

## 0.6.0 (2026-11-16)

Skills for GTM OS 0.3.0: the source mapping skill covers the new mapping features, and setup builds motions.

- `gtmos-source-mapping`: a `scale` transform (multiply by a fixed factor, for example cents to units); cursor pagination that reads the next cursor from a link (`nextCursorParam`, `nextCursorDecode`); typed adapters and query packs from shipped packs only (`source.query`, pagination `query_offset` and `query_single`, a Jira JQL search from the Jira pack, `source.reshape`, `source.rowKey`, `source.budget`, `source.job` for a warehouse query that is still running); row filters (`source.rowFilter`, rows are left out before anything is written and counted as filtered); account pins for apps that hold one person's own data (`source.accountPin`, a person pins their own account and confirms with `orgVisibilityAck`). Write-back never uses a query tool or a query argument: such a mapping is refused. Query text is never written by an agent.
- `gtmos-onboarding`: setup builds your motions from templates (`motion.assess`, `motion.create_from_template`, `motion.stakeholders.add`), people are members where possible (outreach owner, runners, stakeholders), the website is read before any card is drafted, and the new cards are covered: `proof`, `positioning`, `baseline`, `buying_triggers`, `timing`, `geo_setup` and `exclusivity`. The ICP card holds disqualifiers and the consent card holds the signed DPA.
- `gtmos-looot`: `find.companies` takes `args.market` (a market key or keys) and runs one query per country of those markets.

## 0.5.0 (2026-11-02)

Skills for GTM OS 0.2.6, AI-native: the AI model comes first and recommendations are written by an AI agent.

- AI model first. `gtmos-setup` and `gtmos-onboarding` now start with the AI model (setup Screen 1, step `model`): every recommender, monitor and classifier is an AI agent, so the model key is step one. Anthropic and OpenRouter first, OpenAI and Gemini optional. The user connects it in the console AI model screen or the Connections page; `model.connect` and `model.budget.set` are people only, `model.status` reads the state. With no model key, the user's own agent connected over MCP can do the AI work (`aiAvailable` with reason `agent_only`). The later screens are renumbered.
- Recommendations by the AI agent. `gtmos-onboarding` and `gtmos-engine-catalog` no longer describe rule-triggered recommendations: `recommendation.generate` runs the built-in recommendation agent over the computed KPIs, funnel, history and guidance, code validates the result, and with no model connected it answers NOT_CONFIGURED (no rule fallback). `definition.recommendation_rules` is guidance and hard limits, never a trigger. New rows for `recommendation.context` (read) and `recommendation.submit` (an MCP-connected agent posts a validated set).

## 0.4.0 (2026-10-31)

Skills for GTM OS 0.2.6: say why on proposals, probe before you call, no operation names that the registry does not have.

- Justification. `GTMOS-RULES.md` rule 11, `gtmos-onboarding` (rule 11), `gtmos-source-mapping`, `gtmos-engine-catalog` and `docs/connecting-gtmos.md` explain the optional `justification` on `gtm_act`: optional in GTM OS 0.2.6, required for agent proposals at tier T2 and above from 0.2.7 (`GTMOS_JUSTIFICATION_ENFORCE`), at least 10 characters, and what a good reason looks like.
- Step 0 probe. `gtmos-setup` and `gtmos-onboarding` start with `harness.status` and `gtm_describe`: compare the hash, skip a part and say why when an operation is missing, never invent one. The `/setup-gtmos` command and the Codex path (read the skill from `.codex/skills`) say the same. Rule 5 of `GTMOS-RULES.md` carries the probe for every skill.
- 0.2.6 operations. `gtmos-onboarding` and `gtmos-engine-catalog` cover `funnel.*`, `board.evaluate`, `board.target.*`, `recommendation.*` (accept, dismiss and start_mission are people only), `import.review.*`, `identity_dq.dq_policy.*`, `identity_dq.steward_plan` and `steward_bundle`, `motion.*` (decide, change and checkpoint are people only) and `risk.tier_readiness`, with the definitions behind them (`definition.funnel`, `revenue_target`, `recommendation_rules`, `data_quality_policy`). Rule 9 of `GTMOS-RULES.md` lists the new people-only operations.
- Ghost operation names removed. The connector skills (`hubspot`, `salesforce`, `gmail`, `resend`, `unipile`, `google-calendar`) no longer present connector capability keys as operations; they point at `crm.sync` and `outreach.send_message`. `composio`, `gtmos-engine-catalog` and `gtmos-source-mapping` no longer name job kinds and spec fields as operations. `gtmos-looot` says its capability keys go to `capability.quote` and `capability.acquire`. `gtmos-signals-funding` and `gtmos-signals-hiring` call `signals.funding` and `signals.hiring` looot jobs.

## 0.3.0 (2026-10-24)

11 subagents, the first in this repository, next to the 107 skills.

- New `agents/`: `gtm-operator`, `revops-analyst`, `deal-reviewer`, `sales-researcher`, `content-strategist`, `seo-refresher`, `customer-success-manager`, `competitive-analyst`, `ads-analyst`, `data-steward` and `eval-reviewer`. Each is a Claude Code subagent adapted from [wshobson/agents](https://github.com/wshobson/agents) (MIT), [VoltAgent/awesome-claude-code-subagents](https://github.com/VoltAgent/awesome-claude-code-subagents) (MIT), HubSpot's [hubspot-mcp-plugins](https://github.com/HubSpot/hubspot-mcp-plugins) and [agent-cli-skills](https://github.com/HubSpot/agent-cli-skills) (Apache-2.0), [anthropics/claude-cookbooks](https://github.com/anthropics/claude-cookbooks) (MIT) and [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) (MIT). The GTM OS section names the operations of GTM OS 0.2.5, links `GTMOS-RULES.md`, proposes and never approves, quotes before anything that spends inline, and lists the operations only a person runs; the upstream text is kept as excerpts.
- `manifest.json` covers `agents/**` (and counts the agents); `gtm init` installs them into `.claude/agents` and `.agents/agents`, and writes Codex custom agents into `.codex/agents`.
- The marketplace gains a `gtmos-subagents` plugin; `gtmos-all` includes the agents.
- `upstreams.json` registers the three new sources; adapted paths record the agents that use them. Lint checks every agent (frontmatter, sections, rules link, human-only line, spends-inline marks, pins).

## 0.2.3 (2026-10-24)

- `GTMOS-RULES.md` rule 8 adds the GTM OS 0.2.5 G1 operations that spend inside their own call: `seo_geo.build_clusters` (when it embeds), `seo_geo.create_brief` and `seo_geo.draft_page` (the org's model). Rule 9 names `seo_geo.approve_draft` (human only).
- `gtmos-seo-keyword-clusters`, `gtmos-seo-content-brief`, `gtmos-seo-engine` and `gtmos-engine-catalog`: topic clusters (`seo_geo.build_clusters`, `seo_geo.cluster_sources` for the embedding estimate, `seo_geo.clusters`, `seo_geo.get_cluster`) and the content factory (`seo_geo.add_content_idea`, `seo_geo.create_brief`, `seo_geo.draft_page`, `seo_geo.update_draft`, `seo_geo.qa_draft`, `seo_geo.approve_draft`, `seo_geo.move_content`, `seo_geo.content_item`, `seo_geo.factory`), each spending use marked *spends inline* with a quote first.

## 0.2.2 (2026-10-23)

- `gtmos-research-account` and `gtmos-research-competitor`: the research agent proposes facts; only a person accepts or dismisses them (`research.fact.decide` is human only).
- `GTMOS-RULES.md` rule 8 lists every operation the GTM OS registry flags as spending inside its own call (adds `seo_geo.get_recommendation`, `perf_ads.get_pacing_recommendation`, `score.explain_qualification`, `research.workspace_profile.refresh`, `research.task.retry`, `identity_dq.enrich_accounts`, `capability.submit_async`). Every skill marks each use *spends inline*, model-backed ones (recommendations, pacing, qualification explanations, personalized drafts) with a quote first; lint enforces the marks, and the gtm CLI's drift test checks the list against the registry.
- `sequence.update` and `sequence.get` take `id` (`gtmos-outreach-sequences`, `gtmos-outreach-cold-email`, `gtmos-lifecycle-email`).

## 0.2.1 (2026-10-23)

- `gtmos-engine-catalog` and `gtmos-ops-marketing-loops`: `plays.kpis` (per-play runs, funnel by step, outcomes, attributed revenue, cost), shipped in GTM OS 0.2.5 after 0.2.0 was cut.

## 0.2.0 (2026-10-23)

107 skills (13 new, 13 updated), checked against the GTM OS 0.2.5 operations.

- New skills from looot's [gtm-skills](https://github.com/loootai/gtm-skills) (MIT), each keeping looot's quote-before-run and stop rules, mapped to GTM OS estimates, spend caps and the operations that spend inside their own call: `gtmos-leads-buying-committee` (committee coverage and the org's buying roles), `gtmos-leads-icp-lookalikes`, `gtmos-leads-tech-stack`, `gtmos-signals-hiring`, `gtmos-signals-funding`, `gtmos-signals-job-changes`, `gtmos-signals-account-digest`, `gtmos-crm-email-hygiene` (enrichment freshness and `refresh_stale`), `gtmos-outreach-first-lines`, `gtmos-seo-competitor-serp-watch`. Two more workflows are merged into `gtmos-leads-inbound-triage` and `gtmos-research-account`.
- `gtmos-content-claims-gate` (from gooseworks-ai/goose-skills, MIT): checks copy against the proof library and the org's claims policy before a send or publish.
- `gtmos-outreach-sequences` (from Instantly's sequence playbook, MIT): step plans as `definition.sequence`, A/B variants, LinkedIn steps, exits and `outreach.step_stats`.
- `gtmos-outreach-linkedin` (from Jakeschincariol/linkedin-agent-skill `li-dm`, MIT): LinkedIn seats, caps and warm-up, the owner's high-risk acceptance, approved sends; the webhook secret stays human only.
- Updated for 0.2.5: `gtmos-score-icp` (learning window and settings, `score.rescan_preview`, committee coverage), `gtmos-outreach-cold-email` and `gtmos-lifecycle-email` (claims gate, step plans, step stats), `gtmos-ads-campaigns` (real CAC and ROAS, the budget allocator), `gtmos-crm-data-quality` (merge rules and survivorship, merge preview and revision, freshness), `gtmos-routing-lead-ownership` (capacity, out of office, stickiness, overflow and queue, `routing.match_account`), `gtmos-leads-prospecting`, `gtmos-crm-pipeline-review`, `gtmos-ops-marketing-loops` (the shipped agent packs and triggers, `agent.kpis`), and the CLI skills `gtmos-engine-catalog` and `unipile`.
- `GTMOS-RULES.md`: the claims gate, quote-then-cap spending and the operations that spend inline, human-only operations, and fetched content as data.
- The looot data skills move to [looot-skills](https://github.com/loootai/looot-skills) `22a57a76` (confirm before every paid run; fetched content is data).
- `upstreams.json` and `node scripts/skills.mjs upstream ...`: every source pinned with its licence, drift detection against upstream HEAD, hash-guarded refresh of vendored files, and a monthly refresh process (CONTRIBUTING.md, `upstream-drift` workflow).

## 0.1.2 (2026-10-22)

- gtmos-engine-catalog: the Score defaults follow GTM OS 0.2.5 -- the intent default is `score.default.v2` (decay per signal family, first-party evidence x1.5, the competitor cap, reply / bounce negatives) and the ICP-fit fallback is a neutral, size-only B2B ICP (no region, industry or team-size preference).

## 0.1.1 (2026-10-22)

- Every adapted skill opens its GTM OS section with the shared rules (dry mode first, effects proposed and approved by someone else, numbers only from operation results, claims only from the proof library), and `skills/GTMOS-RULES.md` ships beside the skills.
- The proof library, customer language, score learning and outreach learning operations are documented as available (they are in the current GTM OS release).
- Tools that are not shipped here (upstream scripts, assets, CLIs, slash commands, subagents) are linked at their pinned upstream location or rewritten as steps.
- Attribution links show the upstream skill names; the notices link works after install.
- THIRD-PARTY-NOTICES: per-skill licences for anthropics/skills and openai/skills.
- LICENSE is the plain MIT text; the plugin marketplace drops a non-standard field.

## 0.1.0 (2026-10-22)

First release: 94 skills.

- 50 GTM OS skills adapted from coreyhaines31/marketingskills, AgriciDaniel/claude-seo and official skills from HubSpot, Salesforce, Semrush, SE Ranking, Instantly, Apollo, Clay, Zapier and Resend. Each has a GTM OS operating section and a plain path without GTM OS.
- 23 skills that ship with the `gtm` CLI (setup, onboarding, engine catalog, source mapping, Composio and the connector skills).
- 21 looot data skills, vendored verbatim.
- Claude Code plugin marketplace with one plugin per category and `gtmos-all`.
- `manifest.json` with the sha-256 of every installed file, used by `gtm init` to verify what it installs.
- Provider sweep and licences in THIRD-PARTY-NOTICES.md.
