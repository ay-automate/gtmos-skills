---
name: gtmos-setup
description: Install, connect and configure GTM OS for this workspace from zero -- prerequisites, an existing or a new local instance, the agent key, the live docs, connections, approvals -- then hand off to /build-gtm-system. Use FIRST whenever GTM OS is not set up yet (no .claude/gtmos-instance.json with an apiUrl, or `gtm doctor` fails).
---

# GTM OS setup runbook (Claude executes this)

You run every step yourself with the Bash tool. You stop ONLY at the blocks marked
**ASK THE USER**: ask, wait for the answer, then do what the block says next. Never skip a check,
never invent a command or a flag: every command below exists in this `gtm` CLI (`gtm help`,
`gtm <command> --help`). If a command fails, read its message (each one names the fix), fix it or
ask, and re-run the same step.

Conventions used below:

- Talk to the API on `http://127.0.0.1:<api port>` (not `localhost`: Node may resolve it to IPv6
  and miss Docker's port). Browser links use the console URL the setup printed
  (`http://localhost:<console port>` by default).
- `<api>` = `http://127.0.0.1:3001` unless the user chose other ports; `<console>` = the console URL;
  `<org id>` = the organization id; `<owner>` = the owner email; `<instance dir>` = the folder
  `gtm setup` ran in (`instance` for a new install; the owner password is kept outside it).
- Shell state does not survive between your Bash calls: put the variables a command needs in the
  same call.
- Passwords and `.env`: never print or ask for the owner password, and never read a `.env` file (do not
  open, `cat`, `sed` or `grep` it; this workspace's `.claude/settings.json` refuses any command that
  names a `.env` file or the secret folder below). Since GTM OS 0.3.3 `gtm setup` keeps the
  owner password (and a team approver's) out of `.env`: in the OS credential store or, where there is
  none, in a sealed private file in the CLI's config folder (`owner-secrets`), outside this workspace.
  Never open that folder or read the password from the OS store. The owner sign-in is
  `gtm login --instance <instance dir>`: the CLI finds the password itself and never prints it.
- You NEVER read, use or ask for the approver's password. You never approve anything.
- Step-up factors in the console's Settings > Security (passkeys and the authenticator app) are the
  person's own. You never add, use or remove one for them, not even with a browser tool or a virtual
  authenticator, and never ask for an authenticator code. Their operations refuse agent keys.
- **Never silent.** If any operation or command is refused (FORBIDDEN, NOT_CONFIGURED,
  VALIDATION_FAILED) or turns into a proposal, tell the user in the same reply: the operation, the
  error, and the exact fix (console path + button, missing scope, or who must approve). Add it to
  the Open items in `.claude/memory/setup-status.md`; never skip the step silently.

## Step 0 -- Probe what the instance really has

Do this first when an instance already answers: `.claude/gtmos-instance.json` has an `apiUrl`, or the
gtmos MCP server is connected. (Codex and other agents have no slash command: read this whole skill and
start here.)

1. Call `gtm_query {"name":"harness.status"}` (no input). It returns the operation count, the
   `operationsHash`, the skills tag the instance expects and the first-win path. Compare
   `operationsHash` with `referenceOpsHash` in `.claude/gtmos-instance.json`: a difference means the
   instance changed since `gtm init`, so run `gtm init --refresh` once the instance is reachable.
2. Call `gtm_describe` with no argument for the catalog this instance serves, and with a `name` for an
   operation just before its first use.
3. If the instance does not know an operation a step names, skip that sub-step and say why in the same
   reply ("this instance has no `<operation>`"). Add it to the Open items in
   `.claude/memory/setup-status.md`. Never call another operation in its place and never invent one.
4. No instance is connected yet, or `harness.status` is unknown (an instance older than GTM OS 0.2.6)?
   Skip the call, carry on with Step 1, and come back to `gtm_describe` after Step 4, once
   `gtm doctor` passes.
5. Any call that proposes an effect (`gtm_act`) takes an optional `justification`: why now, in your own
   words, at least 10 characters. Required for agent proposals at tier T2 and above only where the
   instance enforces it (`GTMOS_JUSTIFICATION_ENFORCE`; off by default as of 0.3.1). Send one every time.

## Step 1 -- Prerequisites and an existing instance

First, if this session was already running when `gtm init` wrote `.claude/` (the user typed
`/setup-gtmos` and got "No commands match", or `/build-gtm-system` is missing): Restart Claude Code in
this folder so it loads the new commands and skills (/setup-gtmos, /build-gtm-system...). Tell the user
exactly that and stop until they have restarted; Claude Code reads commands and skills only at startup.

Run, and summarise in one short table (OK / MISSING + the fix):

```bash
docker info --format '{{.ServerVersion}}'          # Docker running? (fix: start Docker Desktop / the docker service)
node -v                                             # Node 22 or newer (fix: install Node 22 LTS)
gtm version --offline                               # the CLI (fix: npm i -g @gtmos/cli)
df -h .                                             # >= 10 GB free on this drive (images + database)
node -e "const o=require('os');console.log((o.freemem()/2**30).toFixed(1)+' GB free RAM of '+(o.totalmem()/2**30).toFixed(1))"
```

Recommend at least 4 GB of free RAM for a new stack (Postgres, api, worker, MCP, console). Then
detect an instance that is ALREADY running on this machine:

```bash
curl -s -m 3 http://127.0.0.1:3001/health                                   # {"status":"ok"} = a GTM OS API answers
docker ps --format '{{.Names}}  {{.Ports}}' | grep -- '-api-1'              # which compose project runs it
cat .claude/gtmos-instance.json 2>/dev/null                                 # apiUrl set = this workspace is already connected
```

`gtm init` already probed 127.0.0.1:3001 and said so in its output when one answered.

- `.claude/gtmos-instance.json` has an `apiUrl` and `GTMOS_AGENT_TOKEN` is set in your environment:
  run `gtm doctor` (step 4). If it passes, setup is done: go to step 6.
- Something is MISSING: tell the user exactly what and how to fix it.

> **ASK THE USER** (only if something is missing): "Please fix <item> (<how>) and tell me when it
> is done." After the reply, re-run the failed checks; continue only when they pass.

## Step 2 -- One grouped question

Before asking, gather the defaults:

```bash
docker images --format '{{.Repository}}:{{.Tag}}' | grep -E '/gtmos-(api|console|worker|mcp):'   # local images?
node -e "const n=require('net');for(const p of [3000,3001,3004,5432])n.createServer().once('error',()=>console.log(p,'busy')).once('listening',function(){console.log(p,'free');this.close()}).listen(p,'127.0.0.1')"
```

- Version default: if all four images `gtmos-api`, `gtmos-console`, `gtmos-worker`, `gtmos-mcp`
  exist locally with the same tag, use that tag with `--no-pull` and their registry prefix as
  `--registry` (for example `ghcr.io/ay-automate`); otherwise `stable`, pulled from the default
  public registry `ghcr.io/ay-automate`.
- Ports default: 3000 (console), 3001 (api), 3004 (MCP), 5432 (Postgres); for a busy one propose
  the next free port.

> **ASK THE USER** (one message, all at once):
> 1. *Only if an instance answered in step 1:* "A GTM OS instance is already running at
>    http://127.0.0.1:3001 (<compose project>). Use it (recommended), or install a new one (it needs
>    other ports)?"
> 2. Organization name.
> 3. Owner email (the account you work as; Claude acts as an agent on its behalf).
> 4. "Just you, or a team?" Just you (the default): you approve your own changes and no second
>    person is needed. A team: a second person must approve; then ask for the approver's
>    email (a DIFFERENT person from the owner). Either way it can be changed later in
>    Settings > Safety. Never ask a solo user for an approver.
> 5. Version: "<local tag> (local images, no download)" or "stable" -- show the default.
> 6. Ports: the defaults above, or the free ones you propose for each busy port.
> 7. Provider keys: which do you have ready -- the AI model key first (Anthropic or OpenRouter;
>    OpenAI or Gemini also work), then looot, Resend? "The AI model key is the first setup step:
>    every recommender, monitor and classifier is an AI agent. Have it at hand: right after the install
>    you paste it in the console (Setup > Connect your AI, or Integrations > Agents), where it is live at once --
>    no restart. No model key? Your own agent connected over MCP can do the AI work instead."
>
> For **use existing** ask instead: the owner email of that instance, the organization id
> (console Settings > Developer shows it), and the folder `gtm setup` ran in for it (you only pass
> the folder to the CLI and never open anything in it; the CLI finds the owner password itself). If
> there is no such folder on this machine, the person does the owner-only steps themselves in the
> console when you reach them. Never ask them to type the owner password in chat.
>
> After the reply: summarise the answers back in one line and continue with step 3.

## Step 3 -- Install (new instance only)

**Use existing:** skip this step. `<api>` = `http://127.0.0.1:3001`, `<instance dir>` = the folder
the user gave. Read `org.approval_policy.get` in step 7 to see who approves there.

**Install new:** the stack goes in the subfolder `instance/`, so its compose file and `.env` never
mix with this agent workspace:

```bash
gtm setup instance --org "<org name>" --email <owner> --solo \
  --version <tag|stable> [--no-pull] \
  [--api-port <n>] [--console-port <n>] [--mcp-port <n>] [--postgres-port <n>] \
  --no-harness
```

- Just you: `--solo` (setup records "I can approve my own changes" as the owner's choice). A team:
  replace `--solo` with `--team --approver-email <approver>`.
- `--no-harness`: this workspace already has the harness from `gtm init`.
- Pass a `--*-port` flag only for a port the user changed. The generated `instance/.env` keeps
  `PUBLIC_API_URL` / `PUBLIC_CONSOLE_URL` / `PUBLIC_MCP_URL` in step with those ports.
- It takes a few minutes (first start runs the database migrations). It is idempotent: if it stops
  half-way, fix what it reports and run the same command again.
- `<instance dir>` = `instance`; `<org id>` = the `Org id` line `gtm setup` printed (never read it
  from the `.env`).
- Provider keys (the AI model key first, then looot, Resend) go in the console in step 6 (per
  org, live immediately, no restart). Do NOT add them to `instance/.env` after the stack is up: an
  env change only applies when the containers are recreated.
- Containers recreated (this install restarts the worker; `gtm up`, `gtm upgrade` or
  `docker compose up -d --force-recreate` recreate them) drop Claude Code's MCP session: tell the user
  "run `/mcp` to reconnect the gtmos server" before you use the MCP tools again.

Tell the user (never print the passwords): "GTM OS is running. Console: <console>. Your password is
not in `instance/.env`: `gtm setup` kept it in your OS credential store (or a sealed private file),
outside this workspace. To see it for the console sign-in, run
`gtm login --instance instance --as owner --reveal` yourself, in your own terminal and not through
me: it refuses agents and pipes." For a team add: "To hand the approver their password, run
`gtm login --instance instance --as approver --reveal-once` the same way; it shows it only once.
Give it to them privately; I will never use it."

## Step 4 -- Agent key, connect this workspace, check

Mint an AGENT key (it acts as the agent, proposes, never approves) with the owner's session, in
ONE call so the session token and the password never appear in the transcript:

```bash
export GTMOS_API_URL=<api> GTMOS_ORG=<org id>
export GTMOS_TOKEN="$(gtm login --instance <instance dir> --email <owner> --console-url <console> | sed -n "s/^export GTMOS_TOKEN='\(.*\)'$/\1/p")"
gtm token create --name claude-code --client claude-code --preset full-gtm-engineer --expires-days 90
```

The **Full GTM engineer** preset (record.read, record.write, engine.configure, connection.manage --
never action.approve) lets you configure everything an owner/admin can, except approving, agent
keys / roles, OAuth sign-ins and Dry Mode. A key without engine.configure is refused every
"build" operation (definitions, workspace settings, research profile, fields, pipelines, flags).

If you should not run that call (there is no instance folder on this machine, or the person keeps the
owner sign-in to themselves), the person makes the key instead: console Settings > Developer > Create
agent key (Full GTM engineer is the Claude Code default), or, signed in with `gtm login` in their own
terminal, `gtm token create --name claude-code --client claude-code`. They pass it to
`gtm init --url <api> --key <agent key> --yes` in this folder themselves and set `GTMOS_AGENT_TOKEN`
as below; never ask them to paste the key into the chat.

(`gtm login --instance` finds the owner password itself, in the secret store outside that folder,
and never prints it; `--console-url` must be the console origin the API trusts. If it answers that
no password is stored, the person stores it again in their own terminal with the `gtm setup` command
it names; never ask for the password. If it notes that the password is still in that folder's
`.env` (an install from before 0.3.3), it still signs in: tell the person that
`gtm doctor --dir <instance dir>` (or `gtm up` in that folder) moves it into the store without
printing it.) The `gtm token create` output of that one call shows the key ONCE with its export lines. Then connect this workspace
to the instance and pull the LIVE reference docs:

```bash
gtm init --url <api> --key <agent key> --yes
GTMOS_AGENT_TOKEN='<agent key>' gtm init --refresh --yes
GTMOS_API_URL=<api> GTMOS_TOKEN='<agent key>' GTMOS_ORG=<org id> gtm doctor
```

`gtm init` writes `.claude/gtmos-instance.json` (no secret), refreshes `.mcp.json` (Bearer
`${GTMOS_AGENT_TOKEN}`), `.claude/gtm-context.md` and `docs/gtmos/reference/` from the live org. It
refuses a key that can approve (exit 3). `gtm doctor` lists what is not live yet -- step 6 fixes it.
A doctor line about the headcount binding (GTM OS 0.3.3) means the binding is an older shipped version (a
blueprint applied before 0.3.2) or was changed by hand: run
`gtm blueprint refresh-check`, and only when it answers `old_shipped` propose the shipped version with
`gtm blueprint refresh-propose`: a person approves it, signs the new version and promotes it, and nothing
changes before that. A `customized` binding is reported with its differences and never written.

The key is stored ONLY in the user's environment, never in a file of this workspace. Claude Code
reads `GTMOS_AGENT_TOKEN` when it starts and expands it into the `.mcp.json` header, so the MCP
server connects only after a restart with the variable set.

- NEVER write the key into `.mcp.json` (it stays `Bearer ${GTMOS_AGENT_TOKEN}`), `CLAUDE.md`,
  `.claude/settings.json`, `.claude/settings.local.json` or any other file, and never ask the user
  to paste it back into the chat. (Claude Code's docs do not state that a settings file's `env`
  feeds the `.mcp.json` `${VAR}` expansion, so the OS environment is the only supported place.)
- If `gtm init` warns that `.mcp.json` holds a literal credential, the gtmos entry has been rewritten
  to `${GTMOS_AGENT_TOKEN}`; have the user revoke that key (`gtm token revoke <key id>`) and use a
  fresh one from the environment.

> **ASK THE USER**: "Set the agent key in your environment, then restart Claude Code in this folder
> (I keep going with the CLI until then):
> - Windows PowerShell (persistent): `[Environment]::SetEnvironmentVariable('GTMOS_AGENT_TOKEN', '<agent key>', 'User')`
>   -- then open a NEW terminal.
> - macOS / Linux: add `export GTMOS_AGENT_TOKEN='<agent key>'` to `~/.zshrc` or `~/.bashrc`, then
>   open a new terminal.
>
> After the restart, run `/mcp`: the `gtmos` server must show connected."
>
> Meanwhile you continue: pass `GTMOS_AGENT_TOKEN='<agent key>'` (and `GTMOS_TOKEN` for `gtm`
> commands) inline per call, or call the REST API directly:
>
> ```bash
> curl -s "<api>/v1/operations/<query op>?input=<url-encoded JSON>" -H "Authorization: Bearer <agent key>" -H "x-gtmos-organization-id: <org id>"
> curl -s -X POST "<api>/v1/operations/<write op>" -H "Authorization: Bearer <agent key>" -H "x-gtmos-organization-id: <org id>" -H "content-type: application/json" -d '<JSON input>'
> ```
>
> Queries are GET with `?input=`, writes are POST with a JSON body. After the restart use the MCP
> tools (`gtm_query`, `gtm_propose`, ...) instead.

## Step 5 -- Read the docs you just pulled

Read `docs/gtmos/README.md`, then `docs/gtmos/guides/04-connections.md` and
`docs/gtmos/reference/connections.md`. Before any operation below, read its entry in
`docs/gtmos/reference/operations.md` (never guess a field). Re-pull them any time with
`gtm init --refresh`.

## Step 6 -- Connections, in this order

Check what is missing first: `instance.readiness` (or `gtm doctor`). Provider keys always go in
as Connections (stored per org, live at once, no container restart) -- never by editing
`instance/.env`. For each key below (the user told you in step 2 which they have ready):

> **ASK THE USER** (per provider): never take a key pasted in chat. Call `connections.request_secret`
> `{"provider":"<provider>","label":"<provider>"}` (or `{"connectionId":"<id>"}` to replace a key), give the
> person the returned `item.url`, and tell them to type the key there (private; it goes from their browser to
> GTM OS and never through you).
>
> Then wait for "done" and check `instance.readiness`. Never ask for the key in chat and never repeat one.

1. **AI model (the first setup step, do it before anything else):** every recommender, monitor and
   classifier in GTM OS is an AI agent, so the model key comes first. Anthropic and OpenRouter are the
   recommended providers (`anthropic`, `openrouter`); OpenAI (`openai`) and Gemini (`gemini`) are optional.
   The user connects it in the console (Setup > Connect your AI, `<console>/org/<org id>/onboarding?step=model`:
   paste the key, press Test and save, set the monthly spend cap) or on Integrations > Agents; `model.connect`
   and `model.budget.set` are the person's, never yours, and you never see or store the key. Read `model.status`
   afterwards. With no model key, the user's own agent connected over MCP can do the same work:
   `model.status` then reports `aiAvailable` with reason `agent_only`, and recommendations come from
   `recommendation.context` and `recommendation.submit`. At least one of the two must be live.
2. **looot** (`looot`): the only third-party data provider (enrichment, search, intent).
3. **Resend** (`resend`): email sending when no Gmail / Microsoft 365 mailbox sends.

A connection stored but never tested reads `configured_unverified`. `connections.test`, `connections.preflight` and
`crm.sync` run DIRECTLY with your agent key when the key is granted that app (Integrations > Agents): call them, read the
result (`status`, `message`, `cached`) and fix what it says; do not ask a person to press Test or Sync. They are limited (6 checks a
minute, one check per connection every 30 seconds, 100 a day per organization, one agent CRM sync every 10 minutes): on
`RATE_LIMITED` wait `retryAfterMs`; on `FORBIDDEN` with `no_grant` or `app_not_granted` ask a person to grant the app, or call again with
`mode: "propose"` and the approver approves it (step 7). `crm.sync` only reads the CRM. You never see a secret.

4. **Composio** (the user's own apps: CRM, Search Console, Ahrefs, Slack, ...). In 0.3.0 there is NO
   Composio sign-in. The person links their Composio project once with a project key that starts with
   `ak_` (a Connect key `ck_...` or a user key is refused), then every app is connected from the
   **Integrations > Apps** grid inside GTM OS.

   Check first: `integrations.setup.status` (GET). State `linked` means the key is in; `not_linked`
   means it is not; `needs_project_key`, `key_invalid` and `key_missing_permissions` say what is
   wrong with the key.

   > **ASK THE USER** (only when the state is not `linked`): "Get a project key at
   > platform.composio.dev (your project > Settings > API Keys, it starts with `ak_`). Paste it in
   > <console>/org/<org id>/integrations (Integrations > Apps), or give it to me. Tell me when it is done."
   >
   > If they give you the key and no working key is linked yet, store it:
   > `integrations.setup.link_key` `{"apiKey":"<key>"}` (the key is tested first, stored sealed and
   > never echoed; the older name `composio.set_api_key` works too). Replacing a working key needs a
   > person in the console. Then run `integrations.setup.test` and check `integrations.setup.status`
   > again.
   >
   > Also tell them, once: copy the callback address from the Apps banner
   > (`<console URL>/integrations/callback`) into the callback verifier of the Composio project (only
   > they can do this; GTM OS shows "not verified"), and make sure the worker is running, because it
   > loads the app list.

   Then connect the apps. Connecting is a human step (`integrations.connect` cannot be run by an
   agent), so you guide and check:

   > **ASK THE USER**: "In Integrations > Apps, search for each app you use (your CRM, Search Console,
   > Ahrefs, Slack, ...) and click **Connect**. Sign in on the page that opens. Tell me when each one
   > is done."

   1. **Check**: `integrations.status` (GET, read only) lists the connected accounts and what
      changed; every app you need must show an active account. `integrations.accounts.list`
      `{"appSlug":"<app>"}` shows the accounts of one app. An app can have several accounts.
   2. **Not there?** Connections made only in the Composio dashboard are not picked up. Ask them to
      connect the app again from the Apps grid. (`composio.sync_connections` still answers but only
      reports; `composio.adopt` and the Composio sign-in are retired.)
   3. **CRM of record**: `crm.settings.set` `{"crmOfRecord":"<toolkit>"}` once the CRM app is connected
      (owner/admin; if it is refused for the agent key, ask the user to pick it in the CRM settings).

   A `FORBIDDEN` "does not hold the connection.manage scope" means the key was created without it:
   mint a new key with `--scopes record.read,record.write,engine.configure,connection.manage` (step 4).

   5. **Pull the data now** (owner / admin, or this agent key they scoped), so the setup drafts from
      real data: `product_analytics.sync` (PostHog, Mixpanel, Amplitude: product events become contact
      signals; PostHog / Mixpanel need `<toolkit>/project_id` via `connections.set_provider_setting`),
      `transcripts.sync` (Fireflies, Gong, Zoom, Fathom into conversation memory) and
      `outbound_rails.sync_replies` (Smartlead, Instantly, lemlist replies). Each keeps its scheduled
      pull; NOT_CONFIGURED = that tool is not connected. `outbound_rails.list` shows the rail senders
      and campaigns a sending lane can bind (every send still goes through the approval gate).

   Google Search Console is REQUIRED only if the org uses the SEO & GEO engine; then also set the
   property (`connections.set_provider_setting` `gsc/site_url` = `sc-domain:<domain>`) -- see
   guide 04.

5. **Sending domain** (for email outreach). GTM OS has no DNS operation: `lane.activate` checks
   SPF, DKIM and DMARC when a lane goes live.

   > **ASK THE USER**: "Which domain do you send from, and through which provider (Resend, Google
   > Workspace, Microsoft 365)?" Then print the records to add at their DNS host:
   >
   > - SPF: one TXT on `<domain>` starting `v=spf1`, including the provider's sender (the exact
   >   include comes from the provider: Resend > Domains, or the Workspace / 365 admin).
   > - DKIM: the TXT (or CNAME) at `<selector>._domainkey.<domain>` the provider shows.
   > - DMARC: a TXT on `_dmarc.<domain>`, e.g. `v=DMARC1; p=none; rua=mailto:dmarc@<domain>`.
   >
   > "Tell me when they are added." Then check them: `nslookup -type=TXT <domain>` and
   > `nslookup -type=TXT _dmarc.<domain>`. Not visible yet: DNS can take time; continue and
   > re-check before go-live.

