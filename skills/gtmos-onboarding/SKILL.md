---
name: gtmos-onboarding
description: Guide a user through the per-organization GTM OS setup wizard over MCP (gtm_describe / gtm_query / gtm_act) -- Welcome, Connect your AI, Your company, Starting point, Connect your data, Your definitions, Rules and people, Build and launch -- citing the evidence behind every draft, never inventing a value, and stopping for the human-only steps and the four-eyes approvals. Use when the user wants to set up (or finish setting up) an organization in a running GTM OS instance; run gtmos-setup first if no instance is connected.
---

# GTM OS per-org setup runbook (the agent executes this)

The console's setup wizard and this runbook drive the SAME operations: whatever you save here, the
user sees in the console (Setup), and the other way round. Before this skill, the workspace must be
connected to an instance (`.claude/gtmos-instance.json` has an `apiUrl`, `/mcp` shows the gtmos
server). If not, run the `gtmos-setup` skill first.

## Step 0 -- probe the instance first

Before the first screen, and again at the start of a new session:

1. Call `harness.status` with `gtm_query {"name":"harness.status"}`. Compare `operationsHash` with `referenceOpsHash` in `.claude/gtmos-instance.json`, and `expectedSkillsTag` with the skills tag you were installed from. A difference means the instance changed since `gtm init`: tell the user and suggest `gtm init --refresh`.
2. Call `gtm_describe` with no argument for the catalog of this instance, and again with a `name` for every operation a screen needs, just before you use it.
3. If the instance does not know an operation, skip that part of the screen and say why in the same reply ("this instance has no `<operation>`"). Add an Open item. Never call a different operation in its place and never invent one.
4. If `harness.status` itself is unknown, the instance is older than GTM OS 0.2.6: carry on with the catalog from `gtm_describe` alone.

## Rules (all of them, every time)

1. **Read the schema before every call.** `gtm_describe {"name":"<operation>"}` returns the exact input
   schema; `docs/gtmos/reference/operations.md` has the same entries. Never guess a field or a value
   of an enum. Reads go through `gtm_query {"name":"<op>","input":{...}}`, writes through
   `gtm_act {"name":"<op>","input":{...}}`.
2. **Never invent a value.** A value you save comes from one of: the user's own words in this
   conversation, an `evidence` entry of a drafted card, a `reasons[].fact` of `onboarding.suggest`,
   the company profile (`research.workspace_profile.get`), an uploaded setup document, or a connected
   source's real counts. If none of these has it, leave the field empty and open a numbered ask
   (`asks.create`, or `onboarding.request_access` / `onboarding.request_docs`) with an owner. "I don't
   know yet" is a valid answer; a plausible guess is not.
