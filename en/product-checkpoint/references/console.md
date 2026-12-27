# Build a panel that evaluates outcomes

Translate internal events into explanations. People can trigger actions voluntarily. The system reads, compares, explains and records automatically. For acceptance alone, run tests without adding a panel.

## 1. Find the signals

Trace one actual action to its final effect. Map these questions before implementing.

| Question | Read | Compare |
|---|---|---|
| Did input arrive? | Actual event, request or device signal | Match run ID and time |
| Why did it stop? | Active rules, state and prerequisites | Current value, threshold, operator and units |
| Did execution finish? | Task state, error or recipient acknowledgement | Distinguish started, running, finished, failed and cancelled |
| Is the result usable? | Fresh read, reopened file or receiving end | Compare count, content or state against independently established expectations |

Reuse existing events and interfaces. Add minimal read-only instrumentation within scope. Mark unavailable values unknown and explain why. Avoid invented readings. Without source access, deliver a tailored design or clearly labeled simulation and state the integration limit.

## 2. Design from the top down

Lead with a plain-language verdict, live or simulated source, version and update time. Show expectation, observation and difference next. Choose an event timeline, trend or before-and-after comparison as needed. Collapse raw logs. Use text alongside color, support keyboard operation and keep actions close to verdicts on narrow screens.

Assign each run an ID. Clear stale verdicts at the start. Late events from earlier runs cannot override current results. Distinguish disconnected, missing, stale and genuine zero. Start in a waiting state. Only declare a product timeout when the agreed deadline elapsed with healthy observation. A tool timeout alone is inconclusive.

Offer rerun, simulated input and paused display where appropriate. Run safe initial checks yourself. Keep automatic evaluation after manual triggers. Pausing display should leave the product running. Clear only local views. Isolate simulations from real writes, preserve access controls, redact exports, bound event history, limit refresh rates and remove listeners on exit.

## 3. Standalone example

A local batch converter must preserve each PNG and produce one JPEG per input. Prepare three valid PNG files and an empty temporary output directory. Expect three matching, decodable JPEGs and unchanged input contents.

- If the tool reports completion but only two files open, show “Failed. Two of three images are readable. The third could not be decoded.”
- If output cannot be read due to permissions, show “Blocked. The task ended, but file contents could not be verified.” Do not report zero files.
- If the specification rejects empty input with a message, that message and no output make the negative test pass.

## 4. Test the panel

Use independent evidence for success, failure, interrupted data and restart. Check late events, duplicate subscriptions and listener cleanup. Ensure the original feature still runs with the panel closed. Deliver the entry point, actual outcomes and limits.
