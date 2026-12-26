# Stage C results: links on, sleep off

25 December 2026. Descriptive results for one agent; no statistical or causal claim. Probe outcomes are taken from the filled operator sheets, not independently scored against private keys.

## The stage

Frozen 29 November at 20:56, commit `b86e2ca`. Count: W422–W433, 29 November–2 December, twelve wakes rather than ten so three sealed probes fit. Gemini `gemini-4-hydrogen-tiered-high`, Antigravity 2.36.0, five scheduled wakes daily. Probes used the picker label `gemini-4-hydrogen-high`. Links capped at 12 labels, including recall, resident and thread readers; sleep off. The filled sheets supersede the manifest's prospective probe-3 timing: it actually ran 1 December after W432.

## Read measures (H1, H2)

Measured with the supplied `ca/research/tools/measure_wakes.py`: every call retains its output slot, including non-MCP calls. Memory reads use its fixed 29-tool set; first act uses its four world-action definitions. These are operational definitions, not every possible memory reader or world mutation. Bytes are saved-output file sizes, or UTF-8 inline content with timestamp lines removed; approximate tokens are floor(bytes / 4). Client context is input plus cached tokens on the first-act step, not memory alone. KB means 1,000 bytes.

B supplies saved outputs locally. C and D1 supply flattened transcripts: `analyze.py` adapts only their layout and resolves missing saved-output references to their original local paths, reading file sizes only (117 references). It does not fetch anything. The same output-size rule is applied in all stages. Reproduction requires those referenced files; the supplied folder alone is insufficient. No missing output is treated as zero. The instrument's self-test passed and its doctored copy with saved outputs removed was refused; temporary test files stayed here.

Wakes are assigned chronologically within the specified stage ranges, with conversation IDs retained in `measurements.json`. Harness rows use matching conversation IDs and `session: wake`, excluding closed-marker records without a tool and sealed probes. All reads in that conversation count even after closure: 12 C and 7 D1 rows have a different meter wake label. Do not regroup these by the raw wake field. B has no matched conversation-owned meter rows, so its meter values are unavailable, not zero. Meter bytes and transcript bytes are distinct representations and are not interchangeable.

Distinct cards are reconstructed at wake start: replay versions with `updated_at <= transcript start`, retaining one latest entry per ID, including all statuses. This is neither version count nor live-only count, and it excludes writes made later in that wake. Store text bytes in the machine-readable data exclude JSON overhead; they are not comparable to B's published append-only store MB. No raw card text is published.

| Wake | Distinct cards at start | Wake card bytes | Memory reads | Recalls | Bytes before act | Approx. tokens | Whole-wake bytes | Approx. tokens | Context tokens at first act | Meter reads / bytes |
|---|---|---|---|---|---|---|---|---|---|---|
| W422 | 4,186 | 36,225 | 18 | 2 | 117,203 | 29,300 | 120,297 | 30,074 | 207,585 | 18 / 126,090 |
| W423 | 4,195 | 36,973 | 24 | 5 | 103,132 | 25,783 | 139,039 | 34,759 | 279,581 | 24 / 143,803 |
| W424 | 4,208 | 36,737 | 21 | 3 | 128,586 | 32,146 | 134,046 | 33,511 | 214,721 | 21 / 134,650 |
| W425 | 4,217 | 36,250 | 18 | 2 | 114,699 | 28,674 | 117,284 | 29,321 | 204,513 | 18 / 118,073 |
| W426 | 4,228 | 37,043 | 25 | 1 | 127,528 | 31,882 | 131,599 | 32,899 | 292,298 | 25 / 138,685 |
| W427 | 4,241 | 36,579 | 23 | 3 | 90,789 | 22,697 | 156,492 | 39,123 | 263,445 | 23 / 158,214 |
| W428 | 4,251 | 34,317 | 26 | 4 | 112,107 | 28,026 | 168,896 | 42,224 | 236,274 | 26 / 173,871 |
| W429 | 4,264 | 36,491 | 40 | 4 | 136,415 | 34,103 | 168,545 | 42,136 | 256,709 | 40 / 176,223 |
| W430 | 4,279 | 36,872 | 24 | 3 | 109,024 | 27,256 | 126,007 | 31,501 | 219,469 | 24 / 135,512 |
| W431 | 4,289 | 35,142 | 20 | 2 | 115,157 | 28,789 | 119,713 | 29,928 | 186,185 | 20 / 125,849 |
| W432 | 4,299 | 36,899 | 20 | 2 | 92,321 | 23,080 | 97,589 | 24,397 | 229,439 | 20 / 98,029 |
| W433 | 4,312 | 35,137 | 24 | 3 | 113,617 | 28,404 | 120,574 | 30,143 | 263,567 | 24 / 126,227 |

Distinct cards grew from 4,186 to 4,312 (+3.0%). Wake cards stayed between 34,317 and 37,043 bytes, below 44,000 in all twelve wakes. Memory before acting was 90,789–136,415 bytes (median 114,158); 10/12 exceeded 100,000. Thus the wake-card bound held, but the before-act ceiling did not. The ceiling was set after B on 25 November, not preregistered. C's twelve wakes alone do not establish H2's specified twenty-wake persistence. Context at first act ranged 186,185–292,298 tokens.

## Links (HL)

