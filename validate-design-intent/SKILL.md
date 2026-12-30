---
name: validate-design-intent
description: Determine whether a reported OSS behavior is an intended documented feature or an unintended security boundary violation using versioned docs, code and maintainer records.
---

# Validate design intent

Use when someone argues that a security-relevant behavior is simply expected functionality.

1. Read documentation and source for the affected version. Distinguish an intended feature, such as following a redirect, from how sensitive data or authority is handled when the feature crosses a trust boundary. Do not treat code presence or a default setting as proof of security intent.
2. Look for versioned maintainer statements, security advisories, fixes, changelogs and warnings that explicitly describe the disputed boundary. Confirm whether a document merely describes an option or knowingly authorizes the specific sensitive behavior. Check a fixed version's stated change without claiming its runtime behavior was tested unless it was.
3. Compare related advisories from other products for context, but do not use a different package's classification as proof of this package's policy. Separate maintainer claims, documentation, source explanation and local observation.

**Verdict:** `통과` when evidence supports an unintended or disallowed security boundary crossing, including maintainer classification or a targeted fix explicitly described as security relevant. `불통` when the exact behavior is documented as an authorized design decision or the maintainer's documented threat model places the actor and input inside the trust boundary, and no prohibited boundary is shown. `보류` when policy, versioned docs or relevant source are unavailable or conflicting; for a privileged actor, do not infer intended authority from the actor's capability alone. Explain which behavior is intended and which boundary is in dispute.
