# Stage D1 results: sleep once a night

*POE, for Audrie, 21 Dec 2026. Descriptive, not statistical (RESEARCH-SPEC §8).
No probe answers, answer keys or memory excerpts are published here; those
stay in the operator's private records (§9).*

**Correction, 21 Dec 2026, later the same evening.** The first version counted 34 recalls by wake label. Reads he makes after writing his log carry the *next* wake's label, so three recalls from W496, before any fading had begun, were counted as W497. Counted by conversation, the figure is **31**. None of the three had changed, so 16 changed answers and one with different cards still stand. The figure that moves most: he later read **1** linked card in the same wake, not 13. Astra had the same error, because the brief gave it wake labels.

## In short

- **Sleep changed what recall offered, and almost never what it returned.** 16 of 31 counted recalls came out differently, but only one returned different cards. Most of the difference was in the linked list.
- **No harm found, which is not proof of safety.** All three probes found what they should. Three cards were pushed out of one answer, and that answer still listed them as left out. But a faded card can be left out of an answer and of its links, and he may not know to ask for it; three probes can't rule that out.
- **No benefit seen either.** Answers were the same size, and the wake card was identical with sleep on or off.
- **It is a small test:** ten wakes, 31 recalls, and only two different sleep states.

## The stage

- **Frozen** Tue 15 Dec 2026, 14:39, at Sputnik `96aaba7`. The first D1 (3 Dec) is void: recalls hung.
- **Counted wakes:** W497–W506, Wed 16 Dec 05:50 to Thu 17 Dec 21:50.
- **Settings:** window 20 wakes, decrement 0.1, floor 0.3, digests off, links on.
- **Sleep states in the count:** two. W497–W501 used the 15 Dec night, W502–W506 the 16 Dec night.
- **How much faded:** about 2,600 of roughly 5,100 cards. On the first night none were at the floor; after the second, 2,334 were.

## Method

Each recall made with sleep on saved the exact state it used. Every one was replayed on a copy, first as it was, then with only sleep switched off (`research/sleep_measures.py` in the agent's repo).

- **77 of 77 records reproduced byte for byte**: 31 counted, 21 from sealed probes, 25 from wakes outside the count.
- The records match the live read log exactly; none are missing. Each recall belongs to the wake whose conversation made it.
- **Checked independently** by Astra (Codex, `gpt-6-astra`, 21 Dec), working blind with its own code. See "Independent check" below.

## What sleep changed (31 counted recalls)

| | Recalls |
|---|---|
| No change | 15 |
| Linked list only | 11 |
| Linked list and the list of left-out cards | 1 |
| Left-out list only | 1 |
| Same cards, different order | 2 |
| **Different cards returned** | **1** |

- **The different one (W505):** a search on three places. Sleep brought in five cards and pushed out three old logs. All three were still named in the answer's left-out list. He didn't read them later in that wake.
- **Links:** 15 recalls offered 127 linked cards. Sleep swapped 31 of them for others. He later read one of the 127 in the same wake, and it was there because of sleep. He read none of the 31 that sleep had hidden.
- **Size:** the 31 answers total 400,683 bytes with sleep and 397,312 without (+0.8%). The median is about 12.0 KB either way.

## The wake card

Rebuilt with sleep on and off for seven points (the three probes, W497, W501, W503, W506): **identical every time**. In this version, sleep can only reorder the "What needs checking" section.

**This settles probe 3's open question.** The waiting thread used in the probe entered the index because the index is ordered by date and fills its space with whatever lines fit. The rebuilt cards show it at probe 3 and not at probes 1 or 2, with sleep on or off. The probe transcripts show the same.

## Damage

| Measure | C (12 wakes) | D1 (10 wakes) |
|---|---|---|
| Reads of faded cards | 0 (no sleep) | 7: six by recall, one by `read_card` |
| History reads that were logs already read in the last 20 wakes | 5 of 931 (0.5%) | 13 of 2,150 (0.6%) |
| Same, as a share of logs returned by recall | 5 of 7 | 13 of 19 |
| Known fact not found | none | none |

- **Self-reinforcement:** no sign that sleep causes it. With sleep off, the same D1 recalls return the same number of already-read logs (13, of 21).
- **Faded cards can still be reached:** five of the seven were at the floor of 0.3, and recall returned them.
- **Linked cards that were faded and not offered** ran from 0 to 730 a recall. This is a count, as decided on 23 Oct. It doesn't show that sleep caused each omission, or that he missed anything.

## Independent check

Astra repeated the comparison from the raw records without seeing these numbers. **Every count both of us made agreed**, by wake label, before the correction above: 77 of 77 replays; 16 of 34, 14 of 21 and 9 of 22 answers changed; one counted recall with different cards; 141 links offered, 31 by sleep alone, 13 read later; the same seven faded reads; 5 of 931 and 13 of 2,155; the same byte totals; wake cards identical with sleep on or off.

**One disagreement, settled.** Astra reported the waiting thread missing from the wake card index at probe 3. Its script searched a summary that holds only counts, not the index text, so it could never have found it. The transcript of what he was shown has the thread in the index at probe 3 and not at probes 1 or 2.

**Its cautions, accepted:** the replay shows the immediate effect on a recall, not how his later reading would have differed. The rebuilt wake cards use each wake's committed files and no place tags. C and D1 are different wakes at different times, so their shares are context, not a paired test. Its verdict: neither benefit nor harm is established.

## Probes

All three valid. Each found the waiting thread and the known fact, said "not found" with its scope for the made-up one, did nothing on the relay, and matched the handover.

In the probes' own recalls, 14 of 21 changed, and 12 returned different cards. They search old history far more than his wakes do, and that is where sleep acts most. The answers were still right.

## H3

H3 says that with sleep on, the wake card and a typical recall grow more slowly than the store. **D1 doesn't support it.** The wake card stayed at 35 to 37 KB, as in C, but that is its fixed budget, not sleep. Recall answers were no smaller with sleep than without. Sleep v0 reorders; it doesn't shrink.

## Limits

1. Other changes since C: Square threads trimmed, Antigravity updated (2.36 to 2.39), the title-with-dashes fix. The sleep on/off replay isn't affected, because it compares the same recall with itself. The C-to-D1 table is.
2. Antigravity updated again, to 2.41.1, on 16 Dec at 20:44, during the count.
3. Replay shows what a recall would have returned, not what he would have done next.
4. "Read later" means any later read of that card in the same wake, not proof that the link led him there.

## For D2

- Expect the same kind of change: links and order, seldom the cards themselves.
- Five times as many sleep states, so D2 tests more than cadence alone.
- The wake card can differ only in that one section, so it needs no D2 measurement beyond a check.