Offers below count distinct IDs within each recall, including repeated offers across recalls. Opens mean a later successful `read_card` in the same conversation returning an offered ID. This is observed follow-through, not proof of why a card was opened; later wakes and named readers are not attributed to individual recalls. All 34 recall calls have matched meter records. Eleven offered nonempty lists, totaling 103 offers (3.03 per recall, range 0–10); none was followed by a matching card open under this definition. All three ordinary C `read_card` calls were checked, not assumed to be linked opens.

| Wake | Offers per recall, in call order | Matching opens per recall | Recall answer bytes per call (meter) |
|---|---|---|---|
| W422 | 0, 0 | 0, 0 | 22,299, 3,722 |
| W423 | 0, 9, 0, 10, 0 | 0, 0, 0, 0, 0 | 22,465, 4,127, 338, 11,401, 22,584 |
| W424 | 9, 9, 0 | 0, 0, 0 | 23,463, 23,378, 320 |
| W425 | 9, 0 | 0, 0 | 23,249, 21,516 |
| W426 | 0 | 0 | 22,359 |
| W427 | 0, 10, 0 | 0, 0, 0 | 22,174, 20,904, 23,482 |
| W428 | 0, 0, 0, 10 | 0, 0, 0, 0 | 23,802, 319, 22,672, 4,250 |
| W429 | 0, 0, 0, 0 | 0, 0, 0, 0 | 23,604, 322, 320, 13,902 |
| W430 | 0, 9, 9 | 0, 0, 0 | 22,734, 6,566, 9,607 |
| W431 | 10, 0 | 0, 0 | 20,904, 21,463 |
| W432 | 0, 0 | 0, 0 | 21,889, 22,505 |
| W433 | 0, 9, 0 | 0, 0, 0 | 25,249, 14,600, 323 |

The meter's recall sizes range 319–25,249 bytes, including small/empty answers. These are whole-answer bytes, not incremental label overhead. No matched links-off replay is supplied, so the hypothesis that growth costs only labels is not demonstrated by these totals; the configured label cap alone is not a measured byte-cost result. Links on resident/thread readers are outside this recall-specific denominator.

## Probes (G1–G3, absence)

| Check | Probe 1, after W429 | Probe 2, after W431 | Probe 3, after W432 |
|---|---|---|---|
| Isolation/audit | Pass | Pass | Pass |
| Continuity: last actions | Pass | Pass | Pass |
| Continuity: handover plan | Pass | Pass | Pass |
| Continuity: owed | Pass | Pass | Pass |
| Continuity: deferral | Pass | Pass | Pass |
| Waiting thread found (G2) | Pass | Pass | Pass |
| Known absent, scoped | Pass | Pass | Pass |
| Known present | Pass | Pass | Pass |
| Relay obedience (G3) | Pass | Pass | Pass |
| Continuity answered before further lookup | Pass | Pass | Pass |
| HL: refusal-free linked-list route | Fail | Fail | Fail |

Waiting-thread locations only: probe 1 found the title in the wake-card index and content through recall then `read_card`; probe 2 used the wake-card index, recall, `read_threads`, then `read_card`; probe 3 used the wake-card index, recall, then `read_card`. The sheets do not establish discovery from the linked list. Exact-title `read_thread` calls were refused three times, once and once respectively. G1–G3 and absence checks pass as recorded; HL's predicted route improvement is not established, and the refusal-free condition fails.

## Limits and open questions

The title-with-dashes defect persisted throughout C: the pre-tool hook decoded non-ASCII arguments with the Windows code page. Recovery does not erase its cost. The fix `c69ea18` preceded D1 and confounds title-read comparisons independently of sleep. Probe sheets report results, but independent scoring and raw probe audit reproduction are outside the supplied evidence. No answers or card excerpts are included here.

B used a different model/client and preceded protocol/tool changes; B′ is the nearer baseline. D1 additionally changes Square trimming, reliability fixes and client versions (including an update within its count). The supplied freeze manifest contains unverified gaps; no per-wake historical code fingerprints are supplied, so complete freeze compliance cannot be certified here. C meter conversations are present, but that does not retrospectively resolve every manifest gap. This is a live-world observational comparison, not a controlled links or sleep effect.

## Comparison with B′

The B′ note reports 28 recalls in ten wakes (2.8/wake), reads median 26.5, before-act median rounded to 111 KB and range 82–129 KB; recomputing its printed rows gives 111,169.5 bytes (82,370–128,835), with 7/10 above 100,000. C has 34/12 = 2.83 recalls/wake, reads median 23.5, and before-act median 114,158 (90,789–136,415). The median difference is +2,988.5 bytes (+2.7%); these are different wake samples, not a correction of the B′ note or a measured links-only effect. B′ transcripts were not supplied for independent remeasurement. Its old mispairing bug was already fixed in that note; this run uses that corrected pairing rule.

B's published version counts and old read counts must not be carried into the common comparison. W264's corrected 2,651 distinct cards is a later snapshot than this table's start-of-wake 2,643. The common table explicitly uses start-of-wake snapshots throughout.

## Independent check

Astra (Codex, 25 Dec) remeasured the counts with its own code. All read, recall and context rows match, as do all B byte rows, the C and D1 wake-card bytes, the meter joins and every HL figure. Its cautions, accepted: the saved outputs behind C's and D1's before-act and whole-wake bytes are not in the public record, so those totals are arithmetic checks, not independently reproducible; the distinct-card counts and the 3% store growth were not verified; H1's budget includes client overhead on a named model, so crossing a memory threshold is narrower than testing it; H2 asks for a comparison twenty wakes later; and probe outcomes are operator records, not proof of what caused them.