6. **Messaging add-on (Unipile)** -- optional. Today it sends LinkedIn invites and messages; more channels are planned. Ask whether they want LinkedIn steps; if yes they add it on
   the Unipile card (Integrations > Other): Unipile v2 takes an Account API key only (no DSN), Unipile v1 the API key and the DSN.

Finish with `instance.readiness` (or `gtm doctor`): show the "Required connections" that are still
not live and what each needs.

## Step 7 -- Approvals

Read `org.approval_policy.get`. Explain to the user, briefly: Claude PROPOSES every customer-facing
action and every config change that goes live, and it is approved as the organization's approval policy
says, by default by a person in **Approvals**
(<console>/org/<org id>/approvals). You never approve, and you never use anyone else's credentials.

- `self_approval_allowed` ("I can approve my own changes", just you): the owner, or an admin, signed in as
  themselves (console, their own CLI or MCP session) approves, signs and runs their own changes and Claude's
  proposals. No second admin is needed; do not ask for one.
- `second_person_required` ("A second person must approve", a team): a DIFFERENT owner or admin approves,
  never the person Claude works for. The approver signs in to the console AS THE APPROVER account; you never
  use the approver's credentials.
- Either way, approving does not run the change: in Approvals the approver presses "Approve", then someone
  presses "Run it now". Under `second_person_required` the approver or any other member runs it (never the
  proposer nor the person Claude works for); under `self_approval_allowed` the person Claude works for may run
  it too.
