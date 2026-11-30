## What changes

<!-- The skills or subagents touched, and why. Link the issue if there is one. -->

## Checklist

- [ ] `node scripts/skills.mjs build` and `node scripts/skills.mjs lint` pass, and the generated files (README index, `llms.txt`, `.claude-plugin/marketplace.json`, `manifest.json`) come from `build`, not from hand edits
- [ ] New or changed sources are recorded in THIRD-PARTY-NOTICES.md and `upstreams.json`, with the licence in `licenses/`
- [ ] Every GTM OS operation named exists in the current release (check with `gtm_describe`); no "when available" placeholders in a "With GTM OS connected" section; every operation from rule 8 is marked *spends inline*
- [ ] No invented data, no secrets, no local paths
- [ ] A CHANGELOG entry for anything a user would notice
