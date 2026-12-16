<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/assets/brand/lockup-on-dark-640.png">
  <img src=".github/assets/brand/lockup-on-light-640.png" alt="GTM OS logo: an orange G with the words go to market os" width="320">
</picture>

# GTM OS Skills

### Agent skills for marketing, SEO and GEO, cold outbound, lead generation, ads, CRM and RevOps

**<!-- skills-count -->107<!-- /skills-count --> skills and <!-- agents-count -->11<!-- /agents-count --> subagents** for Claude Code, Codex and any agent that reads `SKILL.md`.<br>
Free and MIT-licensed. Connected to GTM OS, they run on your real data, and every send follows your approval policy (by default, a person approves it).

[![Skills](https://img.shields.io/badge/skills-107-f26a43?style=flat-square)](#skills-by-job)
[![Subagents](https://img.shields.io/badge/subagents-11-17181b?style=flat-square)](#subagents)
[![License: MIT](https://img.shields.io/badge/license-MIT-f26a43?style=flat-square)](LICENSE)
[![Claude Code plugin](https://img.shields.io/badge/Claude%20Code-plugin-17181b?style=flat-square)](#claude-code-plugin-marketplace)
[![Codex](https://img.shields.io/badge/Codex-.agents%2Fskills-17181b?style=flat-square)](#codex)
[![Works with GTM OS](https://img.shields.io/badge/works%20with-GTM%20OS-f26a43?style=flat-square)](#how-it-works-with-gtm-os)
[![Lint](https://img.shields.io/github/actions/workflow/status/ay-automate/gtmos-skills/ci.yml?branch=main&style=flat-square&label=lint)](https://github.com/ay-automate/gtmos-skills/actions/workflows/ci.yml)

[What's new](#whats-new-in-065) · [Install](#install) · [Skills by job](#skills-by-job) · [Subagents](#subagents) · [How it works](#how-it-works-with-gtm-os) · [FAQ](#faq) · [Docs](#documentation) · [Contributing](#contributing)

If these skills save you time, please star the repo: it helps other GTM and marketing teams find it.<br>
[![Star GTM OS Skills on GitHub](https://img.shields.io/github/stars/ay-automate/gtmos-skills?style=flat-square&color=f26a43&label=star%20on%20GitHub)](https://github.com/ay-automate/gtmos-skills)

</div>

---

**GTM OS Skills is an open-source library of agent skills for go-to-market work.** Each skill is a folder with a `SKILL.md` file that teaches an AI agent one job the way a strong operator does it: an SEO audit that ends in a fix queue, GEO work that tracks how AI answers cite you, a cold email sequence that earns replies, an ICP scoring model, a pipeline review, a forecast. The skills follow the open [Agent Skills](https://agentskills.io) format, so they work in Claude Code, Codex and other agents that read `SKILL.md`. Connected to [GTM OS](https://ay-automate.github.io/gtmos-releases/), the open-source, self-hosted operating system for go-to-market, the same skills run on your accounts, definitions and approval rules.

| | |
|---|---|
| **Methods, not prompts** | Each skill gives the agent a method: when to use it, the inputs to collect, the steps in order, the checks, and what to say when data is missing. |
| **Every claim has a source** | Metrics, proof and customer quotes come from a source you can check. Small samples are called small, and a missing input becomes a marked placeholder, never a guess. |
| **Your approval policy decides what leaves** | With GTM OS connected, sends, publishes, CRM write-backs and budget changes are proposed by the agent and follow the organization's approval policy: by default a person approves them, and an owner or admin can give an engine autonomy to act within caps. |
| **Spend is quoted first** | Paid data and operations that spend are quoted, shown to you and run only after your yes for that exact run, inside your caps. |
| **Open and attributed** | Many skills are adapted from open-source skills published by HubSpot, Salesforce, Semrush, SE Ranking, Instantly, Apollo, Clay, Zapier and Resend, and from community libraries. Every source, commit and licence is in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md). |

## What's new in 0.6.5

Version 0.6.5 is written for GTM OS 0.3.3. Highlights:

- **Who approves, and who runs it.** The skills read the organization's approval policy. By default ("A second person must approve") a different owner or admin approves, then the approver or any other member runs the change, never the person who proposed it or whose agent did. Under "I can approve my own changes" an owner or admin signed in as themselves approves and runs their own changes and their agents' changes. Sends and other outward changes follow that policy. An owner or admin can also seat a person as an Approver: they review each waiting outbound message and approve it, edit its text then approve it, or reject it, and do nothing else (never their own message, never a config change, never the run).
- **Unipile v1 and v2.** The `unipile` skill explains both versions of the Unipile card: v2 takes an API key only, v1 the API key and the DSN. v1 works as before; v2 is supported but not yet verified on a live account. Replace on the card removes the old connection; to keep both while moving, a person adds the second one under another label.
- **Console places that match the console.** Setup names the eight items of the console's Setup rail, and each connector skill says where its provider connects: Integrations > Apps, Agents or Other, or Settings > Connected accounts.
- **Withdrawing a recommendation.** When a recommendation's premise turns out false, an owner or admin withdraws it with a reason, even after it was acted on. Withdrawing cancels nothing: it lists the tasks the approved action created, for a person to cancel. An agent shows the evidence and leaves the decision to a person.
- **A company without a website.** Onboarding asks what the company sells, who it sells to and the problem it solves, and saves the user's own words as the company profile once they agree. The build and the definition cards use it like a website.
- **LinkedIn sends, stated precisely.** Once an owner or admin, signed in as a person, accepts LinkedIn's high risk (accepted directly, not proposed for approval), an agent proposes each LinkedIn message or connection request, and it follows the approval policy (a first message to someone never contacted always waits for a person). An agent never accepts the risk itself: it says where a person does.
- **Email and LinkedIn in one sequence.** A sequence can mix email and LinkedIn steps, each sent on the lane of its channel; a reply on either channel ends it for that person.
- **Dry Mode holds the search reindex.** While Dry Mode is on, a search reindex calls no embedding provider and spends nothing. Once Dry Mode is off, run the reindex again (Settings > Search index > Reindex now) to build the held vectors; until then a new workspace's search is full-text only.
- **The owner password leaves `.env`.** GTM OS keeps it in your OS credential store (or a sealed private file) outside the workspace, and setup tells you to see it yourself, in your own terminal, with `gtm login --instance instance --as owner --reveal`. An older install keeps working and is told how to move it.
- **Paid lookups and signal scans.** Repeating a paid lookup with the same idempotency key returns the first result at no cost; after 30 days the stored answer is removed, and a repeat still costs nothing but returns no data. The same key protects an async lookup and a run approved over budget: one key, one charge. A signal scan can run only the lookups you name (for example only job postings), and an owner or admin can pause the daily scan.
- **Custom fields in sequences, and the Unipile v2 move.** A sequence step can use the contact's and the company's custom fields as merge fields, and LinkedIn seats move from Unipile v1 to v2 through a proposed mapping instead of copying account ids by hand.
- **Envelopes for agents' record edits.** An owner or admin can grant an agent an envelope (Settings > Safety, "Let an agent edit records") that lets it update named fields (research status and custom fields) on existing accounts and contacts, within fixed limits, for up to 7 days. Those edits apply at once, and Approvals names the envelope and who granted it. The envelope never approves a send, and creates, identity fields, consent, owners and deals are outside it: they follow the approval policy as before.
- **Why research found nothing.** Reading a company's or person's research now says why the last run found nothing (no company record in the answer, an empty answer, or why it was skipped), so the agent reports the reason instead of guessing.
- **What is due today.** An agent can tell the person it works for how many sequence drafts, sequence steps and tasks they have due by the end of today, overdue included, and which one is oldest.
- **The headcount lookup brought up to date.** A workspace set up before GTM OS 0.3.2 can check whether its headcount binding is an older shipped version and, if so, propose the current one for a person to approve, sign and promote; a binding changed by hand is never touched.

The full list is in [CHANGELOG.md](CHANGELOG.md).

## Install

### Claude Code plugin marketplace

In a Claude Code session, add the marketplace once, then install every skill and subagent:

```text
/plugin marketplace add ay-automate/gtmos-skills
/plugin install gtmos-all@gtmos-skills
```

On Claude Code 2.1.275 or later one line does both, and you can install one job only:

```text
/plugin install gtmos-all --marketplace ay-automate/gtmos-skills          # everything
/plugin install gtmos-marketing --marketplace ay-automate/gtmos-skills    # marketing
/plugin install gtmos-seo --marketplace ay-automate/gtmos-skills          # SEO and GEO
/plugin install gtmos-outbound --marketplace ay-automate/gtmos-skills     # outbound and lead generation
/plugin install gtmos-ads --marketplace ay-automate/gtmos-skills          # paid ads
/plugin install gtmos-crm --marketplace ay-automate/gtmos-skills          # CRM and RevOps
/plugin install gtmos-analytics --marketplace ay-automate/gtmos-skills    # analytics
/plugin install gtmos-content --marketplace ay-automate/gtmos-skills      # content
/plugin install gtmos-agents --marketplace ay-automate/gtmos-skills       # GTM OS setup, agents and ops
/plugin install gtmos-subagents --marketplace ay-automate/gtmos-skills    # the subagents
```

From a shell, use `claude plugin install <plugin> --marketplace ay-automate/gtmos-skills`, or `claude plugin marketplace add ay-automate/gtmos-skills` then `claude plugin install gtmos-all@gtmos-skills`.

### Codex

Codex reads skills from `.agents/skills` in your repository and from `~/.agents/skills` for your own machine:

```bash
git clone https://github.com/ay-automate/gtmos-skills.git
mkdir -p .agents/skills
cp -r gtmos-skills/skills/* gtmos-skills/THIRD-PARTY-NOTICES.md gtmos-skills/licenses .agents/skills/
```

### With GTM OS: the gtm CLI

`gtm init` installs every skill into `.claude/skills`, `.codex/skills` and `.agents/skills`, and every subagent into `.claude/agents`, `.agents/agents` and `.codex/agents` (as Codex custom agents), from a pinned release of this repository. It checks each file against the release manifest's sha-256 and falls back to the copy bundled with the CLI when you are offline.

```bash
npm install -g @gtmos/cli
gtm init
```

### Manual copy (any agent that reads SKILL.md)

Copy any folder from [`skills/`](skills/) into `.claude/skills/` (one project) or `~/.claude/skills/` (all your projects), and any file from [`agents/`](agents/) into `.claude/agents/`. Keep [`skills/GTMOS-RULES.md`](skills/GTMOS-RULES.md) next to the skills, because they link to it, and keep [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md) and [`licenses/`](licenses/) with any skills you redistribute.

## Skills by job

Every skill below names the job it does and where it came from. Pick a row to jump to its skills, or install just that group with the plugin named on the right.

<!-- skills-index:start -->

| Job | Skills | Start with | Claude Code plugin |
|---|---|---|---|
| [Marketing](#marketing-6) | 6 | [`gtmos-marketing-positioning`](skills/gtmos-marketing-positioning/SKILL.md), [`gtmos-marketing-plan`](skills/gtmos-marketing-plan/SKILL.md), [`gtmos-marketing-launch`](skills/gtmos-marketing-launch/SKILL.md) | `gtmos-marketing` |
| [SEO and GEO](#seo-and-geo-22) | 22 | [`gtmos-seo-engine`](skills/gtmos-seo-engine/SKILL.md), [`gtmos-seo-audit`](skills/gtmos-seo-audit/SKILL.md), [`gtmos-seo-page`](skills/gtmos-seo-page/SKILL.md) | `gtmos-seo` |
| [Outbound and lead generation](#outbound-and-lead-generation-38) | 38 | [`gtmos-outreach-cold-email`](skills/gtmos-outreach-cold-email/SKILL.md), [`gtmos-leads-prospecting`](skills/gtmos-leads-prospecting/SKILL.md), [`gtmos-leads-inbound-triage`](skills/gtmos-leads-inbound-triage/SKILL.md) | `gtmos-outbound` |
| [Paid ads](#paid-ads-4) | 4 | [`gtmos-ads-campaigns`](skills/gtmos-ads-campaigns/SKILL.md), [`gtmos-ads-creative`](skills/gtmos-ads-creative/SKILL.md), [`ads`](skills/ads/SKILL.md) | `gtmos-ads` |
| [CRM and RevOps](#crm-and-revops-17) | 17 | [`gtmos-revops-lifecycle`](skills/gtmos-revops-lifecycle/SKILL.md), [`gtmos-crm-data-quality`](skills/gtmos-crm-data-quality/SKILL.md), [`gtmos-crm-pipeline-review`](skills/gtmos-crm-pipeline-review/SKILL.md) | `gtmos-crm` |
| [Analytics](#analytics-5) | 5 | [`gtmos-analytics-tracking`](skills/gtmos-analytics-tracking/SKILL.md), [`gtmos-analytics-attribution`](skills/gtmos-analytics-attribution/SKILL.md), [`gtmos-analytics-experiments`](skills/gtmos-analytics-experiments/SKILL.md) | `gtmos-analytics` |
| [Content](#content-5) | 5 | [`gtmos-content-strategy`](skills/gtmos-content-strategy/SKILL.md), [`gtmos-content-copywriting`](skills/gtmos-content-copywriting/SKILL.md), [`gtmos-content-social`](skills/gtmos-content-social/SKILL.md) | `gtmos-content` |
| [Agents and ops](#agents-and-ops-10) | 10 | [`gtmos-ops-marketing-loops`](skills/gtmos-ops-marketing-loops/SKILL.md), [`gtmos-setup`](skills/gtmos-setup/SKILL.md), [`gtmos-onboarding`](skills/gtmos-onboarding/SKILL.md) | `gtmos-agents` |
| [Subagents](#subagents-11) | 11 | [`gtm-operator`](agents/gtm-operator.md), [`revops-analyst`](agents/revops-analyst.md), [`deal-reviewer`](agents/deal-reviewer.md) | `gtmos-subagents` |

`gtmos-all` installs every skill and subagent at once.

### Marketing (6)

Positioning, marketing plans, product launches, lead magnets, conversion rate optimization (CRO) and customer research.

| Skill | What it does | Source |
|---|---|---|
| [`gtmos-marketing-positioning`](skills/gtmos-marketing-positioning/SKILL.md) | Positioning and the product marketing context every other skill reads; drafts brand voice, personas and segments. | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) |
| [`gtmos-marketing-plan`](skills/gtmos-marketing-plan/SKILL.md) | A full marketing or GTM plan grounded in the org's definitions and real KPIs. | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) |
| [`gtmos-marketing-launch`](skills/gtmos-marketing-launch/SKILL.md) | Plan a product or feature launch across channels, with approval-gated sends. | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) |
| [`gtmos-marketing-lead-magnets`](skills/gtmos-marketing-lead-magnets/SKILL.md) | Design lead magnets and wire their capture into tracking, forms and signals. | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) |
| [`gtmos-marketing-cro`](skills/gtmos-marketing-cro/SKILL.md) | Raise conversion on pages and forms, measured with site tracking. | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) |
| [`gtmos-research-customer`](skills/gtmos-research-customer/SKILL.md) | Customer research from calls, replies and deal notes, kept as the customer's own words. | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) |

### SEO and GEO (22)

Technical SEO audits, keyword research and clusters, content briefs, schema, backlinks, Search Console and GEO: AI search visibility in ChatGPT, Perplexity, Gemini and Google AI Overviews, run on the SEO and GEO engine.

| Skill | What it does | Source |
|---|---|---|
| [`gtmos-seo-engine`](skills/gtmos-seo-engine/SKILL.md) | Start here for SEO and GEO: engine readiness, Search Console, and which SEO skill fits the job. | [AgriciDaniel/claude-seo](https://github.com/AgriciDaniel/claude-seo) |
| [`gtmos-seo-audit`](skills/gtmos-seo-audit/SKILL.md) | Full-site technical and on-page SEO audit with a scored, prioritized fix queue. | [AgriciDaniel/claude-seo](https://github.com/AgriciDaniel/claude-seo), [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills), [semrush/skills](https://github.com/semrush/skills) |
| [`gtmos-seo-page`](skills/gtmos-seo-page/SKILL.md) | Audit one page: on-page SEO, content quality, E-E-A-T and AI citation readiness. | [AgriciDaniel/claude-seo](https://github.com/AgriciDaniel/claude-seo) |
| [`gtmos-seo-geo`](skills/gtmos-seo-geo/SKILL.md) | GEO: get cited in ChatGPT, Perplexity, Gemini and AI Overviews, tracked with prompts and share of voice. | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills), [AgriciDaniel/claude-seo](https://github.com/AgriciDaniel/claude-seo), [seranking/seo-skills](https://github.com/seranking/seo-skills) |
| [`gtmos-seo-keyword-research`](skills/gtmos-seo-keyword-research/SKILL.md) | Keyword research and opportunity sizing from real keyword data and Search Console. | [semrush/skills](https://github.com/semrush/skills) |
| [`gtmos-seo-keyword-clusters`](skills/gtmos-seo-keyword-clusters/SKILL.md) | Cluster keywords by SERP overlap into hub-and-spoke topics with internal links. | [AgriciDaniel/claude-seo](https://github.com/AgriciDaniel/claude-seo), [seranking/seo-skills](https://github.com/seranking/seo-skills) |
| [`gtmos-seo-content-brief`](skills/gtmos-seo-content-brief/SKILL.md) | Competitive content briefs for new and existing pages. | [AgriciDaniel/claude-seo](https://github.com/AgriciDaniel/claude-seo), [semrush/skills](https://github.com/semrush/skills) |
| [`gtmos-seo-schema`](skills/gtmos-seo-schema/SKILL.md) | Detect, validate and generate Schema.org JSON-LD. | [AgriciDaniel/claude-seo](https://github.com/AgriciDaniel/claude-seo), [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills), [semrush/skills](https://github.com/semrush/skills) |
| [`gtmos-seo-programmatic`](skills/gtmos-seo-programmatic/SKILL.md) | Programmatic SEO pages at scale without thin content or index bloat. | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills), [AgriciDaniel/claude-seo](https://github.com/AgriciDaniel/claude-seo) |
| [`gtmos-seo-competitor-pages`](skills/gtmos-seo-competitor-pages/SKILL.md) | Comparison and alternative pages with sourced competitor claims and approved proof. | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills), [AgriciDaniel/claude-seo](https://github.com/AgriciDaniel/claude-seo) |
| [`gtmos-seo-backlinks`](skills/gtmos-seo-backlinks/SKILL.md) | Backlink profile audit, gaps and link building that lifts rankings and AI citations. | [AgriciDaniel/claude-seo](https://github.com/AgriciDaniel/claude-seo), [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills), [semrush/skills](https://github.com/semrush/skills) |
| [`gtmos-seo-drift`](skills/gtmos-seo-drift/SKILL.md) | Baseline SEO-critical elements and catch regressions before rankings drop. | [AgriciDaniel/claude-seo](https://github.com/AgriciDaniel/claude-seo) |
| [`gtmos-seo-search-console`](skills/gtmos-seo-search-console/SKILL.md) | Search Console, indexation and Core Web Vitals data for SEO decisions. | [AgriciDaniel/claude-seo](https://github.com/AgriciDaniel/claude-seo) |
| [`gtmos-seo-site-architecture`](skills/gtmos-seo-site-architecture/SKILL.md) | Site structure, URL hierarchy, sitemaps and internal linking. | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills), [AgriciDaniel/claude-seo](https://github.com/AgriciDaniel/claude-seo), [semrush/skills](https://github.com/semrush/skills) |
| [`gtmos-seo-plan`](skills/gtmos-seo-plan/SKILL.md) | An SEO strategy and roadmap from competitive analysis and the content calendar. | [AgriciDaniel/claude-seo](https://github.com/AgriciDaniel/claude-seo) |
| [`gtmos-seo-competitor-serp-watch`](skills/gtmos-seo-competitor-serp-watch/SKILL.md) | Track your and competitors' positions in Google and AI answers for buying keywords, with changes. | [loootai/gtm-skills](https://github.com/loootai/gtm-skills) |
| [`gsc`](skills/gsc/SKILL.md) | Google Search Console in GTM OS (required for the SEO and GEO engine). | GTM OS |
| [`looot-google-serp`](skills/looot-google-serp/SKILL.md) | Read a Google results page. | [loootai/looot-skills](https://github.com/loootai/looot-skills) (verbatim) |
| [`looot-domain-keywords`](skills/looot-domain-keywords/SKILL.md) | The keywords a domain ranks for. | [loootai/looot-skills](https://github.com/loootai/looot-skills) (verbatim) |
| [`looot-keyword-volume`](skills/looot-keyword-volume/SKILL.md) | Search volume for keywords. | [loootai/looot-skills](https://github.com/loootai/looot-skills) (verbatim) |
| [`looot-backlink-checker`](skills/looot-backlink-checker/SKILL.md) | Check a domain's backlinks. | [loootai/looot-skills](https://github.com/loootai/looot-skills) (verbatim) |
| [`looot-ai-search-visibility`](skills/looot-ai-search-visibility/SKILL.md) | How a brand shows up in AI answers. | [loootai/looot-skills](https://github.com/loootai/looot-skills) (verbatim) |

### Outbound and lead generation (38)

Cold email and multichannel outreach, sequences, LinkedIn, prospecting and lead lists, buying signals, inbound lead triage, ICP scoring, lead routing, account research and the data layer.

| Skill | What it does | Source |
|---|---|---|
| [`gtmos-outreach-cold-email`](skills/gtmos-outreach-cold-email/SKILL.md) | Cold email and multichannel outbound drafted on the Outreach engine; every send follows the approval policy. | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills), [Instantly-ai/instantly-skills](https://github.com/Instantly-ai/instantly-skills) |
| [`gtmos-leads-prospecting`](skills/gtmos-leads-prospecting/SKILL.md) | Build and qualify prospect lists with quoted, verified data and ICP scoring. | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills), [apolloio/apollo-mcp-plugin](https://github.com/apolloio/apollo-mcp-plugin) |
| [`gtmos-leads-inbound-triage`](skills/gtmos-leads-inbound-triage/SKILL.md) | Score, route and answer inbound leads inside the SLA. | [salesforce/salesforce-skills](https://github.com/salesforce/salesforce-skills), [loootai/gtm-skills](https://github.com/loootai/gtm-skills) |
| [`gtmos-score-icp`](skills/gtmos-score-icp/SKILL.md) | Define the ICP and account tiers as a signed scoring model, explained per account. | [clay-run/clay-skill-creator](https://github.com/clay-run/clay-skill-creator) |
| [`gtmos-routing-lead-ownership`](skills/gtmos-routing-lead-ownership/SKILL.md) | Find the right owner for every lead and audit that no lead is left behind. | [zapier/gtm-cheat-codes](https://github.com/zapier/gtm-cheat-codes), [HubSpot/agent-cli-skills](https://github.com/HubSpot/agent-cli-skills) |
| [`gtmos-research-account`](skills/gtmos-research-account/SKILL.md) | A one-page account brief where every fact has a source. | [clay-run/clay-skill-creator](https://github.com/clay-run/clay-skill-creator), [loootai/gtm-skills](https://github.com/loootai/gtm-skills) |
| [`gtmos-leads-buying-committee`](skills/gtmos-leads-buying-committee/SKILL.md) | Map the buying committee per account, find who is missing, and fill the gaps with verified contacts. | [loootai/gtm-skills](https://github.com/loootai/gtm-skills) |
| [`gtmos-leads-icp-lookalikes`](skills/gtmos-leads-icp-lookalikes/SKILL.md) | Build a ranked target account list from your best customers, scored by the org's own ICP model. | [loootai/gtm-skills](https://github.com/loootai/gtm-skills) |
| [`gtmos-leads-tech-stack`](skills/gtmos-leads-tech-stack/SKILL.md) | Segment accounts by the tools they run: displace, expand or disqualify, with 'not detected' kept honest. | [loootai/gtm-skills](https://github.com/loootai/gtm-skills) |
| [`gtmos-signals-hiring`](skills/gtmos-signals-hiring/SKILL.md) | Find accounts hiring for the roles that predict a purchase, recorded as signals with their evidence. | [loootai/gtm-skills](https://github.com/loootai/gtm-skills) |
| [`gtmos-signals-funding`](skills/gtmos-signals-funding/SKILL.md) | Find recently funded companies in a segment, or rounds on your list, each with its source. | [loootai/gtm-skills](https://github.com/loootai/gtm-skills) |
| [`gtmos-signals-job-changes`](skills/gtmos-signals-job-changes/SKILL.md) | Find past champions and customers who changed jobs, with a verified email at the new company. | [loootai/gtm-skills](https://github.com/loootai/gtm-skills) |
| [`gtmos-signals-account-digest`](skills/gtmos-signals-account-digest/SKILL.md) | A weekly digest of what changed at target accounts: news, hiring and page changes, only what is new. | [loootai/gtm-skills](https://github.com/loootai/gtm-skills) |
| [`gtmos-outreach-first-lines`](skills/gtmos-outreach-first-lines/SKILL.md) | One opener per lead that cites a real, recent, sourced fact, or no line at all. | [loootai/gtm-skills](https://github.com/loootai/gtm-skills) |
| [`gtmos-outreach-sequences`](skills/gtmos-outreach-sequences/SKILL.md) | Design multi-step sequences as a signed step plan: steps, waits, send windows, A/B variants, exits, measured per step. | [Instantly-ai/instantly-skills](https://github.com/Instantly-ai/instantly-skills) |
| [`gtmos-outreach-linkedin`](skills/gtmos-outreach-linkedin/SKILL.md) | LinkedIn connection notes, first messages and follow-ups on the org's LinkedIn seats, every send following the approval policy. | [Jakeschincariol/linkedin-agent-skill](https://github.com/Jakeschincariol/linkedin-agent-skill) |
| [`gmail`](skills/gmail/SKILL.md) | Gmail sending and reply ingestion in GTM OS. | GTM OS |
| [`resend`](skills/resend/SKILL.md) | Resend as a GTM OS sender. | GTM OS |
| [`unipile`](skills/unipile/SKILL.md) | Messaging add-on (Unipile): LinkedIn invites and messages today, more channels planned; sends follow the approval policy. | GTM OS |
| [`cal-com`](skills/cal-com/SKILL.md) | Cal.com booking in GTM OS. | GTM OS |
| [`webform`](skills/webform/SKILL.md) | Inbound web forms into GTM OS. | GTM OS |
| [`gtmos-looot`](skills/gtmos-looot/SKILL.md) | Read first for any looot work in GTM OS: the governed data-acquisition layer. | GTM OS |
| [`looot-resources`](skills/looot-resources/SKILL.md) | Where the rest of looot lives: docs, SDKs, MCP installs and recipes. | GTM OS |
| [`looot`](skills/looot/SKILL.md) | looot base skill: one sign-in to 2,500+ data endpoints, priced before every run. | [loootai/looot-skills](https://github.com/loootai/looot-skills) (verbatim) |
| [`looot-enrich-a-company`](skills/looot-enrich-a-company/SKILL.md) | Enrich a company from its domain. | [loootai/looot-skills](https://github.com/loootai/looot-skills) (verbatim) |
| [`looot-enrich-a-person`](skills/looot-enrich-a-person/SKILL.md) | Enrich a person from name and company. | [loootai/looot-skills](https://github.com/loootai/looot-skills) (verbatim) |
| [`looot-find-professional-emails`](skills/looot-find-professional-emails/SKILL.md) | Find a work email. | [loootai/looot-skills](https://github.com/loootai/looot-skills) (verbatim) |
| [`looot-email-verification`](skills/looot-email-verification/SKILL.md) | Verify an email before sending. | [loootai/looot-skills](https://github.com/loootai/looot-skills) (verbatim) |
| [`looot-company-email-format`](skills/looot-company-email-format/SKILL.md) | Find a company's email format. | [loootai/looot-skills](https://github.com/loootai/looot-skills) (verbatim) |
| [`looot-find-phone-numbers`](skills/looot-find-phone-numbers/SKILL.md) | Find a direct dial or mobile number. | [loootai/looot-skills](https://github.com/loootai/looot-skills) (verbatim) |
| [`looot-company-list-builder`](skills/looot-company-list-builder/SKILL.md) | Build a company list from filters. | [loootai/looot-skills](https://github.com/loootai/looot-skills) (verbatim) |
| [`looot-local-business-search`](skills/looot-local-business-search/SKILL.md) | Search local businesses. | [loootai/looot-skills](https://github.com/loootai/looot-skills) (verbatim) |
| [`looot-job-postings`](skills/looot-job-postings/SKILL.md) | Pull job postings as hiring signals. | [loootai/looot-skills](https://github.com/loootai/looot-skills) (verbatim) |
| [`looot-reddit-search`](skills/looot-reddit-search/SKILL.md) | Search Reddit posts and comments. | [loootai/looot-skills](https://github.com/loootai/looot-skills) (verbatim) |
| [`looot-tiktok-search`](skills/looot-tiktok-search/SKILL.md) | Search TikTok content. | [loootai/looot-skills](https://github.com/loootai/looot-skills) (verbatim) |
| [`looot-youtube-transcript`](skills/looot-youtube-transcript/SKILL.md) | Get a YouTube video's transcript. | [loootai/looot-skills](https://github.com/loootai/looot-skills) (verbatim) |
| [`looot-google-maps-reviews`](skills/looot-google-maps-reviews/SKILL.md) | Read Google Maps reviews. | [loootai/looot-skills](https://github.com/loootai/looot-skills) (verbatim) |
| [`looot-amazon-product`](skills/looot-amazon-product/SKILL.md) | Read an Amazon product page. | [loootai/looot-skills](https://github.com/loootai/looot-skills) (verbatim) |

### Paid ads (4)

Google, Meta and LinkedIn campaigns, pacing against unit economics and ad creative, with spend changes proposed under the approval policy.

| Skill | What it does | Source |
|---|---|---|
| [`gtmos-ads-campaigns`](skills/gtmos-ads-campaigns/SKILL.md) | Plan, audit and pace Google, Meta and LinkedIn campaigns against real unit economics. | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) |
| [`gtmos-ads-creative`](skills/gtmos-ads-creative/SKILL.md) | Ad creative at scale: hooks, variants and tests, with claims checked against approved proof. | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) |
| [`ads`](skills/ads/SKILL.md) | Google Ads and Meta Ads connectors in GTM OS. | GTM OS |
| [`looot-meta-ads-library`](skills/looot-meta-ads-library/SKILL.md) | Read the Meta Ads Library for competitor ads. | [loootai/looot-skills](https://github.com/loootai/looot-skills) (verbatim) |

### CRM and RevOps (17)

Lifecycle stages, CRM data quality, pipeline review, sales forecasts, call prep, follow-up, enablement, win-loss, battle cards, renewals, churn and lifecycle email.

| Skill | What it does | Source |
|---|---|---|
| [`gtmos-revops-lifecycle`](skills/gtmos-revops-lifecycle/SKILL.md) | Lead lifecycle, stages, handoffs and the RevOps model behind them. | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) |
| [`gtmos-crm-data-quality`](skills/gtmos-crm-data-quality/SKILL.md) | Find duplicates and bad data, normalize, and propose reversible merges. | [HubSpot/agent-cli-skills](https://github.com/HubSpot/agent-cli-skills) |
| [`gtmos-crm-pipeline-review`](skills/gtmos-crm-pipeline-review/SKILL.md) | Pipeline review: stuck deals, missing next steps, slipped dates and single-threaded deals. | [HubSpot/hubspot-mcp-plugins](https://github.com/HubSpot/hubspot-mcp-plugins), [salesforce/salesforce-skills](https://github.com/salesforce/salesforce-skills) |
| [`gtmos-crm-forecast`](skills/gtmos-crm-forecast/SKILL.md) | A forecast built from real deal data, with every number traced to its source. | [salesforce/salesforce-skills](https://github.com/salesforce/salesforce-skills) |
| [`gtmos-sales-call-prep`](skills/gtmos-sales-call-prep/SKILL.md) | Brief a rep before a meeting from the account's history, signals and committee. | [HubSpot/hubspot-mcp-plugins](https://github.com/HubSpot/hubspot-mcp-plugins) |
| [`gtmos-sales-follow-up`](skills/gtmos-sales-follow-up/SKILL.md) | After a call: next steps, a follow-up draft and proposed CRM updates. | [HubSpot/hubspot-mcp-plugins](https://github.com/HubSpot/hubspot-mcp-plugins) |
| [`gtmos-sales-enablement`](skills/gtmos-sales-enablement/SKILL.md) | Decks, one-pagers, demo scripts and objection handling built on approved proof. | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills), [salesforce/salesforce-skills](https://github.com/salesforce/salesforce-skills) |
| [`gtmos-sales-win-loss`](skills/gtmos-sales-win-loss/SKILL.md) | Win-loss review from closed deals, calls and replies, honest about sample size. | [salesforce/salesforce-skills](https://github.com/salesforce/salesforce-skills) |
| [`gtmos-research-competitor`](skills/gtmos-research-competitor/SKILL.md) | Competitor profiles and battle cards where every claim has a source and a date. | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) |
| [`gtmos-lifecycle-renewal-radar`](skills/gtmos-lifecycle-renewal-radar/SKILL.md) | Renewal runway, account health and save or expand plays. | [HubSpot/hubspot-mcp-plugins](https://github.com/HubSpot/hubspot-mcp-plugins) |
| [`gtmos-lifecycle-churn`](skills/gtmos-lifecycle-churn/SKILL.md) | Reduce churn with cancel flows, save offers and health signals. | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) |
| [`gtmos-lifecycle-email`](skills/gtmos-lifecycle-email/SKILL.md) | Lifecycle and nurture email sequences on an approved sending lane. | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills), [resend/resend-skills](https://github.com/resend/resend-skills) |
| [`gtmos-crm-email-hygiene`](skills/gtmos-crm-email-hygiene/SKILL.md) | Clean an email list before sending: dedupe, syntax, verification, split into send, review and drop. | [loootai/gtm-skills](https://github.com/loootai/gtm-skills) |
| [`gtmos-source-mapping`](skills/gtmos-source-mapping/SKILL.md) | Map any connected app's records into the GTM OS ontology. | GTM OS |
| [`hubspot`](skills/hubspot/SKILL.md) | HubSpot through the GTM OS connector. | GTM OS |
| [`salesforce`](skills/salesforce/SKILL.md) | Salesforce through the GTM OS connector. | GTM OS |
| [`google-calendar`](skills/google-calendar/SKILL.md) | Google Calendar meetings in GTM OS. | GTM OS |

### Analytics (5)

Tracking and UTMs, marketing attribution, A/B tests and growth experiments, and GTM reports where every number names its source.

| Skill | What it does | Source |
|---|---|---|
| [`gtmos-analytics-tracking`](skills/gtmos-analytics-tracking/SKILL.md) | Site tracking, events, UTMs and conversions that reach the ad platforms. | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) |
| [`gtmos-analytics-attribution`](skills/gtmos-analytics-attribution/SKILL.md) | Attribution models and reconciling conflicting numbers, without pretending a model is causal. | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) |
| [`gtmos-analytics-experiments`](skills/gtmos-analytics-experiments/SKILL.md) | Design A/B tests and growth experiments with sample sizes that hold up. | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) |
| [`gtmos-analytics-gtm-report`](skills/gtmos-analytics-gtm-report/SKILL.md) | Weekly GTM and pipeline reports where every figure names the operation behind it. | [HubSpot/agent-cli-skills](https://github.com/HubSpot/agent-cli-skills), [zapier/gtm-cheat-codes](https://github.com/zapier/gtm-cheat-codes) |
| [`ga4`](skills/ga4/SKILL.md) | Google Analytics 4 in GTM OS. | GTM OS |

### Content (5)

Content strategy, copywriting, social media, the brand voice and the claims gate that checks copy against approved proof.

| Skill | What it does | Source |
|---|---|---|
| [`gtmos-content-strategy`](skills/gtmos-content-strategy/SKILL.md) | Decide what content to make and why, from search data and customer language. | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) |
| [`gtmos-content-copywriting`](skills/gtmos-content-copywriting/SKILL.md) | Write and edit marketing copy in the brand voice, with claims backed by proof. | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) |
| [`gtmos-content-social`](skills/gtmos-content-social/SKILL.md) | LinkedIn and social content, scheduling and engagement triage. | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) |
| [`gtmos-content-brand-voice`](skills/gtmos-content-brand-voice/SKILL.md) | Codify the brand voice as a signed definition and check copy against it. | [zapier/gtm-cheat-codes](https://github.com/zapier/gtm-cheat-codes) |
| [`gtmos-content-claims-gate`](skills/gtmos-content-claims-gate/SKILL.md) | Check every claim in a piece of copy against the proof library: keep, rewrite or cut, and say what proof would restore it. | [gooseworks-ai/goose-skills](https://github.com/gooseworks-ai/goose-skills) |

### Agents and ops (10)

GTM OS setup and onboarding, the engine catalog, plays and recurring loops, MCP servers and the connectors agents run on.

| Skill | What it does | Source |
|---|---|---|
| [`gtmos-ops-marketing-loops`](skills/gtmos-ops-marketing-loops/SKILL.md) | Turn recurring GTM work into plays and agent triggers that propose under the approval policy. | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) |
| [`gtmos-setup`](skills/gtmos-setup/SKILL.md) | Install, connect and configure GTM OS from an empty folder. | GTM OS |
| [`gtmos-onboarding`](skills/gtmos-onboarding/SKILL.md) | Guide one organization through the GTM OS setup wizard over MCP. | GTM OS |
| [`gtmos-engine-catalog`](skills/gtmos-engine-catalog/SKILL.md) | The GTM OS engines, what each reads and how to verify it live. | GTM OS |
| [`composio`](skills/composio/SKILL.md) | Composio in GTM OS: connected apps, CRM of record, data sources and outbound rails. | GTM OS |
| [`gtmos-mcp`](skills/gtmos-mcp/SKILL.md) | Use any MCP server's tools as GTM OS capability backends. | GTM OS |
| [`nango`](skills/nango/SKILL.md) | Nango-backed connections in GTM OS. | GTM OS |
| [`model-providers`](skills/model-providers/SKILL.md) | Anthropic, OpenAI and Gemini as GTM OS model providers. | GTM OS |
| [`output-docgen`](skills/output-docgen/SKILL.md) | Generate DOCX and PDF documents through GTM OS. | GTM OS |
| [`slack`](skills/slack/SKILL.md) | Slack in GTM OS: workspace connection, channels, people matching and approvals. | GTM OS |

### Subagents (11)

Claude Code subagents (also installed as Codex custom agents) that each run one GTM role on GTM OS. They propose and never approve, quote before they spend, and name the steps only a person may take.

| Agent | What it does | Area | Source |
|---|---|---|---|
| [`gtm-operator`](agents/gtm-operator.md) | Chief of staff for the GTM: engine KPIs, the approval queue, spend against caps and agent health in one brief. Observes and suggests (A1). | Agents and ops | [anthropics/claude-cookbooks](https://github.com/anthropics/claude-cookbooks) |
| [`revops-analyst`](agents/revops-analyst.md) | Revenue, pipeline, funnel and attribution answers from the org's own operations; drafts metric definitions for a person to sign. | Analytics | [wshobson/agents](https://github.com/wshobson/agents), [VoltAgent/awesome-claude-code-subagents](https://github.com/VoltAgent/awesome-claude-code-subagents) |
| [`deal-reviewer`](agents/deal-reviewer.md) | Deal-by-deal risk review with evidence per flag, buying-committee coverage, and a suggested next step on every deal that needs one. | CRM and RevOps | [HubSpot/hubspot-mcp-plugins](https://github.com/HubSpot/hubspot-mcp-plugins), [HubSpot/agent-cli-skills](https://github.com/HubSpot/agent-cli-skills), [VoltAgent/awesome-claude-code-subagents](https://github.com/VoltAgent/awesome-claude-code-subagents) |
| [`sales-researcher`](agents/sales-researcher.md) | Parallel account and contact research from everything the org already knows, one structured block with a source on every line. | Outbound and lead generation | [HubSpot/hubspot-mcp-plugins](https://github.com/HubSpot/hubspot-mcp-plugins), [anthropics/claude-cookbooks](https://github.com/anthropics/claude-cookbooks) |
| [`content-strategist`](agents/content-strategist.md) | Topic clusters, keyword targets, briefs and a calendar from the org's search data, ICP, brand voice and proof library. | Content | [wshobson/agents](https://github.com/wshobson/agents) |
| [`seo-refresher`](agents/seo-refresher.md) | Keeps existing pages working: refresh calendar, decay, cannibalization and meta fixes, proposed for approval. | SEO and GEO | [wshobson/agents](https://github.com/wshobson/agents) |
| [`customer-success-manager`](agents/customer-success-manager.md) | Customer health from evidence, renewals by tier, at-risk accounts and expansion, with tasks and drafts for the account owner. | CRM and RevOps | [VoltAgent/awesome-claude-code-subagents](https://github.com/VoltAgent/awesome-claude-code-subagents), [HubSpot/hubspot-mcp-plugins](https://github.com/HubSpot/hubspot-mcp-plugins) |
| [`competitive-analyst`](agents/competitive-analyst.md) | Competitors ranked by how often they appear in the org's deals and calls, and battle cards with a source and date on every claim. | Marketing | [VoltAgent/awesome-claude-code-subagents](https://github.com/VoltAgent/awesome-claude-code-subagents) |
| [`ads-analyst`](agents/ads-analyst.md) | Paid campaigns read against real revenue and CAC targets, pacing explained, and budget changes proposed under the approval policy. | Paid ads | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) |
| [`data-steward`](agents/data-steward.md) | Measures and fixes CRM data quality: validate, normalise, backfill, preview every merge and propose it for approval. | CRM and RevOps | [HubSpot/agent-cli-skills](https://github.com/HubSpot/agent-cli-skills) |
| [`eval-reviewer`](agents/eval-reviewer.md) | Reviews agent and mission runs against fixed safety and quality checks and reports passes, failures and regressions. Read only. | Agents and ops | [anthropics/claude-cookbooks](https://github.com/anthropics/claude-cookbooks) |

<!-- skills-index:end -->

## Subagents

The <!-- agents-count -->11<!-- /agents-count --> subagents in [`agents/`](agents/) each take on one GTM role: GTM operator, RevOps analyst, deal reviewer, sales researcher, content strategist, SEO refresher, customer success manager, competitive analyst, ads analyst, data steward and eval reviewer. Each is a Claude Code subagent file (name, description, tools, model) adapted from licence-checked sources ([wshobson/agents](https://github.com/wshobson/agents), [VoltAgent/awesome-claude-code-subagents](https://github.com/VoltAgent/awesome-claude-code-subagents), HubSpot's plugins and skills, [anthropics/claude-cookbooks](https://github.com/anthropics/claude-cookbooks) and [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills)), with the upstream text kept as excerpts and the source pinned in [upstreams.json](upstreams.json). `gtm init` also writes each one as a Codex custom agent.

With GTM OS connected, a subagent works only through the GTM OS MCP tools, reads the shared [rules](skills/GTMOS-RULES.md), proposes every effect under the approval policy, quotes before anything that spends, and names the operations only a person may run. Without GTM OS it follows the plain method in its last section. They are listed with the skills in [Skills by job](#skills-by-job).

## How it works with GTM OS

On their own, the skills are a playbook your agent follows with the tools you give it. Connected to GTM OS, they become a working system. GTM OS is open-source (AGPL-3.0) and self-hosted: one typed record of your accounts, contacts, deals and signals, engines that act on it (signals, qualification, outreach, performance ads, SEO and GEO, data quality and enrichment), and one governed path for every change.

```
  You ──▶ Claude Code / Codex ──loads──▶ a GTM OS skill (the method + the shared rules)
                                   │
                                   ▼
                 GTM OS over MCP: gtm_describe · gtm_query · gtm_act
                                   │
            reads (Q) ◀────────────┼────────────▶ proposes an effect (E)
                                   │                      │
                                   ▼                      ▼
                     your data, definitions       a person approves in Approvals
                     and engine results           ──▶ executed and audited
```

Every adapted skill has two operating sections. *With GTM OS connected* names the definitions to read first (ICP and scoring model, personas, brand voice, money settings, sending lanes), the operations to call in order with their class, and where a person approves. *Without GTM OS* gives a plain path that works with whatever tools you have. [docs/connecting-gtmos.md](docs/connecting-gtmos.md) lists the operations per area.

The guardrails every skill follows when GTM OS is connected ([full rules](skills/GTMOS-RULES.md)):

- **Agents propose; the approval policy decides.** A send, a publish, a campaign or budget change, a CRM write-back or a merge is proposed by the agent and follows the organization's approval policy: by default a person approves it, and an owner or admin can give an engine autonomy to act within caps. An agent never retries a rejected proposal unchanged. A sole owner can let one agent approve some work in solo mode, inside limits the owner sets.
- **Dry Mode holds.** New organizations start with Dry Mode on. Every outward path then ends at a draft or a proposal, and the skill says so.
- **Spend is real.** Paid data is quoted first (`capability.quote`), the price is shown, and the run starts only after a person says yes to that run, inside the org's caps.
- **Numbers name their source.** Every figure names the operation that produced it. Proof, logos and customer quotes come only from the proof library.
- **Human-only stays human.** Signing definitions, setting guardrails and autonomy, connecting a model provider and reviewing signals are a person's: those operations refuse agent keys, except the reviewed definition kinds a sole owner lets one agent sign in solo mode. An agent may turn Dry Mode on or set an engine dry; going live again is a person's decision.

GTM OS links: [documentation](https://ay-automate.github.io/gtmos-releases/) · [releases](https://github.com/ay-automate/gtmos-releases/releases) · [`@gtmos/cli` on npm](https://www.npmjs.com/package/@gtmos/cli)

## FAQ

### What are Claude Code skills?

A Claude Code skill is a folder with a `SKILL.md` file: a name, a description that tells Claude when to use it, and the instructions. Claude loads a skill when a task matches its description, or when you call it by name. Skills follow the open [Agent Skills](https://agentskills.io) format, so the same folder also works in Codex and other agents. GTM OS Skills is a set of <!-- skills-count -->107<!-- /skills-count --> of them for go-to-market work.

### How do I install marketing skills in Claude Code?

Run `/plugin install gtmos-marketing --marketplace ay-automate/gtmos-skills` for the marketing skills only, or `gtmos-all` for every skill and subagent. On a Claude Code older than 2.1.275, run `/plugin marketplace add ay-automate/gtmos-skills` first, then `/plugin install gtmos-marketing@gtmos-skills`. See [Install](#install) for Codex, the `gtm` CLI and a manual copy.

### Do these skills work with Codex?

Yes. Copy the folders in `skills/` into `.agents/skills/` in your repository (or `~/.agents/skills/` for every project), or run `gtm init`, which also writes the subagents as Codex custom agents in `.codex/agents/`.

### Do I need GTM OS to use the skills?

No. Every skill works on its own and has a *Without GTM OS* path. GTM OS adds your real data, your signed definitions, approvals and an audit log.

### Can an AI agent send emails on its own?

Not by default. A send is a customer-facing effect: the agent drafts and proposes it, and it follows your approval policy: by default a person approves it before anything goes out, unless an owner or admin has given that engine autonomy to act within caps. A first message to someone never contacted before always waits for a person, whatever the policy. New organizations start with Dry Mode on, so outward actions stop at a draft until an owner or admin turns it off and sets each engine live. Without GTM OS, the skills work through the tools you give your agent, so the approval step is whatever those tools enforce.

### What is GEO (generative engine optimization)?

GEO is the work of getting your pages cited in AI answers from ChatGPT, Perplexity, Gemini and Google AI Overviews. [`gtmos-seo-geo`](skills/gtmos-seo-geo/SKILL.md) tracks the prompts your buyers ask and your share of voice in the answers, and [`looot-ai-search-visibility`](skills/looot-ai-search-visibility/SKILL.md) checks how a brand shows up. No skill promises a citation.

### Is it free?

Yes. The skills are MIT-licensed: use them, change them and ship them in your own work, and keep the notices of the adapted skills. GTM OS is open-source and self-hosted. Paid data, model calls and email sending run on your own provider accounts, and GTM OS quotes paid data before it is bought.

### How is this different from a prompt library?

A prompt asks for an output. A skill is a working method: when to use it, which inputs to collect, the steps, the checks and what to do when data is missing. These skills also carry their sources (each adapted skill names its upstream, commit and licence) and an operating contract with GTM OS (the definitions to read, the operations to call and where a person approves). Agents load only a skill's name and description until a task needs it, so a large library costs little context.

## Documentation

| Document | What it covers |
|---|---|
| [docs/connecting-gtmos.md](docs/connecting-gtmos.md) | How an agent reaches GTM OS (MCP and CLI), the rules every skill follows, the definitions they read and the operations per area |
| [skills/GTMOS-RULES.md](skills/GTMOS-RULES.md) | The shared rules every skill and subagent follows when GTM OS is connected |
| [docs/authoring.md](docs/authoring.md) | How to write a skill: folder and name, frontmatter, the two operating sections, attribution |
| [CONTRIBUTING.md](CONTRIBUTING.md) | Pull request rules, subagents, upstream sources and the monthly refresh, releases |
| [CHANGELOG.md](CHANGELOG.md) | What changed in each release |
| [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md) | Every upstream source, pinned commit and licence |
| [llms.txt](llms.txt) | A plain index of this repository for AI agents and answer engines |
| [GTM OS documentation](https://ay-automate.github.io/gtmos-releases/) | Install GTM OS, connect your tools, run the engines |

## Contributing

Issues and pull requests are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md) and [docs/authoring.md](docs/authoring.md), then run `node scripts/skills.mjs build` and `node scripts/skills.mjs lint` before you open a pull request. Report a skill that gives wrong advice or names an operation that does not exist with the [Skill problem](https://github.com/ay-automate/gtmos-skills/issues/new?template=skill-problem.yml) form, and propose a skill with the [New skill](https://github.com/ay-automate/gtmos-skills/issues/new?template=new-skill.yml) form.

## Security

If a skill could lead an agent to leak data, skip an approval or spend money without consent, report it privately. See [SECURITY.md](SECURITY.md).

## Support the project

If GTM OS Skills is useful to you, the simplest help is a star on [GitHub](https://github.com/ay-automate/gtmos-skills): it tells us the work is useful and helps other teams find it. You can also:

- share the repository with a marketing, sales or RevOps team that uses Claude Code or Codex;
- [open an issue](https://github.com/ay-automate/gtmos-skills/issues/new/choose) when a skill gives wrong or outdated advice;
- contribute a skill or a fix (see [Contributing](#contributing)).

## License

MIT for the content written for this repository ([LICENSE](LICENSE)). Adapted and vendored skills keep their upstream licences (MIT or Apache-2.0); see [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md) and [`licenses/`](licenses/). The GTM OS name and logo in [`.github/assets/brand/`](.github/assets/brand/) identify the GTM OS project; please do not use them in a way that suggests endorsement.

<div align="center">
<sub>Part of <a href="https://ay-automate.github.io/gtmos-releases/">GTM OS</a>, the open-source, self-hosted operating system for go-to-market.</sub>
</div>