3. **Cite the evidence.** When you show a draft, show where each value comes from: quote the card's
   `evidence` item (or the suggestion's `{ fact, source }`) next to the value, e.g.
   "ICP country DE, weight 30 -- evidence: 14 of 22 closed-won accounts are in DE (closed-won deals)".
   A value with no evidence is shown as "no evidence -- please confirm or leave empty".
4. **The model drafts, the human owns.** Present drafts; save a value only after the user confirms
   it (`onboarding.card.edit` / `onboarding.update`). Never approve a card the user has not seen.
5. **Human-only operations.** Agent keys are refused on some operations (the tables say **human
   only**; the full list and what you do instead is in "Human-only: what you do instead" below). The
   refusal reads `FORBIDDEN: Operation "<name>" can only be performed by a human`. Over MCP every call counts as an agent call, even when
   the MCP bearer is a human's own session token: `roles.assign`, `onboarding.launch` and the rest
   are refused there too, so the human does them in the console. Never retry, never route around it
   (another key, the user's session, a raw API call): propose what you can, prepare the draft, then
   ask the human to finish it in the console and tell them where to click.
6. **The ARR band is private.** `profile.arrBand` is set and read by human owners / admins only;
   agents get FORBIDDEN ("the ARR band is private: only a human owner or admin can set it") and see it
   redacted. Never ask the user to paste it to you: tell them to set it themselves in Setup > Your company
   (or leave it empty, which keeps it private). Never write it to a file or the memory.
7. **Four-eyes.** An operation that proposes (`blueprint.apply`, `env.promote`, `stage_map.set`, the
   ICP / pilot / customer-type / suppression ChangeSets, the journeys, what a build step proposes) waits
   for a person. Under the default policy (`second_person_required`) a DIFFERENT owner or admin approves it:
   not the proposer and not the person you act for; then the approver or any other member runs it (never the
   proposer nor the person you act for). Under "I can approve my own changes" (`self_approval_allowed`, read it
   with `org.approval_policy.get`) the person you act for may approve and run it, as an owner or admin signed in
   as themselves. You never approve, never ask for the approver's password, and never use their session. Report the approval id and
   `<console>/org/<org id>/approvals`, then continue.
8. **Optimistic concurrency.** Every write takes `expectedVersion` from the last
   `onboarding.get`. A CONFLICT means someone else (often the user in the console) changed the
   session: re-read, show what changed, and ask before you redo the write.
9. **Never silent.** A refusal (FORBIDDEN, NOT_CONFIGURED, VALIDATION_FAILED, CONFLICT) or a
   proposal is told to the user in the same reply: the operation, the error, the fix and who owns it.
   Record it as an Open item in `.claude/memory/setup-status.md`.
10. **Only what exists.** Use the operations listed below; if `gtm_describe` does not know one, see
   "On an older instance".
11. **Say why.** A `gtm_act` that proposes an effect takes an optional `justification` (the MCP argument of `gtm_act`; over REST the `x-gtmos-justification` header): why now, in your own words, for the person who approves. Where the instance enforces it (`GTMOS_JUSTIFICATION_ENFORCE` on; off by default as of 0.3.1) it is required for agent proposals at T2 or above: at least 10 characters that are not spaces, or the call is refused with VALIDATION_FAILED and nothing is written. Where it does not, a proposal at T2 or above without one is still recorded and the approver sees "No reason given by the agent". Always send one. A good reason names the evidence and the effect: "14 of 22 closed-won accounts are in DE, so this saves the ICP card with country DE". A bad one repeats the operation name or says "as requested". It is a statement, not a proof: never write a reason you cannot back with a number or a source. A person may leave it out. At tier T3 and above a named person other than you approves, whatever the reason says.

## The seven screens

1. **AI model** (screen `ai_model`; steps `model`)
2. **Welcome** (screen `welcome`; steps `company`, `motion`)
3. **Connect your data** (screen `connect`; steps `connections`)
4. **Your definitions** (screen `definitions`; steps `definitions`)
5. **Rules and who approves what** (screen `rules`; steps `rules`, `team`)
6. **The build** (screen `build`; steps `build`)
7. **First motion and 90 days** (screen `first_motion`; steps `plan`, `launch`)

The console shows the same steps as the eight items of its Setup rail, and that is what the user sees: Welcome (no
step of its own), Connect your AI (`model`), Your company (`company`), Starting point (`motion`), Connect your data
(`connections`), Your definitions (`definitions`), Rules and people (`rules`, `team`), Build and launch (`build`, `plan`, `launch`).
When you send the user somewhere, name the rail item (Setup > Connect your AI), not a screen number below.

Start every session with `gtm_query {"name":"onboarding.get"}`: it starts the session on first read
and returns `session.currentStep`, `completedSteps`, `version`, the cards and the progress. Resume
at `currentStep`; never redo a completed step unless the user asks (`onboarding.update` with
`reopenStep`). After each screen, mark its steps done with `onboarding.update`
`{"completeStep":"<step>","expectedVersion":<v>}` (one step per call, in order).

Operations for every screen:

| Operation | Access | Use |
|---|---|---|
| `onboarding.get` | read (`gtm_query`) | The session (status, currentStep, completedSteps, profile, version), cards with evidence, runbook, docs checklist, seats, plan, progress. Read it first and after every write. `satisfiedCards` are definitions signed in dev or prod and settings a person saved, never a proposal. |
| `onboarding.update` | you may call it (`gtm_act`) | Save answers the USER gave (profile, pains, engines, sources, team, stakeholders) and step progress (completeStep / reopenStep / currentStep). Always pass expectedVersion. |
| `asks.list` | read (`gtm_query`) | The org's open asks (access requests, document requests, questions) with their numbers and owners. |
| `asks.get` | read (`gtm_query`) | One open ask. |
| `asks.create` | you may call it (`gtm_act`) | Turn a value nobody gave you into a numbered open ask with an owner, instead of guessing it. |
| `asks.answer` | you may call it (`gtm_act`) | Record an answer -- an agent answers only asks it owns; for any other ask, relay the answer to its owner (they answer it, or a member relays it in the console). |
| `runtime.list_approvals` | read (`gtm_query`) | What is waiting for a human approver (your proposals included). |
| `harness.status` | read (`gtm_query`) | Step 0 probe: the operation count and hash of this instance, the skills tag it expects and the first-win path. Compare `operationsHash` with `referenceOpsHash` in `.claude/gtmos-instance.json`; a difference means the instance changed since `gtm init` (run `gtm init --refresh`). No secret, no org data. |
| `onboarding.setup_list` | read (`gtm_query`) | The one Setup list (the console's setup counts read it): everything between the org and its first dry-run draft, in order: the setup steps, what holds the engines (Dry Mode holding AI calls; a picked engine's missing required parts; its optional parts, such as a LinkedIn sender, apart with required: false, never standing before the first draft), approvals waiting, open asks, and last the first dry-run draft (firstWin, the whole `onboarding.first_win` result). Each item has an owner, a console link, whether an agent may do it (agentMayDo, agentNote) and one count, the number its page shows. An item that could not be read is unknown with count null, never 0: tell the user what could not be read. The first draft's count is null too while an item before it is unknown, and firstWin is null (with firstWinError) when that read fails. Read it after `onboarding.get` to say what is left and who does it. |
| `onboarding.first_win` | read (`gtm_query`) | The first-win path: each milestone from a connected AI model to the first live send, done, pending or unknown, with the reason, the proof to look at and the next step (nextStep). Recomputed from real facts on every call (demo and seed data never count); a fact it cannot read makes the milestone unknown, never a guess. |

## Screen 1 -- AI model (model)

Every recommender, monitor and classifier is an AI agent, so the model key is step one.

| Operation | Access | Use |
|---|---|---|
| `model.status` | read (`gtm_query`) | Is an AI available: the model key state, spend against the monthly cap, and whether the user's own agent (your key) was seen in the last 7 days (aiAvailable, reason, externalAgent). Read it before anything else. |
| `model.connect` | **human only**: agent keys are refused | The user pastes a model key (OpenRouter or Anthropic first; OpenAI / Gemini also work): it is sealed and tested with a structured call. Since GTM OS 0.3.1 it does not propose or publish a default model policy into a live environment (the result says `policy: skipped`): the model policy is set later in the console, by a person. Never ask for the key in chat and never write it to a file: send the user to the AI model step. |
| `model.budget.set` | you may call it (`gtm_act`) | The monthly model spend cap in dollars, or an explicit no-cap answer. An agent may lower it at once; raising or removing it is a proposal the user approves. |

1. Call `model.status`. `configured` true: say which provider and model, and go on. `aiAvailable` true with
   reason `agent_only`: you (the user's own agent) are the AI; the user may still add a key so GTM OS generates
   recommendations itself.
2. Otherwise tell the user to open Setup > Connect your AI in the console (`/org/<id>/onboarding?step=model`), pick
   OpenRouter or Anthropic (or another provider), paste the key and press Test and save. You never see or handle the key.
3. Ask for the monthly spend cap (a sensible default is 50 dollars) or an explicit "no cap". The user sets it there.
4. `completeStep` `model` once `model.status` says `configured`.

## Screen 2 -- Welcome (company, motion)

1. Ask the user, in one grouped question: company name, website, industry, team size, markets, what a
   deal is worth a year (the deal size answer, several bands), sales cycles, motions, maturity (where the
   GTM engine is today: `starting`, `tools_no_brain` or `engine_running`; it sets the default
   autonomy of each engine and of the motions, every draft stays dry), the tools in their stack, up to 3
   pains, who runs it and the hours a week they give it, and the five free answers (what you sell, who
   buys, a great next quarter, what has not worked, what the OS must never do). Use the enum values of
   `onboarding.update` (gtm_describe); map the user's words to them and show the mapping. Unanswered =
   left empty: never send the hours a week unless the user gave a number (the plan says "not answered
   yet" and uses 4). The stack decides which sources are selected by default and which access asks
   open; the hours size the 90-day plan.
2. With a website, run `research.workspace_profile.refresh` NOW, before any card is drafted, then read
   `research.workspace_profile.get`: offer facts from it (with the page it came from) for the user to
   confirm; never copy them in unconfirmed. The drafts of Your definitions cite the site; the build reads
   it again first and re-drafts the unapproved, unedited cards drafted before the site was read.
   With no website, ask what the company sells, who it sells to and the problem it solves (proof and notes
   are optional), show the user the text and save it with `research.workspace_profile.set` once they agree;
   never write it from a guess. The build uses it instead of a site ("used your description") and the cards
   cite it as "your company description". In the console it is "No website yet? Describe your company" on
   Setup > Your company. A typed profile (`source` `typed`) makes `research.workspace_profile.refresh`
   answer CONFLICT: ask the person before passing `replaceTyped: true`.
3. Save the confirmed answers with `onboarding.update` (`profile`, `pains`, `team`,
   `stakeholders`). The ARR band: rule 6. People are members wherever you can: the outreach owner is
   `outreachOwnerUserId` in the motion answers (a member user id from `roles.list`; its name fills
   `outreachOwner`), the runners are `runnerMembers` in `team` `[{ role, userId }]` (their roles join
   `runners`), a stakeholder is a member (`userId`) or someone outside the org (`name` and
   `email`) with a role and the week they arrive. Whether a deal's value is known deal by deal is
   `acvKnownPerDeal` in the motion answers.
4. Build your motion(s). Read `motion.assess` (the ranking, with each motion's gaps) and
   `onboarding.suggest` (the catalog in the same order, `assessRank`). The user picks the engines
   (`onboarding.update` `{"engines":[...]}`, or `null` = take the suggestion) and one or more
   templates (`blueprint.get` shows what each installs). Several templates for the same buyers merge into
   ONE hybrid motion; for different buyers they stay separate motions: ask which. Then the owner, the team
   and the approvers (members; `onboarding.get` `motionDefaults` gives the defaults from their answers:
   the outreach owner, the runners, the member stakeholders, the starting autonomy from the maturity).
   Save it with `onboarding.update` `{"profile":{"motionPlan":{"blueprintIds":[...],"mode":"hybrid"|"separate","owner":{"userId":"..."},"team":[...],"approvers":[...]}},"blueprint":"<first id>"}`:
   the build (Screen 6) creates the motions from it as DRAFTS, adapted to the approved cards. Create them
   now (`motion.create_from_template`, it proposes: rule 7) only when the user asks, then show each
   motion's `openItems` (e.g. "Add an entry offer before going live") and save
   `{"seed":{"changeSetId":"...","approvalId":"...","blueprint":"<first id>"}}`. A motion key that
   already exists or waits for approval is refused with CONFLICT: nothing is proposed twice. External
   stakeholders go on a motion with `motion.stakeholders.add` (human only: the user adds them, or the
   build does when a person runs it). A draft motion changes nothing. To run it, the motion needs an entry
   offer (`offer.list`; a person creates offers in Settings > Offers, an agent's `offer.upsert` is a
   proposal), then a new version with status `pilot` or `live` (`motion.propose`, a different person
   approves), signed and promoted to prod like any definition. Until then, sends, enrolments and plays
   behave exactly as before.
5. `completeStep` `company`, then `motion`.

| Operation | Access | Use |
|---|---|---|
| `research.workspace_profile.refresh` | you may call it (`gtm_act`) | Crawl the company website so drafts can cite it. An agent key needs engine.configure (the `build` scope), else FORBIDDEN: ask an owner / admin to run it. Over a description someone typed it is CONFLICT: pass `replaceTyped: true` only after the person agrees. |
| `research.workspace_profile.set` | you may call it (`gtm_act`) | No website yet: save the company description from the user's own words ({ sells, audience, problem, proof?, notes? }; source `typed`); spends nothing. The build and the cards read it like a website profile. An agent key needs engine.configure (the `build` scope), else FORBIDDEN: ask an owner / admin to save it. |
| `research.workspace_profile.get` | read (`gtm_query`) | The company profile (evidence for the company answers): the crawled site or a typed description (`source` is `website` or `typed`). |
| `onboarding.suggest` | read (`gtm_query`) | Suggested engines, blueprints and sources, each with reasons [{ fact, source }]. |
| `blueprint.list` | read (`gtm_query`) | The blueprint catalog. |
| `blueprint.get` | read (`gtm_query`) | One blueprint: what it installs. |
| `blueprint.apply` | proposes (`gtm_act`); approved under the org's approval policy (by default a different human) | Seed a blueprint without a motion (older setups). The setup now builds motions: prefer motion.create_from_template. |
| `motion.create_from_template` | you may call it (`gtm_act`) | Needs engine.configure (the `build` scope). Build the picked template(s) into DRAFT motions: hybrid = one motion for the same buyers (an entry path per template), separate = one motion per template; owner, team and approvers are members. Proposes one ChangeSet per motion a different human approves; returns each motion's openItems (e.g. add an entry offer before going live). Usually left to the build (Screen 6), which creates them from profile.motionPlan. |
| `motion.stakeholders.add` | **human only**: agent keys are refused | Add a member or an external person (name and email) a motion reports to. Human only, owner or admin: an external email is personal data. The build adds the setup's external stakeholders when a person runs it. |

## Screen 3 -- Connect your data (connections)

1. Read `onboarding.signal_coverage`: per category, what is connected, real record counts, the most
   accounts one source covers (never a sum), `stackMissing`, and `catalog` (each connector: how it
   connects, where its data lands, the operations that pull it, what it still needs). Report only
   these numbers; no percentage or score that the operation did not return.
2. Read `onboarding.get` `runbook`: per source, what to ask for, who grants it, lead time, and
   whether it is EARLY. Connecting a source follows the `gtmos-setup` skill (Step 6: Connections):
   provider keys as connections, Composio apps through `composio.sync_connections`; a new OAuth
   sign-in is clicked by a human in the console.
3. A connected source the catalog says still needs a setting (a project id, an event map): ask the
   user for the value and save it with `connections.set_provider_setting`. Never guess an id.
4. Pull now, once a source is connected, so the next screens draft from real data:
   `product_analytics.sync` (PostHog, Mixpanel, Amplitude), `transcripts.sync` (Fireflies, Gong,
   Zoom, Fathom), `outbound_rails.sync_replies` (Smartlead, Instantly, lemlist). NOT_CONFIGURED means
   that tool is not connected: say so. `outbound_rails.list` shows which rail senders / campaigns a
   lane can bind; every send through a rail still goes through the approval-gated
   `outreach.send_message`.
5. For the grants the user cannot give now, run `onboarding.request_access` (optionally
   `grantors` = the emails the user names) and hand the user the numbered list it returns to forward.
6. `completeStep` `connections` (missing sources stay as numbered open asks; that is fine).

Imports (GTM OS 0.2.6): a file import goes through a review gate. `import.review.list` shows the batches and
each row's gate result; rows the gate blocked are held back from the CRM. You may fix or skip a row with
`import.review.decide` and show the user the reasons. You never override the gate: that needs a reason of
10 or more characters from the person, and a legal block (suppression, consent, do-not-contact) cannot be
overridden at all.

| Operation | Access | Use |
|---|---|---|
| `onboarding.signal_coverage` | read (`gtm_query`) | Real coverage per category (CRM, analytics, ads, calls, warehouse, outbound), the stack tools not connected yet, and per category the catalog: every connector we read, how it connects, where its data lands, the operations that pull it, what it still needs. |
| `sources.coverage` | read (`gtm_query`) | The per-source counts behind the coverage. |
| `instance.readiness` | read (`gtm_query`) | Which live seams are configured on this instance (Composio seams included). |
| `connections.list` | read (`gtm_query`) | The org's connections and their state (configured_unverified, live, ...). |
| `composio.status` | read (`gtm_query`) | Each app connected through Composio and whether it is ACTIVE. |
| `composio.sync_connections` | you may call it (`gtm_act`) | Record every app already connected in the org's Composio account (needs the connection.manage scope). Connecting a NEW app (composio.connect, OAuth) is human-only: gtmos-setup Step 6. |
| `connections.set_provider_setting` | you may call it (`gtm_act`) | A per-org connector setting the catalog says is missing (posthog / mixpanel project_id, tiktok_ads advertiser_id, an event_map, gsc site_url, ...). Only values the user gave you. |
| `product_analytics.sync` | you may call it (`gtm_act`) | Pull now: PostHog, Mixpanel and Amplitude events of the last 7 days become contact signals (and the 6-hourly pull stays scheduled). Owner / admin, or an agent key they scoped. |
| `transcripts.sync` | you may call it (`gtm_act`) | Pull now: call transcripts from Fireflies, Gong, Zoom and Fathom into conversation memory. Owner / admin, or an agent key they scoped. |
| `outbound_rails.list` | read (`gtm_query`) | The Smartlead senders and Instantly / lemlist campaigns a sending lane can bind, and why a campaign cannot carry an approved message (owner / admin). |
| `outbound_rails.sync_replies` | you may call it (`gtm_act`) | Pull now: replies from Smartlead, Instantly and lemlist into conversation memory (they stop the sequence). Owner / admin, or an agent key they scoped. |
| `onboarding.request_access` | you may call it (`gtm_act`) | One numbered open ask per missing grant (what, who grants it, lead time); returns the list to forward. |
| `import.review.list` | read (`gtm_query`) | The import batches with staged rows, or one batch's rows with each row's gate result and reasons. Rows the gate blocked are held back from the CRM until someone decides. |
| `import.review.decide` | you may call it (`gtm_act`) | Fix or skip one staged import row. Do not override the gate yourself: an override needs a reason of 10 or more characters from the person, and legal blocks (suppression, consent denied or withdrawn, do-not-contact) cannot be overridden at all. |

## Screen 4 -- Your definitions

1. Documents first. `onboarding.get` `docs` is the checklist (ICP notes, stage definitions, pricing,
   brand voice, suppression lists, DPA). A document the user hands you (a file in this workspace):
   `onboarding.docs.upload` with its `docKey` (it answers that document's open ask);
   `onboarding.docs.list` shows what was extracted. A document they mention but have not shared:
   `onboarding.request_docs` with an owner each. Never upload a file the user did not point you at.
2. `onboarding.draft_cards` drafts every card from the org's own data, answers and documents. With a
   model configured (mode `auto`), each value cites evidence ids; an uncited value is dropped and
   opens a numbered question ask; without a model the card says so (`evidence.model`). Edited,
   approved, pending and skipped cards are kept: only a person may pass `force` to redraft one (an agent gets
   FORBIDDEN: ask the person to press Re-draft from data in the console), and a pending card is never redrafted.
3. For each card of this step (`onboarding.get` `cards`), show the draft WITH its evidence (rule 3).
   The user confirms, changes or skips it: you change a draft with `onboarding.card.edit` (shape per card in the reference);
   skipping is a person only (an agent is refused): tell the person to press Later.
4. Approve with `onboarding.card.approve` only what the card table lets you; for the rest, tell the
   user to approve it in Setup > Your definitions (rule 5). The answer's `card.status` is
   `approved`, `pending_approval` (a different human approves: rule 7) or `failed` (say why; the card
   stays editable). A card whose draft is not complete yet is refused with VALIDATION_FAILED and its
   `issues` (e.g. an `icp` card with no rules on an org without closed-won deals): fill it with the
   user's own criteria (`onboarding.card.edit`), or the person skips it (press Later). Traits of the `icp` card
   that exclude each other (the tiers of one industry or size) share an optional `group` name: only the highest
   matching trait counts, and a group needs at least two traits that add points. The `scoring` card edits
   `signals` (`id`, `points` from -500 to 500, optional `group`) and `halfLifeDays` per signal family (1 to 730);
   a model with segments of its own is locked (the card says why), and approving only proposes a scoring
   version that a person signs. The `icp` card also holds
   `disqualifiers` (who never fits, whatever the traits: a relationship status, an account field in /
   not in a list, a signal kind within N days, or a signed suppression reason such as `competitor`; each
   caps the fit score at `cap`): ask the user for them, never guess. The `consent` card carries
   `dpaDocumentId`, the signed DPA uploaded on the documents checklist (row `dpa`), published with
   `privacy.settings.set` as the evidence behind the privacy rules ("DPA on file"). Seen live: with no revenue source
   connected, the `money` card opens the numbered ask "Connect a CRM with deals or Stripe" and fails
   until one is connected; `brand_voice` needs at least one tone word in the user's words.
5. The cards of this screen:
   - `crm_stages`: `stage_map.unmapped` lists the CRM's REAL stage values; `stage_map.suggest` /
     `stage_map.ai_suggest` propose a mapping; the user confirms it on the card (or you save it with
     `stage_map.set`, which an agent proposes for the approver).
   - `customer_types`: compare with `customer_type.list` (and `customer_type.classify` for a sample
     record the user names); approving proposes a ChangeSet.
   - `brand_voice`: compare with `brand.get`; brand voice is human-only (`brand.set`).
   - `suppression`: built from their suppression documents and words; approving proposes a ChangeSet
     a different human approves. Suppression lists are RESTRICTED documents: an agent cannot read
     them, so your draft has the competitors and existing-customer rules but NOT the do-not-contact
     list. Say so, and ask an owner / admin to redraft that card (`onboarding.draft_cards`
     `{"force":["suppression"]}`, or Redraft in the console) and approve it. Never ask for the
     addresses in the chat.
   - `proof` (right after `markets`): drafted from call transcripts and won deals; reading the website
     spends provider credit, so it is the card's own action (`proof.draft_from_sources` with origins
     website, transcript, won_deal), never part of `onboarding.draft_cards`. Approving creates each kept
     source as a DRAFT (`proof.create`) and proposes its activation (`proof.propose_activation`, human
     only): a different person activates it. Until then drafts make no claims (said, never blocking).
   - `positioning` (right after `proof`): the competitor list (`competitor.list` plus
     `competitor.propose_from_existing`), the category, the differentiators (each linked to proof, or to a
     Proof card ref), value per persona, objections and battlecards, every item cited. With no model the
     category, differentiators and answers stay open asks: never invent them. Approving writes the kept
     competitors (`competitor.upsert`: your call becomes a proposal a person approves, and the card waits
     for it), proposes the positioning (four-eyes) and the regenerated competitor suppression rules
     (`competitor.sync_suppression`). A differentiator is stated in drafts only once approved proof backs it.
   - `baseline` (right after `timing`): what they expect per funnel stage, drafted from their sales-cycle
     answer and recent won deals (labelled declared); everything else is asked. It is shown beside the
     measured funnel, never mixed into it, and never feeds scoring or routing.
6. `onboarding.blueprint_adaptations` shows what the picked blueprint will take from the approved
   cards when the build applies it: show it before the build.
7. Definitions you publish land in `dev`; prod needs signing + promotion (Screen 7).
8. `completeStep` `definitions`.

Newer definitions (GTM OS 0.2.6), only when the user asks for them and Step 0 showed the instance has them:
a data-quality policy (`identity_dq.dq_policy.get`, then `identity_dq.dq_policy.propose`), a funnel
(`funnel.list`, `funnel.evaluate`), a revenue target (`board.target.get`, `board.target.propose`) and
the recommendation rules (`recommendation.rules.get`, `recommendation.rules.propose`). Each is a
definition a person signs. Read before you propose. Quote the coverage block with every funnel rate and
say "unavailable" where `board.evaluate` does. A data steward bundle (`identity_dq.steward_plan`, then
`identity_dq.steward_bundle`) is shown as a plan first; it is approved under the org's approval policy.

The cards of this screen and who can approve them:

| Card | Publishes through | Approve |
|---|---|---|
| `markets` (Markets you sell into) | `config.propose_changeset`, `config.validate_changeset`, `config.apply` | you may approve it: it becomes `pending_approval` and a different human approves the ChangeSet / journey / mapping in Approvals |
| `proof` (Proof: case studies, logos and numbers) | `proof.create`, `proof.propose_activation` | **a human approves it in the console** (its target is human-only): you prepare the draft, they click Approve |
| `positioning` (Positioning: who you compete with and why you win) | `competitor.upsert`, `config.propose_changeset`, `config.validate_changeset`, `config.apply`, `competitor.sync_suppression` | you may approve it: it becomes `pending_approval` and a different human approves the ChangeSet / journey / mapping in Approvals |
| `stages` (Lifecycle stages) | `journey.propose`, `journey.apply` | you may approve it: it becomes `pending_approval` and a different human approves the ChangeSet / journey / mapping in Approvals |
| `icp` (ICP and the weights sheet) | `config.propose_changeset`, `config.validate_changeset`, `config.apply` | you may approve it: it becomes `pending_approval` and a different human approves the ChangeSet / journey / mapping in Approvals |
| `scoring` (How we rank accounts) | `config.propose_changeset`, `config.validate_changeset`, `config.apply` | you may approve it: it becomes `pending_approval` and a different human approves the ChangeSet / journey / mapping in Approvals |
| `money` (Revenue truth and currency) | `money.settings.set`, `crm.settings.set` | **a human approves it in the console** (its target is human-only): you prepare the draft, they click Approve |
| `deal_words` (Your words for deals) | `deal_type.set` | **a human approves it in the console** (its target is human-only): you prepare the draft, they click Approve |
| `owners` (Who owns what) | `territory.upsert` | **a human approves it in the console** (its target is human-only): you prepare the draft, they click Approve |
| `pilot` (Pilot scope) | `config.propose_changeset`, `config.validate_changeset`, `config.apply` | you may approve it: it becomes `pending_approval` and a different human approves the ChangeSet / journey / mapping in Approvals |
| `customer_types` (Customer types and their journeys) | `config.propose_changeset`, `config.validate_changeset`, `config.apply` | you may approve it: it becomes `pending_approval` and a different human approves the ChangeSet / journey / mapping in Approvals |
| `buying_triggers` (Why your clients buy now (buying triggers)) | `config.propose_changeset`, `config.validate_changeset`, `config.apply` | you may approve it: it becomes `pending_approval` and a different human approves the ChangeSet / journey / mapping in Approvals |
| `timing` (Buying timing: calendar, seasons and fiscal years) | `business_calendar.propose`, `config.apply`, `config.propose_changeset`, `config.validate_changeset` | you may approve it: it becomes `pending_approval` and a different human approves the ChangeSet / journey / mapping in Approvals |
| `baseline` (What you expect from your funnel) | `funnel.baseline.propose`, `config.apply` | you may approve it: it becomes `pending_approval` and a different human approves the ChangeSet / journey / mapping in Approvals |
| `crm_stages` (Your CRM stage values) | `stage_map.set` | you may approve it: it becomes `pending_approval` and a different human approves the ChangeSet / journey / mapping in Approvals |
| `brand_voice` (Brand voice and forbidden claims) | `brand.set` | **a human approves it in the console** (its target is human-only): you prepare the draft, they click Approve |
| `suppression` (Who the engines never contact) | `config.propose_changeset`, `config.validate_changeset`, `config.apply` | you may approve it: it becomes `pending_approval` and a different human approves the ChangeSet / journey / mapping in Approvals |
| `geo_setup` (AI visibility (GEO) tracking) | `seo_geo.entities.upsert`, `seo_geo.create_tracked_prompt`, `connections.set_provider_setting`, `seo_geo.update_visibility_settings` | you may approve it |

| Operation | Access | Use |
|---|---|---|
| `onboarding.docs.upload` | you may call it (`gtm_act`) | Upload a setup document the user GAVE you (<= 10 MB: PDF with text, .docx, .xlsx, CSV, TSV, JSON, Markdown, text) so the drafts can cite it; with docKey it answers that document's open ask. Images and scans are refused with the reason. |
| `onboarding.docs.list` | read (`gtm_query`) | The uploaded setup documents and what was extracted (restricted ones -- suppression lists, the DPA, contact data -- show their text to owners / admins only). |
| `onboarding.docs.remove` | you may call it (`gtm_act`) | Remove a setup document (its uploader or an admin). Drafted cards keep their values. |
| `onboarding.request_docs` | you may call it (`gtm_act`) | Ask for the setup documents (ICP notes, stage definitions, pricing, brand voice, suppression lists, DPA) as numbered open asks. |
| `onboarding.draft_cards` | you may call it (`gtm_act`) | Needs engine.configure (the `build` scope). Draft the definition cards from the org's own data, answers and documents (mode auto: the org's model drafts with cited evidence, else the deterministic drafter with the reason). Each draft carries its evidence. |
| `onboarding.cards.redraft_with_site` | you may call it (`gtm_act`) | Needs engine.configure (the `build` scope). Re-draft the cards drafted before the website was read, now that its facts are in (`onboarding.get` siteRedraft lists them: ready, edited, kept). With no cards named it re-drafts every untouched draft. Approved and waiting cards are never re-drafted (CONFLICT: edit an approved card instead; a waiting one is decided in Approvals first); no site facts yet is a CONFLICT and a card not in that list is VALIDATION_FAILED. Naming an edited card (any `onboarding.card.edit`, yours included) replaces the edit: a person only, an agent gets FORBIDDEN. The build's last step opens an ask offering it when the facts arrived after the cards. |
| `onboarding.card.edit` | you may call it (`gtm_act`) | Needs engine.configure (the `build` scope). Change a card's draft to a value the user confirmed. |
| `onboarding.card.skip` | you may call it (`gtm_act`) | Needs engine.configure (the `build` scope). An agent is refused: skipping is a person only (tell the person to press Later). |
| `onboarding.card.approve` | you may call it (`gtm_act`) | Needs engine.configure (the `build` scope). Publish a card through the operation that owns it, as the caller. Only for the cards the card table lets you finish: a human-only target refuses you and marks the card failed. |
| `stage_map.unmapped` | read (`gtm_query`) | CRM stage values not mapped to a canonical stage yet (real values from the CRM): the crm_stages card. |
| `stage_map.suggest` | read (`gtm_query`) | Deterministic stage mapping suggestions. |
| `stage_map.ai_suggest` | you may call it (`gtm_act`) | Model-assisted stage mapping suggestions (review them with the user). An agent key needs engine.configure. |
| `stage_map.set` | proposes (`gtm_act`); approved under the org's approval policy (by default a different human) | Save a stage mapping the user confirmed. An agent key needs engine.configure, and an agent's call becomes an approval proposal: the approver signs it. |
| `journey.list` | read (`gtm_query`) | The org's journeys (the stages card's current state). |
| `customer_type.list` | read (`gtm_query`) | The org's customer types, the journeys they route to and how many companies each holds (the customer_types card's current state). |
| `customer_type.classify` | read (`gtm_query`) | Which customer type a company, person or deal is, and which types it matches. |
| `brand.get` | read (`gtm_query`) | The brand voice and kit in force (the brand_voice card's current state). |
| `brand.set` | **human only**: agent keys are refused | Brand voice and kit: a human approves the brand_voice card (or sets it) in the console. |
| `proof.list` | read (`gtm_query`) | The proof library: sources (case studies, metrics, testimonials, logos) with permission (public / anonymized / internal_only), expiry, state and claims. Only active proof backs a claim in outreach. |
| `proof.extract_from_document` | you may call it (`gtm_act`) | Turn a case study the user hands you (file or pasted text) into a DRAFT proof source; the org's model proposes claims, each quoted word for word (no model = the text is saved and you add claims with proof.update). Ask the user the permission and expiry; never guess them. |
| `proof.update` | you may call it (`gtm_act`) | Add / fix / remove a draft's claims (each excerpt copied exactly from the text, holding every number of the claim). |
| `proof.propose_activation` | **human only**: agent keys are refused | Activating proof: a person proposes it in Settings > Proof library and a different person approves it. |
| `voice.customer_language.mine` | you may call it (`gtm_act`) | Find the customers' own words (pains, outcomes, objections, triggers) in transcripts, classified replies and won-deal notes; each phrase keeps its source. They wait for a human to approve. |
| `voice.customer_language.approve` | **human only**: agent keys are refused | Approving customer phrases: a person reviews them in Settings > Proof library > Customer language. |
| `onboarding.blueprint_adaptations` | read (`gtm_query`) | What the chosen blueprint takes from the approved cards (ICP, pilot, stages, customer types, suppression, trust caps) before it is applied. |
| `identity_dq.dq_policy.get` | read (`gtm_query`) | The data-quality policy in force (definition.data_quality_policy): required fields, validity rules, the staleness window. The import gate reads it. |
| `identity_dq.dq_policy.propose` | you may call it (`gtm_act`) | Propose a new data-quality policy version from what the user confirmed. A person signs it; nothing is live until then. |
| `identity_dq.steward_plan` | read (`gtm_query`) | Plan one data steward bundle (duplicate merges and value fixes) with the evidence and the count, before anyone is asked to approve. |
| `identity_dq.steward_bundle` | proposes (`gtm_act`); approved under the org's approval policy (by default a different human) | Propose that bundle for approval. Show the plan first; the approval says what runs. |
| `funnel.list` | read (`gtm_query`) | The org's funnels (definition.funnel) with their stages and status. |
| `funnel.evaluate` | read (`gtm_query`) | The cohort funnel: per stage entered, converted, rate, sample and median days, with an honest coverage block. Quote the coverage block with every rate. |
| `board.target.get` | read (`gtm_query`) | The revenue target that applies (the signed definition.revenue_target in prod), the dev draft and the spec an editor starts from. |
| `board.target.propose` | you may call it (`gtm_act`) | Propose a revenue target version from the closed-won figures the user gave. A person signs it. Never invent a period or an amount. |
| `board.evaluate` | read (`gtm_query`) | The board: weighted pipeline, conversion, win rate, coverage against the target, slip rate. A number that cannot be computed honestly says unavailable; repeat that, never fill it in. |
| `recommendation.rules.get` | read (`gtm_query`) | The guidance and hard limits the recommendation agent works within (the signed rules, else the shipped ones) and the vocabulary a rule may use. |
| `recommendation.rules.propose` | you may call it (`gtm_act`) | Propose a new definition.recommendation_rules version: thresholds, minimum samples and one allowed action per rule. A person signs it. |

## Screen 5 -- Rules and who approves what (rules, team)

1. The cards of this step (below): show the draft and its evidence; the user approves them in the
   console (their targets are human-only). For `autonomy`, say plainly that outreach never acts within
   caps unless the org baseline already grants it, and that engines go live only at Launch.
2. Show the current policy as read (`policy.get_dry_mode`, `policy.guardrails.get`,
   `policy.engine_modes.get`, `policy.get_autonomy_scopes`) next to the draft, so the user sees the
   change.
3. Seats: `roles.list` shows the profiles and the members. Save the seats the user names (member
   user ids from `roles.list` `members`) with `onboarding.seats.set`. Its `roles.errors` for an agent
   is expected: the binding to a role profile (`roles.assign`) is human-only -- the user saves the
   seats again in the console, or assigns the profiles in Settings > Members. Warn before a seat is
   bound: a profile caps its holder at its base role and removes its denied operations (Operator =
   member; Exec = admin without config / journey / send operations; Ops lead = admin; Engineer =
   builder; Approver = the approver seat, only for a member whose role is Approver, set in Settings >
   Members). `roles.list` returns `keepsSetupAuthority` per profile and `setupStewards` (the owners /
   admins who can still run the build, approve the cards and launch). Never put the sole owner in the
   Operator or Exec seat: seat them as Ops lead (or leave them unseated). The kernel refuses a change
   that would narrow, demote or remove the last setup steward with CONFLICT
   `details.reason` `LAST_OWNER_NARROWING`: the fix is another un-narrowed owner or admin first.
4. Custom role profiles (`roles.upsert`) are human-only: describe what the user wants (base role,
   denied operations, KPIs, actions) and let them create it in the console. A profile only narrows.
5. `exclusivity` (agencies only: the agency-services blueprint, or a runner or stakeholder role
   `agency`): the client exclusivity policy, drafted in review mode with the clients it would protect
   today. Approving proposes the policy (one ChangeSet) for a different person to approve.
6. `completeStep` `rules`, then `team`.

| Card | Publishes through | Approve |
|---|---|---|
| `buying_roles` (Buying roles) | `buying_roles.set` | **a human approves it in the console** (its target is human-only): you prepare the draft, they click Approve |
| `consent` (Consent and GDPR) | `privacy.settings.set` | **a human approves it in the console** (its target is human-only): you prepare the draft, they click Approve |
| `trust` (Dry mode and guardrails) | `policy.set_dry_mode`, `policy.guardrails.set` | **a human approves it in the console** (its target is human-only): you prepare the draft, they click Approve |
| `autonomy` (Autonomy per engine) | `policy.engine_modes.set`, `policy.set_autonomy_scope` | **a human approves it in the console** (its target is human-only): you prepare the draft, they click Approve |
| `exclusivity` (Client exclusivity) | `config.propose_changeset`, `config.validate_changeset`, `config.apply` | you may approve it: it becomes `pending_approval` and a different human approves the ChangeSet / journey / mapping in Approvals |

Before the user decides who approves what, owners and admins can read `risk.tier_readiness`: it lists the
operations that would start needing a named approver when the stricter risk tiers turn on (the
`GTMOS_RISK_TIER_TIGHTEN` flag; off by default as of 0.3.1).

| Operation | Access | Use |
|---|---|---|
| `policy.get_dry_mode` | read (`gtm_query`) | Whether the org is in dry mode. |
| `policy.guardrails.get` | read (`gtm_query`) | The caps, quiet hours, timezone and channels in force. |
| `policy.engine_modes.get` | read (`gtm_query`) | Each engine's dry / live mode. |
| `policy.get_autonomy_scopes` | read (`gtm_query`) | The autonomy grants (org baseline and per engine). |
| `policy.set_dry_mode` | you may call it (`gtm_act`) | Needs engine.configure (the `build` scope). Dry mode: part of the trust card. An agent may turn it ON; turning it off stays with a person. |
| `policy.guardrails.set` | **human only**: agent keys are refused | Caps, quiet hours, timezone, channels: part of the trust card, a human approves it. |
| `policy.engine_modes.set` | you may call it (`gtm_act`) | Needs engine.configure (the `build` scope). Engine live / dry: part of the autonomy card (and Launch); an agent may set an engine dry, going live is a proposal a person approves. |
| `policy.set_autonomy_scope` | **human only**: agent keys are refused | Autonomy grants: part of the autonomy card, a human approves it. |
| `roles.list` | read (`gtm_query`) | Role profiles (Operator, Ops lead, Exec, Engineer + custom) with keepsSetupAuthority, who holds which, setupStewards, the KPI / action catalog. |
| `roles.my_dashboard` | read (`gtm_query`) | The caller's seat dashboard (an agent sees its delegator's). |
| `roles.upsert` | **human only**: agent keys are refused | Create or edit a role profile: owner / admin, human only. |
| `roles.assign` | **human only**: agent keys are refused | Give a member a role profile: owner / admin, human only. |
| `onboarding.seats.set` | you may call it (`gtm_act`) | Save the seats (operator, ops lead, exec, deputy); the role-profile binding it runs is human-only and comes back in roles.errors for an agent. |
| `risk.tier_readiness` | read (`gtm_query`) | Owner or admin. Which operations would start needing approval when the stricter risk-tier flag turns on (`GTMOS_RISK_TIER_TIGHTEN`; off by default as of 0.3.1), and the org's T3 limits. Read it before the user decides who approves what. |

## Screen 6 -- The build

1. `onboarding.engine_readiness`: per picked engine, each requirement met / missing / unknown, with
   the evidence and the remediation. An unknown is reported as unknown, never as met.
2. Tell the user what the build will do (the steps below), then `onboarding.build.start`. It returns
   at once (`run.status` `queued`); one run at a time per org (a second start returns the running one
   with `alreadyRunning: true`).
3. Follow it with `onboarding.build.get` every few seconds until `run.terminal`: report each step's
   status and its real result (ChangeSet, approval, ask and adapter ids). A step you may not run is
   `skipped` with the refusal; a failure carries its reason and the run continues. Stop it with
   `onboarding.build.cancel` only when the user asks.
4. `needsHuman` lists what waits for a person: the proposals of this run (a different human approves
   them in Approvals) and the asks raised. Nothing you do executes an approval. A finished run with
   failed, partial or cancelled steps: fix the cause with the user, then `onboarding.build.start`
   `{"retryRunId":"<run id>"}` re-runs only the failed, partial, cancelled and unfinished steps. A
   `skipped` step is NOT retried that way: once its cause is fixed (a CRM connected, a website
   given), start a new run, optionally only that step: `onboarding.build.start`
   `{"steps":["<step key>"]}`.
5. Walk the missing readiness requirements with the user: each one maps to an earlier screen, a
   connection, or an open ask. Do not mark the build done while a required requirement is missing
   without telling the user it is.
6. `completeStep` `build`.

The build steps, in run order:

| Step | What it does | Runs |
|---|---|---|
| `site` | Read your website for the workspace profile, or use the description you typed (before the cards) | `research.workspace_profile.get`, `research.workspace_profile.refresh` |
| `cards` | Settle the definition cards waiting on an approval, and re-draft the unapproved ones drafted before your website was read | `onboarding.cards.resolve`, `research.workspace_profile.get`, `onboarding.get`, `onboarding.draft_cards` |
| `blueprint` | Create your motion(s) from the chosen templates, as drafts, and propose them | `motion.create_from_template`, `motion.stakeholders.add`, `onboarding.update` |
| `stages` | Suggest a stage for each unmapped CRM value and ask you to decide | `stage_map.unmapped`, `stage_map.ai_suggest`, `asks.create` |
| `crm_adapters` | Read each connected CRM's schema, audit it and propose the mapping | `adapter.get`, `adapter.start`, `adapter.audit`, `adapter.propose` |
| `completeness` | Check how complete your synced data is | `sync.completeness.run` |
| `plays` | Re-rank the plays catalog for your org | `plays.rescore` |
| `score` | Rescore your accounts (no outbound action) | `policy.engine_modes.get`, `score.rescan_organization` |
| `index` | Reindex search and agent memory | `search.reindex_now` |
| `readiness` | Snapshot what each engine still waits on | `onboarding.engine_readiness` |
| `brief` | Regenerate the OS brief (readiness snapshot + your model's cited summary) | `onboarding.brief.refresh` |
| `insight_agents` | Propose enabling the Insight agents package (the recommendation agent) for your approval | `packages.agents`, `packages.enable` |
| `site_redraft` | If your website was read after the cards were drafted, offer to re-draft the cards that read it (your edits and approvals are kept) | `onboarding.get`, `asks.create` |

| Operation | Access | Use |
|---|---|---|
| `onboarding.build.start` | proposes (`gtm_act`); approved under the org's approval policy (by default a different human) | Start the build run (a worker job). Each step runs real operations AS YOU (your scopes, your delegator's role profile); what a step proposes waits for a different human in Approvals. One run at a time; retryRunId re-runs only a finished run's failed / partial / cancelled / unrun steps. Needs engine.configure (the `build` scope). |
| `onboarding.build.get` | read (`gtm_query`) | The run's live log: each step's status, real results and linked ids (ChangeSets, approvals, asks #n, adapters, jobs), and needsHuman (your proposals still waiting, the asks you raised). |
| `onboarding.build.cancel` | you may call it (`gtm_act`) | Needs engine.configure (the `build` scope). Stop a run between steps (its requester or an owner / admin). What a finished step proposed stays proposed. |
| `onboarding.cards.resolve` | you may call it (`gtm_act`) | Needs engine.configure (the `build` scope). Settle the cards waiting on an approval: executed = approved, rejected / expired = failed (editable again). Never approves anything; the build's first step runs it. |
| `onboarding.engine_readiness` | read (`gtm_query`) | Per picked engine: each requirement met / missing / unknown, with the evidence read and the next step. |
| `config.promotion_status` | read (`gtm_query`) | Definitions still in dev (not live) and what must be signed. |
| `plays.rescore` | you may call it (`gtm_act`) | Rescore the plays once the definitions changed (the build's plays step runs it too). |

## Screen 7 -- First motion and 90 days (plan, launch)

1. Read the plan in `onboarding.get` (`plan.phases`, `deferred`, `overCapacity`, sized by the hours a
   week; each item says why it is there, who owns it and what it waits on). The user shapes it with
   `onboarding.plan.set` (keys from `plan.phases[].items[].key` / `plan.deferred[].key`, play refs
   from `plays.catalog`): `add`, `remove`, `defer` with a reason, `undefer`, `order`, `phase`,
   `hours`. A play they want that the catalog does not have: `request` (it runs `studio.request` as
   you); a catalog play not installed yet: `add` with `install: true` (it ships only after a
   different person approves it in Studio). With a competitor list the plan adds the competitive plays
   it has facts for: `displacement:competitor-displacement` when companies use a listed competitor
   (Current vendor) and `win_back:competitor-win-back` when deals were lost to one; each says how many.
2. `onboarding.brief.refresh` (readiness checked live + the model's cited summary), then
   `onboarding.brief`: give the user the Markdown, or save it where they ask. A withheld section says
   why (role, scopes); a summary sentence without evidence is never shown.
3. Going live: `onboarding.launch.preview` says per definition what Launch would sign / promote and
   per engine what the approved autonomy card allows. Launch (`onboarding.launch`) is human-only: show
   the preview and ask the user to click Launch in Setup > Build and launch (signing is four-eyes
   under the default policy: a teammate other than the proposer signs and approves each promotion; under
   `self_approval_allowed` an owner or admin signed in as themselves may sign and approve their own).
   Outside Launch you may
   propose `env.promote` (rule 7). The preview's `warnings` never block launch: say them ("No approved
   proof: drafts will make no claims.").
4. `completeStep` `plan`, then `launch`. Then summarise: what is live, what waits for whom
   (approval ids, ask numbers), and the Open items.

The motion and the recommendation loop (GTM OS 0.2.6, check Step 0 first). `motion.assess` ranks the
motions on real counts; `motion.decide` and `motion.change` are the person's, so show the ranking and let
them record it. After launch, `recommendation.generate` runs the built-in AI agent over the computed KPIs
and the funnel and stores the recommendations that pass validation (with no model connected it answers
NOT_CONFIGURED; there is no rule fallback). If the user connected no model key but your own agent is connected
over MCP, read `recommendation.context`, write the set from it and post it with `recommendation.submit`.
The recommendation rules are guidance and hard limits for that agent, never a trigger.
`recommendation.accept`, `recommendation.dismiss` and
`recommendation.start_mission` are the owner's, and `recommendation.withdraw` (a premise turned out false, even after an act) an owner's or admin's (agent keys are refused). After an accept you may call
`recommendation.act` (approved under the org's approval policy, never by you) and, later, `recommendation.measure`.
`motion.checkpoint` (the +30, +60 and +90 day readings) is the person's too: bring the real numbers.

| Operation | Access | Use |
|---|---|---|
| `motion.assess` | read (`gtm_query`) | Rank the GTM motions on the org's real counts and the seven intake answers: fit, blocking gaps, why not. Never answer an intake question for the user. |
| `motion.get` | read (`gtm_query`) | The motion in force: the decision and its reason, the history and the +30, +60 and +90 day checkpoints. |
| `motion.decide` | **human only**: agent keys are refused | Record the motion the person chose and why. A person's decision, append-only. |
| `motion.change` | **human only**: agent keys are refused | Change the motion with a reason; the new blueprint is proposed and a different person approves it. |
| `motion.checkpoint` | **human only**: agent keys are refused | Record a +30, +60 or +90 day checkpoint: what was expected against what was observed. A person records it; agent keys are refused. |
| `recommendation.list` | read (`gtm_query`) | The recommendations from the funnel, newest first, with evidence, proposed action, tier, owner, state and outcome. |
| `recommendation.get` | read (`gtm_query`) | One recommendation with its approval and measured outcome. |
| `recommendation.generate` | you may call it (`gtm_act`) | Run the built-in recommendation agent (an AI model) over the organization's computed KPIs, funnel, history and guidance; code validates every recommendation before it is stored. It only proposes; nothing runs. With no model connected it answers NOT_CONFIGURED (there is no rule fallback). Owner or admin only. |
| `recommendation.context` | read (`gtm_query`) | For your own agent (MCP) when no model key is connected: the layered context the built-in agent reads (profile, KPIs, history, guidance), the allowed operations and the exact answer format. Read it before recommendation.submit. Owner or admin only. |
| `recommendation.submit` | you may call it (`gtm_act`) | Post a RecommendationSet you wrote from recommendation.context. It is validated and stored exactly like the built-in agent's, and only proposes. Rate limited: one set a minute and a few an hour per organization. |
| `recommendation.accept` | **human only**: agent keys are refused | The owner says yes to a recommendation. Nothing runs yet. Agent keys are refused. |
| `recommendation.dismiss` | **human only**: agent keys are refused | Dismiss a recommendation with a reason. Agent keys are refused. |
| `recommendation.withdraw` | **human only**: agent keys are refused | Withdraw a recommendation whose premise turned out false, with a reason, even one already acted on. It cancels nothing: it returns the tasks the approved action created (linkedTaskIds) for a person to cancel. An owner or admin signed in as a person; agent keys are refused. |
| `recommendation.start_mission` | **human only**: agent keys are refused | Start a bounded mission from an accepted low-risk recommendation. Agent keys are refused; nothing runs until a person approves the mission plan. |
| `recommendation.act` | proposes (`gtm_act`); approved under the org's approval policy (by default a different human) | Act on an accepted recommendation: its operation is proposed at its own tier and approved under the org's approval policy. |
| `recommendation.measure` | you may call it (`gtm_act`) | Read the same funnel again over the same cohorts and write before and after into the recommendation's outcome. |
| `plays.catalog` | read (`gtm_query`) | The plays the plan can use (refs catalog:<key>, org:<key>, request:<id>). |
| `onboarding.plan.set` | you may call it (`gtm_act`) | Shape the 90-day plan: add plays from plays.catalog to a lane, remove, defer with a reason, bring back, reorder, pin a lane, set your own hours, ask Studio for a new play (request). Capacity comes from the Welcome hours; what does not fit is deferred with the reason. Publishes nothing. |
| `studio.request` | you may call it (`gtm_act`) | Request a new play the catalog does not have (onboarding.plan.set request does the same and puts its review in the plan). |
| `onboarding.brief` | read (`gtm_query`) | The smart OS brief for the caller (Markdown + sections): company, their words, engines + readiness, data, approved definitions, rules + seats, guessed-for-you drafts, numbered open asks, the 90-day plan, decisions (approval ids), the model's cited summary. |
| `onboarding.brief.refresh` | you may call it (`gtm_act`) | Check engine readiness live (the plan reads it) and have the org's model write the cited summary (uncited sentences dropped; no model = said so). |
| `onboarding.launch.preview` | read (`gtm_query`) | What Launch would sign, promote and turn live (nothing written): tell the person what launching needs. |
| `onboarding.launch` | **human only**: agent keys are refused | Launch: sign + promote every setup definition, engines live only per the approved autonomy card. A human runs it in the console. |
| `definition.sign_many` | **human only**: agent keys are refused | Sign the proposed definitions: a human, never the person who proposed them. |
| `env.promote` | proposes (`gtm_act`); approved under the org's approval policy (by default a different human) | Needs engine.configure (the `build` scope). Propose promoting dev -> prod; a different human approves and executes it. |

## Human-only: what you do instead

Every operation below refuses an agent key with `FORBIDDEN: Operation "<name>" can only be performed by a human` (the ARR band with its own
FORBIDDEN). That is expected, not an error to work around. For each one: do the part you may do
(prepare and edit the draft, propose, read the preview), then ask the human to finish it, naming the
screen and the button, and record it as an Open item.

| Refused for agents | What you do instead |
|---|---|
| `model.connect` | Never ask for the model key in chat or write it to a file. Send the user to Setup > Connect your AI (paste, Test and save); read model.status afterwards. |
| `profile.arrBand` | Never ask for it, never store it. Tell the user to set it in Setup > Your company themselves (or leave it empty: it stays private). |
| `composio.connect` | Connecting a new app is an OAuth sign-in: give the user the console link (Integrations > Apps, the app's Connect), then run composio.sync_connections when they say done. |
| `money.settings.set` | Prepare the money card (edit it to what the user confirmed); the user approves it in Setup > Your definitions. |
| `deal_type.set` | Prepare the deal_words card; the user approves it in Setup > Your definitions. |
| `territory.upsert` | Prepare the owners card; the user approves it in Setup > Your definitions. |
| `brand.set` | Prepare the brand_voice card from their words and their brand documents; the user approves it in Setup > Your definitions. |
| `buying_roles.set` | Prepare the buying_roles card; the user approves it in Setup > Rules and people. |
| `privacy.settings.set` | Prepare the consent card; the user approves it in Setup > Rules and people. |
| `policy.guardrails.set` | Prepare the trust card (caps, quiet hours, timezone, channels); the user approves it in Setup > Rules and people. |
| `policy.set_autonomy_scope` | Prepare the autonomy card; the user approves it in Setup > Rules and people. |
| `roles.upsert` | Describe the profile the user wants (base role, denied operations, KPIs, actions: it only narrows); an owner / admin creates it in Settings > Members. |
| `roles.assign` | Save the seats with onboarding.seats.set (its roles.errors is expected); an owner / admin saves them again in Setup > Rules and people, or assigns the profile in Settings > Members (never the sole owner as Operator or Exec: LAST_OWNER_NARROWING). |
| `definition.sign_many` | List what waits to be signed (config.promotion_status, onboarding.launch.preview); under the default policy a human other than the proposer signs it; under self_approval_allowed an owner or admin signed in as themselves may sign their own. |
| `proof.propose_activation` | Prepare the draft proof (proof.extract_from_document / proof.update) and tell the user to propose activation in Settings > Proof library; a different person approves it. |
| `voice.customer_language.approve` | Mine the phrases (voice.customer_language.mine) and tell the user to review them in Settings > Proof library > Customer language. |
| `onboarding.launch` | Read onboarding.launch.preview and tell the user exactly what Launch will sign, promote and turn live; they click Launch in Setup > Build and launch. |
| `motion.decide` | Run motion.assess and show the ranking with its gaps; the person decides in the console and gives the reason. Never record a motion for them. |
| `motion.checkpoint` | Read motion.get for the checkpoint dates and bring the real numbers (funnel.evaluate, board.evaluate); the person records what they expected against what they observed in the console. |
| `motion.stakeholders.add` | Save the stakeholders the user names with onboarding.update (a member by user id, someone outside the org by name and email); the user adds them to the motion in the console, or the build does when a person runs it. |
| `motion.change` | Show motion.get and the checkpoints; the person changes the motion in the console with a reason. |
| `recommendation.accept` | Show the recommendation with its evidence (recommendation.get); the owner accepts it in the console. |
| `recommendation.dismiss` | Say what you would dismiss and why; the owner dismisses it in the console. |
| `recommendation.withdraw` | Show which premise turned out false and the evidence; an owner or admin withdraws it in the console (Withdraw, with a reason). |
| `recommendation.start_mission` | Tell the owner the recommendation is eligible once accepted; they start the mission in the console and a different person approves its plan. |

## Open asks

Every gap becomes a numbered ask with an owner, never a guess: `asks.list` shows them (number,
kind, owner, status). When the owner answers in the conversation, record it with `asks.answer` and
then save the value through the screen's own operation. You answer only the asks you own: for any other, give the answer to the ask's owner (or a member relays it in the console). Report the open asks in every summary.

## On an older instance

The setup operations above ship with GTM OS 0.2.5. If `gtm_describe` does not know one, the instance
is older: say which part needs the update, carry on with what exists, and ask an operator to update
the instance (console Settings > Updates, or `gtm upgrade`). Never imitate a missing operation with
other writes.