- An Approver seat (GTM OS 0.3.3) is for someone who should only say yes to outbound messages, often the person
  whose name is on them. An owner or admin invites them as an Approver, or changes a member's role to it, in
  Settings > Members (<console>/org/<org id>/members); `gtm member add` gives only member or admin. An
  approver decides waiting messages one at a time in Review (<console>/org/<org id>/review): approve, edit the
  text then approve, or reject with a reason. Nothing else: never a message they proposed, never a config
  change, and never the run, so someone else runs what they approved (as above). A team still needs an owner
  or admin approver for config changes.

> **ASK THE USER** (only `second_person_required` with no second admin): "Your organization needs a
> second admin to approve, or, if you work alone, choose 'I can approve my own changes' in
> Settings > Safety (<console>/org/<org id>/safety). To add an admin, run in YOUR own
> terminal (not here, so I never see the password):
> `gtm member add --email <approver> --password '<a password>' --role admin --org <org id>` with
> that instance's `.env` loaded, or invite them in Settings > Members
> (<console>/org/<org id>/members)."
> If they say they work alone, you may call `org.approval_policy.request_change`
> `{"policy":"self_approval_allowed","reason":"<their words>"}`: it changes nothing until they click
> Confirm in Settings > Safety.
>
> After "done": continue.

