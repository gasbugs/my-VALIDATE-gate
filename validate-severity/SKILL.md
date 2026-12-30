---
name: validate-severity
description: Score an OSS finding conservatively with official CVSS material, explicit observed facts and assumptions, and a user-defined report-value threshold.
---

# Validate severity

Use after impact is sufficiently characterized to estimate severity; do not turn an assumed deployment into an observed one.

1. Choose the requested CVSS version; if none is given, ask and keep the gate `보류` until it is specified. Use the specification and calculator or code published by the relevant CVSS authority for that version; verify provenance and preserve the input vector and output. If authoritative material or calculation fails, report `보류` instead of substituting an unexplained calculator. Do not convert a score between CVSS versions.
2. For each required metric in the chosen CVSS version, mark its value as **observed**, **source-explained**, **assumed**, or **unknown**. In v3.1 this includes AV, AC, PR, UI, S, C, I and A; deployment-dependent values need support from the attacker-control gate or must remain assumptions. Confidentiality can be demonstrated with a synthetic marker crossing the same boundary; integrity and availability require their own evidence. Do not infer server takeover or service outage from a header leak.
3. Provide one defensible Base vector and identify which scenario it scores; where useful, give bounded lower/higher scenarios with separate vectors and results. CVSS Base represents a reasonable worst case across deployments; a lower scenario is not a universal minimum, and a higher one must use plausible, explicit prerequisites. Keep service-specific Environmental conclusions separate. Compare an official advisory score only after obtaining the actual advisory source.
4. Apply the user's or program's stated report-value threshold. If it is a qualitative tier or another scale, use only the program's documented mapping; do not invent a CVSS cutoff. If no threshold or mapping is available, give the score and assumptions but mark the threshold decision `보류`; do not import a cutoff from another assessment. A score is an aid to prioritization, not proof that an impact occurred.

**Verdict:** `통과` if the defensible maximum meets the stated threshold and a valid impact category exists; state conditions but keep the label `통과`. `불통` if the supported maximum is below the threshold. `보류` if the threshold is absent or the effect, vector inputs or official calculation are too uncertain for a score. Report score and vector together.
