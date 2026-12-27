# Turn an idea into testable requirements

A product requirements document (PRD) describes the problem, audience and criteria for success. A minimum viable product (MVP) is the smallest complete experience that tests a consequential assumption. For planning only, deliver the document without inventing research or results.

## 1. Reconstruct the situation

Extract actor, context, action and lasting outcome. A request for a progress bar may reflect uncertainty about whether an export has stalled. Inspect available status fields. Without a reliable total, propose a stage and processed count instead of an invented percentage.

Make reversible recommendations for wording or ordering. Ask only when a missing decision changes data ownership, external effects, cost or the core result. Offer a recommendation with trade-offs and continue unaffected work.

## 2. Produce the document

1. State the goal in one sentence. Label user decisions and your suggestions separately.
2. Map entry, normal use, completion, exit and return. For each step give precondition, action, state change, visible feedback and next step. Split feedback by device or role where useful.
3. Prioritize by asking whether removing a feature prevents testing the core assumption. Keep essentials, describe the cost of stand-ins, and list deferred work and exclusions.
4. Assign stable IDs. For each starting condition and action, specify where to observe the expected outcome and one counterexample. Use verified rules, units and durations. Label proposed criteria and explain why.
5. Cover applicable empty states, mistaken input, duplicate actions, interruptions, cancellation and permission denial. Define what persists, rolls back or could happen twice.
6. Test first what would invalidate the plan, especially where evidence is weak. Consider value, discoverability, feasibility, cost and maintenance. A successful operation cannot establish sustained interest.
7. State what to do after success, failure or insufficient evidence. Mark unrun experiments. When implementation was also requested, continue to build and test.

## 3. Standalone example

A user says, “I keep forgetting errands. I want to jot them down and still see them tomorrow.” Assume one browser profile for now. Confirm cross-device sync only if it changes scope. The main uncertainty is whether entries survive reopening.

| ID | Starting point and action | Pass evidence | Counterexample |
|---|---|---|---|
| R1 | Save “Buy milk Tuesday” once in an empty list | Exactly one matching row | Success toast but no entry |
| R2 | Close and reopen with the same profile | One unchanged entry | Missing or duplicated entry |
| R3 | Submit spaces alone | Helpful message and unchanged count | Empty task created |

R3 is a proposed design choice. Keep input, save, list and real persistence. Defer themes, categories and sync. A fixed preloaded list would invalidate the experiment. Reopening proves persistence in the tested environment only. It does not prove next-day reminders, synchronization or satisfaction.

## 4. Revise existing requirements

Preserve IDs and unchanged commitments. If contacts now require either a name or a phone number, retain the name-only success case and add phone only, neither, both and editing existing contacts. Trace changes to form, validation and display. Use historical results as a baseline and rerun the current version.
