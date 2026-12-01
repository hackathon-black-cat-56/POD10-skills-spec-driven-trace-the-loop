# Trace worksheet: inbound document triage

Follow one behavior from intent to evidence. Keep the headings and the labels in the first column: Mona reads them
to check your work.

## Trace 1

| Link | What you found |
| --- | --- |
| Intent | Brief prompt: "Classify each document with a confidence score; auto-route confident ones, send the rest to people." |
| Requirement | 003-FR-004: auto-route only non-Other documents at or above their type's threshold; the rest go to human review with a reason |
| Scenario | 003-US1-AS1: claim forms at 0.96 and 0.72 against a 0.90 threshold |
| Feature | features/document-triage.feature, "Confidence determines who routes a claim form" (0.96, 0.90 and 0.72) |
| Code | src/document-triage.js, triageDocument: confidence < threshold sends the document to human-review |
| Evidence | npm run test:bdd -- --tags @003-US1-AS1: 3 scenarios (3 passed) |
| Not proven by the evidence | That a document sent to human review carries a reason, and that Operations can change a type's threshold (003-FR-005) |

## Trace 2

| Link | What you found |
| --- | --- |
| Intent | Brief prompt: "Classify each document with a confidence score; auto-route confident ones, send the rest to people." |
| Requirement | 003-FR-014 (primary): deadline clock starts at receipt for prior-authorization, appeal or grievance; 003-FR-015 (secondary): expedited documents flagged and queued first; 003-FR-016: on-call queue notified when expedited documents arrive outside business hours |
| Scenario | 003-US4-AS3: expedited appeal received at "2026-11-21T23:40:00Z" (11:40 p.m. Saturday); clock starts at receipt time; on-call queue is notified |
| Feature | features/document-triage.feature, tagged @003-US4-AS3 @003-FR-014 |
| Code | 	src/document-triage.js, triageDocument: for TIMED types (prior-authorization, appeal-or-grievance), returns clockStartsAt: receivedAt and priority: expedited when expedited flag is true or urgencyUncertain is true |
| Evidence | npm run test:bdd -- --tags "@003-US4-AS3": 1 scenario (1 passed), 3 steps (3 passed); unit test verifies clock starts at receipt time and priority is set to expedited |
| Not proven by the evidence | That the on-call queue is actually notified (003-FR-016). The test verifies clockStartsAt and priority: 'expedited' are returned, but does not verify notification to an on-call queue system. No external notification mechanism is tested or implemented in the visible code. |

## Gaps

- **Scenario with no automated evidence:003-US1-AS1**
- **Why it matters:If confidence thresholds aren't enforced, low-confidence documents could bypass human review and be auto-routed, causing misclassified documents to reach wrong queues and creating rework, delays, and member dissatisfaction.**
- **Unconfirmed capability:The classification system reliably produces confidence scores between 0 and 1 for each document type at the moment of intake.**
- **Who could confirm it:Product Manager (or Product Owner, Claims Processing) — confirms the 0.90 threshold aligns with acceptable risk tolerances for claim forms and other document types
Operations Lead (or Director, Claims Operations) — confirms that documents routed to human review can be efficiently reviewed and reclassified when confidence is below threshold
Engineering Lead (or Platform Engineering) — confirms the routing logic correctly gates auto-routing on confidence >= threshold and sends lower-confidence documents to the human-review queue with traceable reason codes**
