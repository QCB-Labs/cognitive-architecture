# Common read table: B, C and D1

Measured with the supplied `ca/research/tools/measure_wakes.py`: every call retains its output slot, including non-MCP calls. Memory reads use its fixed 29-tool set; first act uses its four world-action definitions. These are operational definitions, not every possible memory reader or world mutation. Bytes are saved-output file sizes, or UTF-8 inline content with timestamp lines removed; approximate tokens are floor(bytes / 4). Client context is input plus cached tokens on the first-act step, not memory alone. KB means 1,000 bytes.

B supplies saved outputs locally. C and D1 supply flattened transcripts: `analyze.py` adapts only their layout and resolves missing saved-output references to their original local paths, reading file sizes only (117 references). It does not fetch anything. The same output-size rule is applied in all stages. Reproduction requires those referenced files; the supplied folder alone is insufficient. No missing output is treated as zero. The instrument's self-test passed and its doctored copy with saved outputs removed was refused; temporary test files stayed here.

Wakes are assigned chronologically within the specified stage ranges, with conversation IDs retained in `measurements.json`. Harness rows use matching conversation IDs and `session: wake`, excluding closed-marker records without a tool and sealed probes. All reads in that conversation count even after closure: 12 C and 7 D1 rows have a different meter wake label. Do not regroup these by the raw wake field. B has no matched conversation-owned meter rows, so its meter values are unavailable, not zero. Meter bytes and transcript bytes are distinct representations and are not interchangeable.

Distinct cards are reconstructed at wake start: replay versions with `updated_at <= transcript start`, retaining one latest entry per ID, including all statuses. This is neither version count nor live-only count, and it excludes writes made later in that wake. Store text bytes in the machine-readable data exclude JSON overhead; they are not comparable to B's published append-only store MB. No raw card text is published.

| Measure | B: W255–W264 | C: W422–W433 | D1: W497–W506 |
|---|---|---|---|
| Wake card bytes | 36,110.5 (35,573–36,764) | 36,535.0 (34,317–37,043) | 36,046.0 (35,224–37,113) |
| Memory reads | 14.5 (11–18) | 23.5 (18–40) | 25.0 (20–37) |
| Recalls | 0.0 (0–2) | 3.0 (1–5) | 3.0 (1–7) |
| Bytes before act | 89,752.0 (52,592–95,944) | 114,158.0 (90,789–136,415) | 153,839.5 (134,189–200,367) |
| Whole-wake bytes | 97,222.0 (54,246–191,713) | 128,803.0 (97,589–168,896) | 185,377.0 (156,938–252,123) |
| Context tokens at first act | 122,722.0 (88,126–163,236) | 232,856.5 (186,185–292,298) | 274,288.5 (198,039–377,511) |

Cells show median (minimum–maximum); unequal stage sizes are not pooled. B/C/D1 recall totals are 3/34/31. D1 is the rerun, not the void first attempt. All ten D1 wakes exceed 100,000 before-act bytes; all wake cards remain below 44,000. These changes do not isolate sleep effects. See the C draft for model, client, protocol and hook confounders.

## B per wake

| Wake | Distinct cards at start | Wake card bytes | Memory reads | Recalls | Bytes before act | Approx. tokens | Whole-wake bytes | Approx. tokens | Context tokens at first act | Meter reads / bytes |
|---|---|---|---|---|---|---|---|---|---|---|
| W255 | 2,532 | 35,910 | 13 | 0 | 92,544 | 23,136 | 95,094 | 23,773 | 126,023 | unavailable by conversation |
| W256 | 2,541 | 36,505 | 18 | 0 | 87,800 | 21,950 | 101,322 | 25,330 | 88,126 | unavailable by conversation |
| W257 | 2,557 | 36,056 | 15 | 0 | 54,606 | 13,651 | 142,922 | 35,730 | 143,313 | unavailable by conversation |
| W258 | 2,572 | 36,488 | 11 | 0 | 90,519 | 22,629 | 91,675 | 22,918 | 142,574 | unavailable by conversation |
| W259 | 2,587 | 36,584 | 17 | 0 | 92,431 | 23,107 | 129,572 | 32,393 | 119,421 | unavailable by conversation |
| W260 | 2,603 | 35,864 | 13 | 0 | 91,886 | 22,971 | 93,024 | 23,256 | 115,976 | unavailable by conversation |
| W261 | 2,615 | 36,116 | 16 | 2 | 62,472 | 15,618 | 191,713 | 47,928 | 100,172 | unavailable by conversation |
| W262 | 2,624 | 35,573 | 11 | 1 | 52,592 | 13,148 | 54,246 | 13,561 | 163,236 | unavailable by conversation |
| W263 | 2,632 | 36,105 | 16 | 0 | 88,985 | 22,246 | 96,554 | 24,138 | 116,188 | unavailable by conversation |
| W264 | 2,643 | 36,764 | 14 | 0 | 95,944 | 23,986 | 97,890 | 24,472 | 146,060 | unavailable by conversation |

## C per wake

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

## D1 per wake

| Wake | Distinct cards at start | Wake card bytes | Memory reads | Recalls | Bytes before act | Approx. tokens | Whole-wake bytes | Approx. tokens | Context tokens at first act | Meter reads / bytes |
|---|---|---|---|---|---|---|---|---|---|---|
| W497 | 5,059 | 35,309 | 28 | 3 | 134,189 | 33,547 | 170,838 | 42,709 | 294,877 | 28 / 178,415 |
| W498 | 5,071 | 37,113 | 21 | 1 | 134,847 | 33,711 | 157,564 | 39,391 | 198,039 | 21 / 156,094 |
| W499 | 5,083 | 35,224 | 21 | 2 | 148,746 | 37,186 | 156,938 | 39,234 | 226,225 | 21 / 157,604 |
| W500 | 5,093 | 36,667 | 32 | 3 | 194,402 | 48,600 | 252,123 | 63,030 | 313,486 | 32 / 252,591 |
| W501 | 5,102 | 35,564 | 37 | 7 | 200,367 | 50,091 | 237,875 | 59,468 | 259,245 | 37 / 255,614 |
| W502 | 5,117 | 35,515 | 24 | 1 | 154,939 | 38,734 | 161,354 | 40,338 | 377,511 | 24 / 162,013 |
| W503 | 5,126 | 35,439 | 28 | 5 | 192,098 | 48,024 | 196,065 | 49,016 | 309,109 | 28 / 208,662 |
| W504 | 5,145 | 36,960 | 22 | 3 | 173,162 | 43,290 | 206,395 | 51,598 | 225,143 | 22 / 212,527 |
| W505 | 5,153 | 36,528 | 26 | 2 | 152,740 | 38,185 | 196,253 | 49,063 | 289,332 | 26 / 203,630 |
| W506 | 5,161 | 36,725 | 20 | 4 | 144,052 | 36,013 | 174,689 | 43,672 | 242,476 | 20 / 173,401 |

The 8 December note on read size uses W434–W463, raw wake labels, and meter bytes, including recalls computed but not delivered in the void D1. Its 145 KB median is not a common-instrument result for these stages and is not substituted here.
