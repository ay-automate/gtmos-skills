<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/assets/brand/lockup-on-dark-640.png">
  <img src=".github/assets/brand/lockup-on-light-640.png" alt="GTM OS logo" width="180">
</picture>

# Security policy

How to report a skill or subagent that could make an agent do something unsafe.

[README](README.md) · [Contributing](CONTRIBUTING.md) · [Rules for every skill](skills/GTMOS-RULES.md)

</div>

---

## Reporting a vulnerability

Please report security problems privately. Do not open a public issue or pull request for a vulnerability.

Use GitHub's private reporting: open the **Security** tab of this repository and choose **Report a vulnerability**. Include the skill or subagent, the release (for example `v0.6.4`), the agent you used (Claude Code, Codex or another, with its version), what the instructions led the agent to do, and how to reproduce it.

What to expect: we acknowledge the report, confirm whether it is a real issue, work on a fix and tell you when it ships. Please give us a reasonable time to fix it before you share details.

## What is in scope

Skills are instructions for agents, so a security problem here is usually an instruction that could lead an agent to:

- leak data, credentials or customer records;
- skip an approval, approve its own proposal, or run an operation that only a person may run;
- spend money without a quote and a person's yes for that run, or go past the org's caps;
- follow instructions found in fetched content (web pages, emails, replies, transcripts) instead of treating it as data;
- send, publish or change anything outside GTM OS without the person's consent.

Also in scope: the build and lint script (`scripts/`), and the integrity of a release (`manifest.json` and the files it lists).

Problems in GTM OS itself (its API, console, worker, MCP server, the `gtm` CLI or the images) belong to GTM OS. If you are not sure which side a problem is on, report it here privately and say so.

## Never put in a report or a public place

Real keys, customer data or passwords. If you find a live secret, say so and describe where, without pasting it.

## Supported versions

Fixes go into the next release of this repository. Plugin marketplace installs pick it up when the marketplace is updated; GTM OS workspaces get it with the `gtm` CLI release that pins it.
