---
name: validate-impact
description: Verify a reported OSS vulnerability's actual security impact from execution records and original evidence, separating product impact from deployment exploitability.
---

# Validate impact

Use for the first gate when a claim describes a leak, privilege gain, unauthorized change, or loss of availability.

1. Identify the exact product, version, security boundary, protected asset, intended recipient or authorized state, and claimed deviation. Read original code only to understand the test; a suspicious branch is not an observed impact.
2. Inspect an actual execution and primary evidence: receiver logs for disclosure, permission checks and resulting access for privilege gain, before/after state for modification, crash or sanitizer output for memory faults, or measured service behavior against a baseline for availability. Match run IDs, timestamps, version and conditions. Use a direct or negative control where it resolves ambiguity. Do not infer credential receipt from HTTP 200 alone.
3. A synthetic marker and isolated local receiver are valid if they cross the same boundary. One established impact category is enough. Do not require token replay, account takeover or another downstream effect after disclosure is observed.
4. Exclude normally authorized delivery or changes. If an actor already had the same information or privilege, receiving it again does not prove a new effect for that actor. Assess library behavior separately from any specific service's attacker entry path.

**Verdict:** `통과` when original execution evidence establishes at least one unauthorized effect for the product under stated conditions. `불통` when a valid test shows the claimed effect does not occur or is authorized. `보류` when execution or decisive evidence is missing or uninterpretable. State the observed effect, original paths and limits. A conditional pass keeps the label `통과` and names its prerequisites. Never convert “not observed” into “impossible.”
