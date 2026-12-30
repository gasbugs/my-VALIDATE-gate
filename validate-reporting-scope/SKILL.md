---
name: validate-reporting-scope
description: Verify the correct OSS package, affected version, maintainer, support status and official private vulnerability reporting route before a potential report.
---

# Validate reporting scope

Use to decide whether the finding belongs to the identified product and has a viable official reporting destination. This gate does not decide whether a finding is already public; use `validate-prior-disclosure` for that.

1. Confirm ecosystem, published package name, installed identity, version and upstream repository from registry metadata, lockfiles and package metadata. Distinguish local aliases, forks, vendored copies and unrelated same-name packages; identify the owning upstream for vendored code.
2. Read the owning upstream maintainer's current security policy and security page, including for vendored code. Capture the actual report link and supported versions or intake conditions. A visible link is evidence of an offered path; do not claim form submission works unless verified through an authorized, non-submitting check. Do not send a report without explicit authorization.
3. Check support or maintenance using dated upstream releases, commits or advisories. An absent `SECURITY.md` alone does not prove abandonment; an old release alone does not prove active intake.
4. Record uncertainty if a page is inaccessible. HTTP errors or login requirements are not proof that the package is fake or that no route exists.

**Verdict:** `통과` if the product/version identity is supported and a plausible official reporting route is available, private or otherwise designated by the maintainer; past handling is supporting evidence only. `불통` if the target is the wrong product or an authoritative source expressly excludes the version, component or vulnerability class, or closes intake with no viable route. `보류` if identity, support status or route cannot be verified. State route and verification limits. A known duplicate can still pass this scope gate, while the new-report decision is made by gate 8.
