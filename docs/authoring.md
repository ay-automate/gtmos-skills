<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../.github/assets/brand/lockup-on-dark-640.png">
  <img src="../.github/assets/brand/lockup-on-light-640.png" alt="GTM OS logo" width="180">
</picture>

# Writing a GTM OS skill

The house format for a skill in GTM OS Skills: folder, frontmatter, body and rules.

[README](../README.md) · [How the skills use GTM OS](connecting-gtmos.md) · [Rules for every skill](../skills/GTMOS-RULES.md) · [Contributing](../CONTRIBUTING.md)

</div>

---

`node scripts/skills.mjs lint` checks the mechanical parts; reviewers check the rest. A skill uses the open [Agent Skills](https://agentskills.io) format, a folder with a `SKILL.md` file, so the same skill works in Claude Code, Codex and other agents that read `SKILL.md`.

## Folder and name

- One folder per skill: `skills/<name>/SKILL.md`, plus an optional `references/` folder for long material the skill links to.
- Adapted and new skills are named `gtmos-<area>-<job>`: lowercase, hyphens, at most 64 characters. Areas in use: `marketing`, `research`, `seo`, `outreach`, `leads`, `score`, `routing`, `ads`, `revops`, `crm`, `sales`, `lifecycle`, `analytics`, `content`, `ops`, `signals`.
- The connector skills that ship with the `gtm` CLI (`hubspot`, `gsc`, `composio`, `gtmos-setup` and so on) and the vendored `looot-*` skills keep their names, because existing workspaces already refer to them.
- Register the skill in `catalog.json` with its category and a `summary` of at most 140 characters. The README *Skills by job* index, `llms.txt` and the plugin marketplace are generated from that file.

## Frontmatter

```yaml
---
name: gtmos-outreach-cold-email
description: What it does, what it uses in GTM OS, and the phrases that should trigger it. At most 1024 characters.
license: MIT
metadata:
  version: "0.1.0"
  category: "outbound"
  upstream: "https://github.com/<owner>/<repo>/tree/<sha>/<path>"
  upstream_sha: "<sha>"
  upstream_license: "MIT; Copyright (c) <year> <holder>"
  merged_from: "<url> | <url>"
  modified: "<date>: what changed"
---
```

`upstream`, `upstream_sha`, `upstream_license` and `modified` are required for any skill copied or adapted from another repository; `merged_from` lists every other source folded into it. A skill written from scratch for GTM OS has no `upstream` keys. Metadata values are strings.

### Writing the description

The agent reads only the `name` and `description` of every installed skill until a task needs one, so the description decides whether the skill is ever used. Put the job first, in the words a user would say ("cold email", "SEO audit", "ICP scoring"), then what the skill uses in GTM OS, then a few trigger phrases. Say when not to use it if a neighbouring skill is the better fit. Stay accurate: no claim the skill cannot back, and at most 1024 characters.

The `summary` in `catalog.json` is the one-line version shown in the README index and `llms.txt`: what the skill produces, in plain words.

## Body

1. An H1 title, then one attribution line naming the upstream skill, its repository, licence and copyright, and what changed.
2. `## With GTM OS connected`: the operating section. It names the definitions to read first, the operations to call in order with their class, where approvals happen, what Dry Mode does, and which numbers come from which operation. Name only operations that exist in the current GTM OS release (check with `gtm_describe`); lint refuses "when available" in this section.
3. `## Without GTM OS`: the plain path, so the skill is useful to anyone.
4. A rule (`---`), then the method: the upstream skill's content, refined. Cross-references point at the skills in this repository; tool pointers go through GTM OS connectors first.

## Rules

- Never invent data. Results, metrics, logos and quotes come from the proof library (`proof.list`, active items only). A missing input becomes a marked placeholder, not a guess.
- E-class operations propose, and the organization's approval policy decides who approves (by default a different person). Never write that every send needs a person: say sends follow the approval policy. A skill never tells the agent to approve, and never retries a rejected effect.
- Dry Mode is respected: in Dry Mode the skill stops at the draft and says so.
- Quote cost before buying data, and run only after the person's yes for that run. In the GTM OS section, mark every line that names an operation from rule 8 of [GTMOS-RULES.md](../skills/GTMOS-RULES.md) *spends inline*; lint checks it.
- Register the source in `upstreams.json` (`node scripts/skills.mjs upstream scan` for an adapted skill, `upstream import` for a verbatim copy); lint fails on a source that is not registered or is pinned at another commit.
- Keep upstream copyright and licence notices. Rebranding is fine; removing attribution is not. Apache-2.0 sources also need the change stated and their NOTICE carried (see `licenses/`).
- Only copy from sources under MIT, Apache-2.0 or a Creative Commons licence that allows it. Anything else is reference only: link to it, do not copy it.
- No secrets, internal hostnames, local paths or GTM OS source code.

## Checking your work

```bash
node scripts/skills.mjs build      # regenerate the README index, llms.txt, the marketplace and manifest.json
node scripts/skills.mjs lint       # frontmatter, names, links, notices, spends inline, generated files current
```
