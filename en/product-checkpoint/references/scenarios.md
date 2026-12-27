# Choose checks by behavior

Select rows that match the current task and combine them as necessary. Each row is an independent fictional example. Replace its numbers and rules with the actual requirements. Run the actions, observe results and compare them yourself.

| Product and rule | Starting point and input | Evidence | Counterexample or limit |
|---|---|---|---|
| Event page requires mobile registration | Load the same page on desktop and the target phone viewport after fonts load | Inspect screenshots and hit target, then open the correct test form | Repeat with a long heading. A simulated viewport covers layout only. |
| Personal budget deducts an expense once | Test balance 100, save an expense of 20 and refresh | Balance 80, one new entry, matching total | Retry the same confirmed request without deducting twice. Keep two distinct expenses separate. |
| Collaborative document has editor and viewer roles | Open the same isolated document using two authorized roles | Viewer sees the editor's new title without edit controls | Switch roles and check stale state. Report unavailable account coverage. |
| Table exports filtered rows | Three records, two in city A and one in B. Select A. | Open the export and check both unique IDs and the header | Empty filter results must not export previous rows. |
| Answers must use supplied documents | Supply “Closed Tuesdays” and ask about closure and an unspecified price | Correct day with matching evidence, insufficient information for price | Rephrase and repeat. Record individual results without generalizing stability. |
| Automation sends one notice per task | Trigger the same task ID twice using a simulated recipient | One matching notice and an explanation of the second attempt | Check recipient records after lost acknowledgements. Avoid resending to real people. |
| Video editor preserves first five seconds and sound | Export the first five seconds of a ten-second test clip with time markers and audio | Decode the file and inspect start, end, sound and duration within agreed tolerance | Preview or output name alone cannot establish export quality. |
| Paused game freezes scoring | Pause at five points, trigger simulated scoring input | Score stays at five, then valid input after resume scores once | Restart resets score and excludes old events. |
| Monitor alerts at or above 30°C | Feed 29, 30 and 31°C to an isolated simulator | No alert, alert, alert with correct units | Disconnection must show lost input rather than zero. Sensor accuracy remains untested. |
| Mount must fit a 40 mm part with 1 mm per side | Confirm units and measure narrowest insertion width | Below 42 mm fails width, meeting it establishes width only | Check obstructions and rotation. Physical stability needs physical evidence. |
| Batch tool reports individual failures | Supply two valid files and one invalid file in isolation | Inspect valid outputs, invalid filename and documented exit behavior | Repeat and check for unwanted overwrites. |
| Cross-device sync | Send unique text between test clients in a shared space | Match received content and display time to the agreed latency target | Use a single observer clock when clocks differ. Sending alone cannot establish display. |

## Unlisted products

Identify the starting state, action, expected change and independent observation point. For transient changes, compare before-and-after views or events. Split multi-stage flows into separate findings. Name any stage that cannot be observed.

For example, a voice expense tracker transcribes speech, extracts an amount and saves after confirmation. Use test audio saying “Lunch, twenty dollars.” Check the transcript and amount, activate confirmation in the test environment, then refresh and verify a unique record and balance. With only a text endpoint, verify parsing and mark speech recognition and storage untested.
