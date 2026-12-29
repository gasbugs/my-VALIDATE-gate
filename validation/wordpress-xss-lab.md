# Subscribe to Comments lab: eight gate results

Target: `wordpress-xss-lab`, Subscribe to Comments 2.3.1 in an isolated local WordPress container. Assessment date: 2026-12-29. This file contains no management key or account credential.

| Gate | Skill | Verdict | Basis and limit |
|---|---|---|---|
| 1. Security impact | `validate-impact` | 통과 | A crafted `ref` reached the return link, and clicking it triggered a local `LOCAL_XSS_91829` JavaScript alert. No secret disclosure or account effect was shown. |
| 2. Attacker control | `validate-attacker-control` | 통과 | `ref` is request controlled. A valid subscription management key is required; an invalid key was denied. Public disclosure says an attacker can obtain a key by subscribing, but that mail flow was not tested locally. User interaction is required. |
| 3. Design intent | `validate-design-intent` | 통과 | The input reached an executable `href`; the official plugin changelog describes validating and escaping manager return links as a security fix. The fixed version was not run locally. |
| 4. Reporting scope | `validate-reporting-scope` | 통과 | The plugin is listed in the WordPress.org plugin directory; its plugin security reporting guidance provides a maintainer contact and `plugins@wordpress.org` escalation. No report was sent. |
| 5. Severity | `validate-severity` | 통과 | FIRST CVSS v3.1 calculator returned 7.1 for `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:L` and 4.7 for a C-only vector. The 7.1 I/A effects and some other metrics are assumptions, not measured impacts. The local gate threshold is maximum score at least 5. v4 is unassessed. |
| 6. Reproducibility | `validate-reproducibility` | 통과 | The local page returned the marker link and the JavaScript link with a valid key, denied an invalid key, and the browser click showed the alert. This is a local lab result only. |
| 7. Independent review | `validate-peer-review` | 불통 | Three independent `agy -p` reviews of the sanitized local packet scored 68, 66 and 67 out of 100. None exceeded the required 90. The reviewer cited missing standalone browser trace and missing originals for some external claims; this verdict applies to review confidence, not to the XSS observation. |
| 8. Prior disclosure | `validate-prior-disclosure` | 불통 | WPScan publicly lists the same `ref` reflected XSS as CVE-2026-91829. This gate evaluates novelty, not whether the observed XSS occurred. |

The independent review package, commands and raw local results are in the workspace at `wordpress-gate-evidence/`. The browser alert was directly observed during this session, but no standalone browser trace was saved. The plugin source and result package were not copied to this repository.

## Public references

- [WPScan vulnerability entry](https://wpscan.com/vulnerability/1ed0314d-9871-4914-bb9c-ff894ea4c400/)
- [WordPress.org plugin page and changelog](https://wordpress.org/plugins/subscribe-to-comments/)
- [WordPress.org plugin security reporting guidance](https://developer.wordpress.org/plugins/wordpress-org/reporting-plugin-security-issues/)
- [FIRST CVSS v3.1 specification](https://www.first.org/cvss/v3.1/specification-document)

## Independent review runs

`agy -p` completed three times with exit code 0 and status `SUCCESS`. The reported scores were 68/100, 66/100 and 67/100. The reviewer accepted consistency between the source excerpts, local HTTP controls and CVSS calculations, but could not independently verify the browser alert from the packet, the full installed source or the public disclosures. The tool also warned that its requested Windows sandbox mode was unavailable and it continued in default mode. Raw outputs remain in `wordpress-gate-evidence/reviewer-runs/` in the local workspace.