When something you proposed is waiting (e.g. `connections.test` with `mode: "propose"`), report the approval id and the
link, ask the user to approve it (or to have the approver approve it, in a team), and continue with
other work.

**Config goes live by sign + promote.** Definitions you seed land in `dev`; the runtime reads
`prod`. Read `config.promotion_status` and, while `attention` is true, tell the user: "N definitions
are in dev, not live. Open Environments > Go live, click 'Review & sign all proposed (N)', then
'Promote dev -> prod', and approve + execute the promotion in Approvals" (the user when just you,
the approver in a team). You may propose `env.promote`; you never sign (`definition.sign_many` is
human-only; in a team never by the person you act for).

## Step 8 -- Hand-off

Summarise: instance URL + console, org, the agent key name (never the key), what is live, what is
still missing -- and every Open item in `.claude/memory/setup-status.md` with its fix and owner.

Then the organization's own setup (the eight-step Setup rail the console shows): read
`onboarding.get` (where the org is: `session.currentStep`, `progress`). If it is not completed,
follow the `gtmos-onboarding` skill screen by screen (company and motion with `onboarding.suggest`,
data with `onboarding.signal_coverage` and `onboarding.request_access`, definitions, rules and
seats with `roles.list`, the build with `onboarding.engine_readiness`, `onboarding.build.start` and
`onboarding.build.get`, the 90-day plan with `onboarding.plan.set`, the OS brief with
`onboarding.brief`, and what Launch needs with `onboarding.launch.preview`). It never invents a
value and leaves the human-only steps (Launch, brand voice, rules, role profiles) to the user.

Then run `/build-gtm-system` (it defines the workspace profile, research settings and every
engine item, and records each in setup-status.md).
