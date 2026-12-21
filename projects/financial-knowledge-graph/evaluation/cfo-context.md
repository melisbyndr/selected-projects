# CFO extraction · Prompt and test report

Rules and rules plus constrained Qwen tied at 0.222 F1 in Neo4j on ten fresh full sources. The [eBay case](../README.md#ebay-cfo-transition) is a separate historical replay.

## Test design

The previous employer benchmark is used only to demonstrate recovery on the three observed failures. The fresh manifest and reference events are separate. No reference labels or hand-built entity alias lists are passed to extraction. The extractor sees each full article or release, while Qwen sees only selected unresolved evidence. Exact metrics cover company, person, action, role, effective date and status. A retirement with no stated CFO end date and a promotion to President with no change to CFO duties are no-write controls. Multiple leadership dates, role-to-adviser transitions, and handovers spread across paragraphs remain part of the scoring.

## Fresh full-source benchmark

The broad set contains 10 previously unused complete sources, two editorial articles and eight issuer releases, totaling 8,505 words. The set contains 14 dated CFO events. Both methods use the same empty-registry spaCy front end, which found the 22 distinct expected people and company targets somewhere in the source body. Candidate presence does not establish the relation or the identity chosen on the written event.

| Method | Before validation, correct / wrong / missed | Neo4j, correct / wrong / missed | Neo4j F1 | Qwen calls |
| --- | ---: | ---: | ---: | ---: |
| Rules with existing single-source-fragment behavior | 2 / 2 / 12 | 2 / 2 / 12 | 0.222 | 0 |
| Rules with adjacent-sentence linking | 2 / 2 / 12 | 2 / 2 / 12 | 0.222 | 0 |
| Rules + constrained Qwen | 5 / 2 / 9 | 2 / 2 / 12 | 0.222 | 6 |

All 10 source records replayed unchanged for both methods. The single-fragment ablation keeps the new sentence segmentation and disables the new two-fragment links. It produced the same four rows. The adjacent-sentence improvement from the previous regression did not transfer to the broad fresh sample.

### Error analysis

- **Cisco and OneStream, two wrong Neo4j rows.** The person, action and effective date matched the labels. The organization identity did not. The source possessive was stored as a separate Cisco identity. An organization span containing OneStream plus the CFO title replaced the company-only name. The valid-evidence merge prevented a model duplicate from dropping the Cisco row but does not repair its canonical identity.
- **OneStream, TETRA and Centrus, three correct model proposals held back.** The OneStream departure proposal linked to the expected company name but its chosen two-sentence continuation did not prove that binding under the shared validator. TETRA’s outgoing CFO and Centrus’s incoming CFO were also proposed correctly, but their selected evidence failed the company-scoping check. A correct structured guess provides limited assurance when the evidence pointer fails.
- **PTC, Thames Water and other misses.** The rule covers two consecutive sentences. It does not yet connect a named successor to an incumbent across intervening paragraphs, resolve an explicit start-on-retirement dependency across paragraphs, or bind a role date stated only after a separate sentence about a predecessor. These cases are retained as misses.
- **Qwen output limits.** Cisco and Columbia hit the 230-token cap, leaving incomplete structured responses. The fallback invoked six local calls, with a median of 15.799 seconds. No extra event was written to Neo4j.
- **No-write controls.** Neither method wrote a CFO change for Allegiant’s appointment to President or Valvoline’s conditional retirement without a specified day.

[Benchmark JSON with sources, reference labels, and exact scores](cfo-context-fresh.json) · [eBay Neo4j replay](cfo-ebay-replay.json)

## Tested Qwen prompt

The fallback uses unresolved passages of one or two consecutive sentences. It receives publication dates, entity IDs, evidence IDs, and allowed effective-date candidates. The same validator checks the output from both routes.

```text
Identify dated company CFO appointments and departures, including interim CFO.
Use entity IDs and evidence passage IDs from the input only. Each event needs one date from its evidence passage.
An evidence passage may contain two consecutive source sentences. Link the date only when the second sentence explicitly continues the same person's CFO change or dates the stated CFO handover.
Do not use dates for joining the company, a board seat, an earnings call or advisory work as CFO effective dates. For an explicitly dated CFO handover, propose both sides only if the text names the incoming and outgoing executives and states both changes.
Return an empty array when the role, employer, person, action or effective date is unclear.
Former employers, advisory assignments, CEO appointments and contract extensions are not CFO changes.
If the appointed executive was CFO of another company, the new employer is the company doing the hiring.
For an active appointment, follow the hiring subject and the new CFO title. Ignore companies mentioned in an acquisition or biography.
For a passive appointment with a possessive such as the employer's acting CFO, use that employer. A job title such as Controller cannot be an employer.
Use a day the change takes effect. The date a notice was published does not by itself specify the effective day.
Return all supported events as JSON.
```

Qwen2.5-1.5B-Instruct Q4_K_M. Temperature 0, seed 7, and a 230-token output cap.

## Which check addresses which failure

| Earlier case | Cause | Change |
| --- | --- | --- |
| Macy’s appointment | A middle initial split the hiring sentence. The next sentence referred to Edwards by surname and supplied the starting day. | Preserve middle initials, recognize the hiring company across an intervening biography phrase, and resolve the surname against the unique full name before importing the next sentence’s date. |
| Estée Lauder departure | The first sentence supplied company, role and full name. A second sentence supplied the departure day with a surname. | Bind a recognized company abbreviation to the company named before it. Require the dated continuation to refer to the same CFO and express departure directly. |
| EQT handover | The appointment and predecessor’s decision to step down appeared before a sentence that dated the CFO transition. | Accept a shared date only with a separately identified incoming person, a named successor relationship, an explicit outgoing action, and a following sentence that dates the CFO transition itself. |

For named continuations, the action must be the same as in the anchor sentence. An adjacent date for a company joining, a meeting, or a different role does not qualify. A date already stated in the anchor cannot be replaced by a conflicting continuation. The verification checks order and adjacency against the full article, and reads back the evidence fragment count from Neo4j. Both test routes preserve the original revision and participant links through reverse-order replay.

## Regression results in Neo4j

The preceding ten-source test had one correct event after the employer check. On replay, the new rules returned four correct, zero wrong and five missed events. The three additional rows each retained two evidence fragments on the Neo4j assertion.

| Recovered event | Effective day |
| --- | --- |
| Thomas J. Edwards appointed CFO at Macy’s | 2025-06-22 |
| Tracey Travis leaves the CFO role at Estée Lauder | 2025-06-30 |
| Kim Henriksson leaves the CFO role at EQT | 2026-07-18 |

The existing EQT appointment remained. In an initial interrupted fresh run, a model duplicate for Cisco had the same event fields but different evidence and could replace a valid rules record. The merge now keeps the existing valid evidence and only replaces invalid evidence with a valid match. A dedicated test covers both directions of that collision. The completed fresh comparison was restarted with the corrected merge and a clean staging namespace.

## Targeted diagnostic on two further full releases

To isolate adjacent-sentence linking from name recognition, a separate check used the full Midsona and Novedo releases, which explicitly state a CFO appointment and the starting date in consecutive sentences. The cold rules and hybrid recovered 0 of 4 expected events. The name detector missed Midsona’s company target and the outgoing Novedo CFO. It also mistyped the incoming executives in the hiring passages even when a person-tagged mention existed elsewhere.

The supplementary diagnostic supplied the reference person/company names to the rules. With linking disabled Neo4j returned 1 correct event, no wrong events and 3 misses. With linking enabled the same names yielded 3 correct events, no wrong events and 1 miss. The two extra rows were the Midsona and Novedo appointments, each with two stored source fragments. The Novedo predecessor’s departure is stated as a consequence of the incoming start in the second sentence. The current rule does not infer that second event from this construction. Reference names are used only in this labelled diagnostic. These figures do not describe extraction without supplied names.
