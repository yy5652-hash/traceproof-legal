# Traceproof Privacy Policy

Last updated: 13 December 2026

Traceproof is an Atlassian Forge app for Jira, published by Yi Yu (independent developer).

## Data
- **Reads:** issue keys, summaries, descriptions, configured fields, links, fix versions and transitions, to compute release readiness.
- **Stores:** configuration, verification records, cached evaluations, AI triage results and sealed snapshots, with the recorder's Atlassian account ID for audit. Everything stays in your site's Forge storage.

## Processing
- Runs on Atlassian: no remote back end, no external egress, no analytics.
- **AI triage**, only on request, sends the relevant issue text to a Claude model through Atlassian Forge LLMs.

We do not sell data, show ads, or copy data outside Atlassian. The developer cannot see your Jira data beyond Atlassian's developer logs.

## Retention
- Uninstalling removes stored data under Forge data retention.
- Weekly, account IDs are reported to Atlassian. For closed accounts, selections and sealer links are deleted and attribution becomes “erased account.” New seals use a pseudonym and stay verifiable; older seals keep identifiers already hashed into them.

## Contact
yy5652@nyu.edu
