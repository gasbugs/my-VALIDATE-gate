---
name: validate-prior-disclosure
description: Check whether an OSS vulnerability is already disclosed or assigned a GHSA or CVE by comparing official advisories, versions, root cause and observed impact.
---

# Validate prior disclosure

Use before calling an OSS finding new or submitting a report. This gate evaluates novelty, not whether the underlying behavior is real.

1. Fix the subject's ecosystem, public package, version, affected component, trigger, root cause and observed effect from local evidence. A package alias or same-looking issue in another library is not the same vulnerability.
2. Identify every primary disclosure channel the maintainer uses, then search those channels and relevant authoritative sources: maintainer security advisories, GHSA/CVE records, release notes, issue and pull request trackers, relevant mailing lists, OSV/NVD and ecosystem advisory databases, and patch or commit history. Record which channels were checked. Read the actual source body and affected/fixed ranges. Preserve URL, retrieval time, HTTP status and source where practical. A failed lookup is unknown, not evidence of absence.
3. Compare package, cause, component and conditions, version coverage and security impact. Note discrepancies among global databases and repository advisories without merging their ranges or publication dates. Check whether the identifier was rejected or disputed and whether the tested version is covered; partial range overlap needs a version-by-version conclusion. Use a different package's advisory only as a counterexample or context.
4. Distinguish a known issue's reproduction from a new distinct root cause. Do not submit a duplicate report merely because a new local PoC was run. A custom-header observation alone does not establish a separate finding without additional policy and causal evidence.

**Verdict:** `통과` if a search covering the maintainer's primary disclosure channels and relevant authoritative sources finds no public match for a genuinely distinct finding, including a new bypass or incomplete fix only when its cause and affected version are shown to differ materially; note its relation to the earlier disclosure. `불통` if the same product issue and affected version are already publicly disclosed under an active matching record. `보류` if primary channels were not covered, sources are inaccessible, or identity, record status or version coverage is unresolved. Name the existing identifier and what matched, while preserving the valid reproduction as evidence.
