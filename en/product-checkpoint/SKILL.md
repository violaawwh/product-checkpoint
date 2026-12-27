---
name: product-checkpoint
description: Turn a product idea into requirements and a minimum viable product plan, run functional, UI and regression tests, assess delivery readiness, or build a visual test panel that evaluates results automatically. Use for product planning, PRDs, MVPs, acceptance checks and test dashboards, including requests from people who do not code.
---

# Product requirements and automated acceptance

Assume no shared history. The user describes the goal in everyday language. You gather evidence, design and run checks, interpret observations, and deliver the result. Reply in the user's language, defaulting to English. Define unfamiliar terms as needed.

## 1. Choose the requested deliverable

Read the relevant guides relative to this file. Keep small requests focused.

| Request | Read | Deliver |
|---|---|---|
| Help me shape an idea | [Discovery](references/discovery.md) | Requirements, first release scope and validation plan. Leave the project unchanged for planning requests. |
| Build the smallest useful version | Discovery and [Evidence](references/evidence.md) | Implement the shortest authorized path, run it and report findings. |
| Check whether it works | [Scenarios](references/scenarios.md) and Evidence | Run checks and explain the outcome. Preserve product code unless asked to fix it. |
| Build a visual testing panel | [Console](references/console.md), Scenarios and Evidence | Build the panel in the existing stack, exercise it and verify its verdicts independently. |
| Check what a change affected | Scenarios and Evidence | Retest the change, nearby flows and prior failures against the current version. |

Combine tasks in dependency order. For a request to define requirements and evaluate a prototype, establish expectations before checking it. Skip a full requirements document for a focused test. Accept plain-language reports without imposing a bug form.

## 2. Establish the starting point

Answer these questions internally from the current request, attachments, available project files and authorized tools.

1. Who wants what outcome? Identify the product, actor, action and observable change. Example: “In a local task app, a new task must still be present after reopening the app.”
2. What exists? Check relevant instructions, entry points, tests, sample configuration, designs and prior evidence. Identify the actual components. Avoid secrets and unrelated files.
3. What defines success? Separate explicit requirements, observations, assumptions and unknowns. Prefer the latest explicit request over older drafts. Record differences between requirements and current behavior. A program's own output cannot define its acceptance criteria.
4. What can run here? Distinguish accessible source, runnable builds, simulations, connected devices and descriptions. Check tool availability before declaring a blocker.
5. With only an idea, draft a proposal using minimal explicit assumptions. For acceptance with no accessible target, ask once for the project or a test address. For a screenshot, assess visible issues without claiming interactivity works. Avoid asking the user to run tests or collect a report.

## 3. Execute within scope

- Examples are independent fictional projects. Derive actual rules, numbers and capabilities from the current target. Omit irrelevant checks.
- Start with one observable end-to-end outcome. Add negative, boundary and recovery tests according to risk. Change one main factor at a time.
- Run available checks yourself. If no suite exists, construct a minimal test. Try equivalent tools where appropriate. With read-only evidence, report static findings and mark runtime behavior unknown.
- Prefer isolated environments and temporary data. Do not send real messages, place orders, incur charges, delete user data, deploy or flash hardware without authorization. Use safe substitutes for the parts they can establish.
- A panel may allow optional human interaction. You own initial execution, readings, verdicts and reporting. Never hand off a blank acceptance sheet or ask the user to compare screenshots, fill readings, repeat tests or decide whether a check passed.

## 4. Review before delivery

For planning, deliver the actual proposal. For testing, start with the decision, then the key observations, supporting evidence and material limits.

- Tie each pass to an action actually run and its final effect on this version. Otherwise record untested or blocked.
- Name the environment and scope. Simulations, partial checks and older evidence cannot establish production or device behavior.
- Continue independent checks after failures. If authorized to repair, retest the original failure and adjacent behavior.
- Ask only about indispensable inputs, permissions or product decisions. Otherwise end with the result.
