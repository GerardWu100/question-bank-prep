# Insights

## Insights

## Tested ideas

- 2026-10-17: Deleting FTS entries by an UNINDEXED `id` column scanned the whole index and made imports quadratic. *Disproved*; entries are now keyed by rowid.
- 2026-10-31: Matching only active questions when a removed file returned gave it new, unanswered identities. *Disproved*; reactivation uses the file's last active question IDs.
- 2026-10-24: A second DOMPurify pass over Mermaid SVG (default options) stripped the `<foreignObject>` labels. *Disproved*; Mermaid strict mode plus the CSP is the defence.
- 2026-10-30: OpenAI keys use the Responses API through pi-ai's catalog, not Chat Completions: Chat Completions sent no reasoning settings, so GPT-6.1 never reasoned.

## Untried ideas

- 2026-10-31: Index search by heading-based chunks instead of whole records, so large notes and unsegmented Chinese retrieve well. Needs a retrieval evaluation first; moderate cost.
- 2026-10-24: Close DNS rebinding on API-key requests with an undici `Agent` whose `connect.lookup` refuses link-local addresses; today the host is checked, then resolved again. Small change, needs a test with a fake resolver.
- 2026-10-24: Upgrade KaTeX to 0.19 to clear GHSA-238p-pmpm-9mq7 (low risk: needs a separate prototype-pollution bug). Moderate cost: rehype-katex, remark-math and the CSS must be rechecked together.
