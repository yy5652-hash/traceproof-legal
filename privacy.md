# Traceproof Privacy Policy

Last updated: 12 December 2026

Traceproof is an Atlassian Forge app for Jira, published by Yi Yu (independent developer). This policy explains what the app processes and where.

## What the app processes
- **Jira content it reads:** issue keys, summaries, descriptions, configured custom fields, links, fix versions and workflow transitions in projects where it is used. It reads these to compute evidence fingerprints and release readiness.
- **What it stores:** project configuration, verification and approval records, cached evaluations, AI triage results and sealed release snapshots. Records include the Atlassian account ID of the person who recorded them, so they can be audited.
- **Where it stores it:** only in Atlassian's Forge storage for your site.

## Where processing happens
- **On Atlassian Forge infrastructure (Runs on Atlassian).** The app has no remote back end, no external egress and no analytics.
- **AI triage** sends the changed issue's text and the affected issues' text to a Claude model through **Atlassian Forge LLMs**, which Atlassian operates. It does so only when a user requests it.

## What we do not do
We do not sell data, show ads, or copy your data to systems outside Atlassian. The developer cannot see your Jira data, except for whatever Atlassian's developer tooling exposes, such as error logs.

## Retention and deletion
- **While installed:** data stays in your site's Forge storage.
- **Uninstalling:** removes the app's stored data in line with Atlassian's Forge data retention.

Every week, Traceproof reports indexed account IDs to Atlassian and checks for closed accounts. For closed accounts, it deletes indexed release selections and sealer links and replaces account attribution in editable records with “erased account.” New seals use a pseudonym so they remain verifiable after erasure. Older seals retain identifiers already embedded in their original hashed content.

## Contact
yy5652@nyu.edu
