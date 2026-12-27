# Run checks and judge the evidence

## Establish scope

Record the target version, environment and intended outcome. Prefer explicit requirements, agreed examples and independently verifiable invariants. Label provisional standards. Never infer success solely from a function's own return value.

Use isolated data and approved local environments. Avoid external effects without authorization. Mark simulations clearly and clean up only safe temporary artifacts from this run. Read exit codes, assertions, skipped checks and actual outputs. Retain intermittent failures and retry counts. Never weaken expectations to obtain a pass.

## Match the evidence to the claim

- Web interface: operate the browser, inspect screenshots, page elements, network responses or stored values yourself. Distinguish emulated viewports from real devices.
- Service or script: check responses and downstream effects by reading stored records, parsing outputs or inspecting a simulated recipient. Exit status alone is insufficient.
- AI output: test known answers, counterexamples and uncertain cases. Check facts and constraints against references. Label subjective assessments as estimates and avoid claiming user preference.
- Devices: prefer authorized connections, automated fixtures or available telemetry. When physical input cannot be applied, test local algorithms, replay signals or simulate interfaces. Separate historical, simulated and physical results.
- Panel: automatically record input and compare actual values with expectations for every run. Explain errors and timeouts without a human pass button.

## Execution sequence

1. Record the initial state. Read project documentation and test configuration for valid commands. When no test entry point exists, call the public feature with a temporary sample or use an available browser.
2. Before each run fix the ID, preconditions, action, expected outcome, independent observation point and environment. Afterwards add the actual observation, evidence location and verdict. Fill these internally.
3. Follow the normal path with an input that should be rejected and a valid recovery. For numeric rules distinguish strict and inclusive comparisons. Test just below, exactly at and just above the threshold using meaningful units and precision.
4. On failure, identify the last confirmed stage. Check command execution, sample validity and observation tools with a known good example. Retry when evidence or circumstances change. If a suite stops early, run independent remaining checks separately where possible.
5. When authorized to fix, preserve the initial failure, change the smallest relevant part, repeat the same case and check neighboring behavior. Preserve the product for assessment-only requests.
6. Count unique cases by ID and environment. Five attempts at one case count as one case. Include passes, failures, blocked and untested cases in scope. Exclude irrelevant cases. Never hide missing coverage behind a percentage.

## Fallbacks

| Limitation | Still possible | Limit on conclusions |
|---|---|---|
| Only requirements | Review conflicts and define the MVP | Implementation unknown |
| Only screenshots | Inspect visible cropping, overlaps and wording | Clicks and motion unknown |
| No browser but code runs | Exercise functions, services or file output | No UI pass |
| Device or service offline | Use available fixtures, replay or local computation | Live behavior unverified |
| Action could send or charge | Preview, sandbox or local recipient | Actual delivery or payment unverified |
| Requirement only says “fast” | Measure the same action under fixed conditions | Report timing without inventing a threshold |

## Verdicts

Suppose a text tool must combine two files in order. The first contains only A and the second only B. These are alternative examples.

- Passed: reopening the new output reveals exactly A followed by B on separate lines.
- Failed: the tool reports completion but the reopened output contains only A. The cause is still unknown.
- Blocked: execution finished but permissions prevent reading the output.
- Untested: the test process stopped before this case began and independent execution was unavailable. Explain why.

A core failure rules out acceptance. Missing core evidence leaves readiness unconfirmed. Claim full success only when all targeted checks pass. State the outcome, decisive observation and affected scope. A small task may need only one to three sentences. Never describe missing coverage as “no issues found.”
