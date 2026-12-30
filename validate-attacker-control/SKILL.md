---
name: validate-attacker-control
description: Assess attacker prerequisites and control over inputs or responses for an OSS vulnerability, distinguishing new attacker gain from access the actor already had.
---

# Validate attacker control

Use when deciding whether an actor can trigger a demonstrated product behavior and obtain a new effect.

1. Map actors and pre-attack capabilities. Locate where protected data or privileges originate, who can read them, which actor controls the relevant input, response or destination, and where the product consumes it. Record required victim interaction, operator action and non-default configuration. Separate a lab operator's setup power from a real attacker's power.
2. Test credible attacker models separately. Limited control over one redirect, URL, file or API parameter is different from owning the entire source service. Compare what each actor knew before and after. Do not count a duplicate copy of already accessible information as a new gain.
3. Link at least one plausible attack route to code, product interfaces, documentation or observed behavior. Identify what remains service-specific: deployed configuration, authentication, exposure, egress and attacker reachability. Do not infer universal unauthenticated access from a library's lack of login API.
4. Keep product-level leakage and a particular service's attackability as separate conclusions. A missing service deployment does not negate a demonstrated library boundary violation.

**Verdict:** `통과` if at least one evidence-supported attacker capability can trigger a new unauthorized effect under explicit prerequisites; report it as `통과` even when those prerequisites have not been confirmed for every deployment. `불통` if all examined viable actors already have the same asset or the behavior yields no new capability. `보류` if no credible route or pre-attack access can be established. Cite the controlled input and the before/after access comparison.
