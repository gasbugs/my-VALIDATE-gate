---
name: validate-peer-review
description: Prepare a traceable OSS evidence packet and obtain independent, scored review of its claims against original local sources, with up to three fresh attempts.
---

# Validate peer review

Use when the report needs an independent evidence check. The reviewer must be a separate model, reviewer service or person; the preparing agent cannot score its own packet.

1. Define the exact report claim set and scope. Assemble a packet pointing to immutable originals: product/version, primary execution output, logs, source and metadata, plus prior review claims. Include a file manifest with paths and hashes when possible. Remove secrets; retain synthetic markers. Do not fabricate missing originals or present a derived summary as an original.
2. Ask the reviewer to read the cited files, check fields and line meanings, and identify missing or contradictory evidence. Forbid treating earlier AI self-checks as authority. The reviewer must state what it actually read and what it could not verify. Preserve prompt, tool status, raw response and conversation ID.
3. Use fresh independent conversations for up to three attempts, the same evidence scope and a stable scoring rubric. Request an integer 0–100 for the accuracy and traceability of the **defined claim set**. Do not narrow scope after a low score just to improve the number. Correct real citation or scope errors first and describe any legitimate change in what was reviewed. If the reviewer tool cannot run, do not invent scores.
4. Verify that the independent result is substantive and the three IDs differ when three runs were needed. A claimed file read without observable tool records is a limitation to disclose. Record sandbox, permission and quota failures.

**Verdict:** `통과` if a credible independent score is **greater than 90** on the intended claim set. `불통` if three completed reviews score 90 or below; give all three scores. `보류` if required originals or a functioning independent reviewer are unavailable, or the score cannot be trusted. Output only the three verdict labels, with the score and limitations beside the chosen one.
