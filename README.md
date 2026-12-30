# VALIDATE OSS verification gates

Eight reusable Codex skills for checking a reported OSS vulnerability. Each skill lives in its own folder and can be installed globally by copying that folder into `~/.codex/skills/` (Windows: `%USERPROFILE%\.codex\skills\`). Invoke a gate by its folder name, such as `$validate-impact`.

| Order | Skill | Question |
|---|---|---|
| 1 | `validate-impact` | Was a security impact actually observed? |
| 2 | `validate-attacker-control` | Can an attacker create the required conditions and gain something new? |
| 3 | `validate-design-intent` | Is the behavior an authorized feature or a security boundary violation? |
| 4 | `validate-reporting-scope` | Is the package/product in scope and is there an official reporting path? |
| 5 | `validate-severity` | What severity is supported by the evidence and assumptions? |
| 6 | `validate-reproducibility` | Does the behavior reproduce with controls and distinguishable errors? |
| 7 | `validate-peer-review` | Does an independent reviewer agree with the original evidence? |
| 8 | `validate-prior-disclosure` | Is the same issue already public? |

Each skill returns exactly one verdict label: **통과**, **불통**, or **보류**. A conditional success is labeled **통과** with its prerequisites stated. The labels apply to each gate's own question; for example, an existing CVE makes a new-discovery claim **불통** while the underlying impact can still be **통과**.

These skills do not include a vulnerability, test harness, credentials, or a fixed toolchain. Give each skill the target repository, reported behavior, available evidence and any scope or scoring rules. Skills do not authorize exploitation of live systems or sending a report; obtain task authorization for those actions separately.

Illustrative result only, not a verdict template: [Subscribe to Comments lab](validation/wordpress-xss-lab.md).

[Generality review and targeted changes](validation/generality-review.md).
