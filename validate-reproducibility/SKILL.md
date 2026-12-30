---
name: validate-reproducibility
description: Reproduce an OSS security behavior in an authorized environment with version checks, control cases, original logs and clear separation of test errors from product behavior.
---

# Validate reproducibility

Use when the user authorizes execution to confirm that a finding can be reproduced. Respect the supplied test environment and scope. Do not send requests to a live third-party target without authorization.

1. Record the target identity, exact version, inputs and configuration before running. Use the user's existing harness when suitable, or a minimal driver that does not alter product code. Avoid modifying product code merely to force an outcome; place collection scripts and outputs outside product source.
2. Run the smallest decisive comparison: direct/baseline, negative control, and the claimed attack condition when applicable. If a control cannot apply, explain why and identify equivalent evidence that distinguishes the claimed effect from ordinary behavior. Capture each command, exit code, stdout/stderr, response, receiver or state logs, unique run ID and environment version. A successful HTTP response is not proof of the claimed effect without receiver/state evidence.
3. If an execution fails, separate setup, input, network and evidence-access errors from an actual product rejection. Recover only resources created for this test, then repeat the decisive condition if needed. A deliberate service shutdown is a test fault, not proof of product denial of service.
4. Preserve the original evidence, compare run IDs or state transitions, and report which conditions ran once versus repeatedly. For timing-dependent or intermittent behavior, report attempt count and observed success rate; one decisive successful run can establish reproducibility, while misses justify `불통` only after enough comparable attempts to test the report's claimed conditions, not a fixed universal count. A successful reproduction with decisive controls can pass even if an optional fault-injection exercise was not performed; name that limit. Clean up only the test resources within scope.

**Verdict:** `통과` if an authorized actual run and control evidence reproduce the claimed security-relevant behavior. `불통` if valid comparable executions consistently contradict it. `보류` when environment failures, missing originals or ambiguous logs prevent a decision. Conditional prerequisites appear in the explanation, not as a fourth label.
