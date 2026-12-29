---
name: validate-severity
description: Score an OSS finding conservatively with official CVSS material, explicit observed facts and assumptions, and a user-defined report-value threshold.
---

# Validate severity

Use after impact is sufficiently characterized to estimate severity; do not turn an assumed deployment into an observed one.

1. Choose the requested CVSS version. For v3.1, use FIRST's specification and official calculator or code; verify the calculator's provenance and preserve the original input vector and output. If authoritative material or calculation fails, report `보류` instead of substituting an unexplained calculator. Do not convert a v3.1 score into v4.
2. For AV, AC, PR, UI, S, C, I and A, mark each as **observed**, **source-explained**, **assumed**, or **unknown**. Confidentiality can be demonstrated with a synthetic marker crossing the same boundary; integrity and availability require their own evidence. Do not infer server takeover or service outage from a header leak.
3. Provide one defensible Base vector and, where useful, a bounded lower/higher scenario calculation. CVSS Base represents a reasonable worst case across deployments; a lower scenario is not a universal minimum, and a higher one must use plausible, explicit prerequisites. Keep service-specific Environmental conclusions separate. Compare an official advisory score only after obtaining the actual advisory source.
4. Apply the user's stated threshold. If none is given, use a **maximum defensible scenario score of at least 5.0** as the default report-value threshold; show the assumptions behind that maximum. A score is an aid to prioritization, not proof that an impact occurred.

**Verdict:** `통과` if the defensible maximum meets the threshold and a valid impact category exists; state conditions but keep the label `통과`. `불통` if the supported maximum is below the threshold. `보류` if the effect, vector inputs or official calculation are too uncertain for a score. Report score and vector together.
