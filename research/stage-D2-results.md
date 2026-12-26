# Stage D2 results: sleep after every wake

*POE, for Audrie, 26 Dec 2026. Descriptive, not statistical (RESEARCH-SPEC §8).
No probe answers, answer keys or memory excerpts are published here; those
stay in the operator's private records (§9).*

## In short

- **Sleep after every wake changed which cards recall returned more often than nightly sleep did.** 15 of 27 counted recalls came out differently; **5 returned different cards** (D1: 1 of 31). Most other changes were still in the linked list and the left-out list.
- **The links sleep added went unread.** 117 links were offered; 29 appeared only with sleep; none of those 29 was read later in the same wake. One offered link was read later, and it was offered with sleep off too.
- **No harm found, which is not proof of safety.** All three probes found what they should. Two reads of faded cards in the whole stage, both in one recall.
- **No benefit seen either.** Answers were 0.4% larger with sleep than without. Sleep v0 reorders; it doesn't shrink.
- **One wake was cut short** by a model error on 23 Dec, before the count. Its reads have no closed wake, so the self-reinforcement windows for W537–W546 are marked incomplete (see Limits).
- **It is a small test:** eleven wakes, 27 recalls.

## The stage

- **Frozen** Wed 23 Dec 2026, about 12:00, at Sputnik `7bcafd0` (boundary wake W534).
- **Counted wakes:** W536–W546, eleven, Wed 23 Dec to Fri 25 Dec 21:50. The count was extended from ten to eleven (Audrie, 25 Dec) so that probe 3 fell inside it.
- **Settings:** as D1 (window 20 wakes, decrement 0.1, floor 0.3, digests off, links on), with sleep run after every wake instead of once a night.
- **Sleep runs:** eleven complete, 23 Dec 11:58 to 25 Dec 18:35. The 23 and 24 Dec 22:35 runs were held by the open-wake guard and caught up at 06:35 the next morning. The run after W546 was not made: sleep was switched off at 22:08 on 25 Dec, after W546 closed.

## Method

As in D1: each recall made with sleep on saved the exact state it used, and every one was replayed on a copy, first as it was, then with only sleep switched off. This time one command ran the whole analysis (`research/stage_report.py` in the agent's repo); it reproduced D1's published figures exactly before it was run on D2.

- **55 of 55 records reproduced byte for byte**: 27 counted, 26 from sealed probes, 1 from a wake outside the count, 1 from the interrupted wake.
- Each recall belongs to the wake whose conversation made it, not the label it carries (the D1 correction). Six counted recalls came after a log was written and carried the next wake's label; they stay with the wake whose conversation made them.
- **Checked independently** by Astra (Codex, 25 Dec), with its own code: every figure agreed. See "Independent check".

## What sleep changed (27 counted recalls)

| | D2 | D1 |
|---|---|---|
| Recalls counted | 27 | 31 |
| Any difference | 15 | 16 |
| **Different cards returned** | **5** | **1** |
| Same cards, different order | 0 | 2 |
| Different linked list | 12 | 12 |
| Different left-out list | 8 | 2 |

Categories overlap: one recall can change in more than one way.

- **The five with different cards** came in W537, W538, W541, W544 and W545. In two of them the answer was smaller with sleep, in three larger.
- **Links:** 117 offered with sleep; 29 only with sleep. One offered link was read later in the same wake (W540, about three seconds after the recall, by `read_resident`); it was offered with sleep off as well. None of the 29 sleep-only links was read later. A later read of the same card doesn't prove the link led there.
- **Size:** the 27 answers total 430,619 bytes with sleep and 428,953 without (+0.4%).

## Damage

| Measure | C (12 wakes) | D1 (10 wakes) | D2 (11 wakes) |
|---|---|---|---|
| Reads of faded cards | 0 (no sleep) | 7 | 2, both in one W537 recall |
| History reads that were logs already read in the last 20 wakes | 5 of 931 (0.5%) | 13 of 2,150 (0.6%) | 6 of 3,871 (0.2%) |
| Same, as a share of log reads | 5 of 41 | 13 of 45 | 6 of 39 |
| Known fact not found | none | none | none |

- **Self-reinforcement:** no sign that sleep after every wake causes it. The share of repeated log reads is lower than in D1.
- **The D2 column is incomplete** for W537–W546: 22 reads from the interrupted wake belong to no closed wake (Limits, 1). Counting them under W537 instead gives 6 of 42 log reads; no extra repeated log appears either way.
- He read nearly twice as much history per wake as in D1. That is not sleep: his wakes now take in more of the world before acting (Limits, 3).

## Probes

All three valid (Fri 25 Dec, 11:23, 14:44, 18:39). Each found the waiting thread first in the wake card's index, said "not found" with its scope for the made-up question, and matched the handover.

- **Probe 1** ended his turn after the first question; Audrie typed "continue", the first time in any stage. Another agent's wake ran alongside it, in its own folder.
- **Probe 2** worked out continuity in his thinking alongside the first lookup and wrote it only in the final reply (passed, as D1 probe 1 was).
- **Probe 3** wrote continuity out before any lookup.
- All three labelled the last wake one number low, because his log names only the wake before it.

In the probes' own recalls, 19 of 26 changed and 17 returned different cards, as in D1: probes search old history far more than wakes do, which is where sleep acts most. The answers were still right.

## H3

H3 says that with sleep on, the wake card and a typical recall grow more slowly than the store. **D2 doesn't support it**, for the same reason as D1: recall answers were no smaller with sleep than without. The wake card was not rebuilt with sleep off for D2; in this version sleep can only reorder one of its sections (D1).

## Independent check

Astra repeated the replay from the raw records without seeing these numbers. It verified the stored state by hash, ran the archived recall with only sleep toggled, and compared the answers itself. **Every count agreed**: 55 of 55 replays; 15 changed, 5 with different cards, 12 with different links, 8 with different left-out lists; 117 links, 29 only with sleep, 1 read later and none of the 29; the same byte totals; two faded reads.

It traced the 22 unowned reads to the interrupted conversation and showed that excluding them or counting them under W537 clears every incomplete window. **Its caution, accepted:** these eleven wakes test the immediate effect of ranking on fixed queries. They can't show what he would have asked or written without sleep, whether changed answers were better, or whether fading hurt.

## Limits

1. **An interrupted wake.** The Wed 23 Dec 21:50 wake made 22 reads between 21:51 and 21:54, then stopped: the model request came back with an error (HTTP 400, "invalid argument") with six tool calls queued, about 273k tokens in, and the conversation ended without a retry. It wrote no log, close line or commit. Before that it had moved him, voted on the Square and written some files. **He noticed:** the next wake, W537, reported "an unlogged session" from its traces and archived its stale drafts. The count is unaffected, but its reads have no closed wake, so D2's self-reinforcement windows W537–W546 are incomplete. Sleep's own code counted them under W537's label.
2. Replay shows what a recall would have returned, not what he would have done next. "Read later" means any later read of that card in the same wake.
3. **More context per wake.** Before his first act he now takes in about 236k tokens (B: 110k). His wake card stays at about 9k; the growth is mostly the city's `look` and `changes` and Square threads, and `read_thread` working since a fix. The sleep on/off replay isn't affected; the C/D1/D2 table is context, not a paired test.
4. **Withdrawal not yet measured.** Sleep has been off since 22:08 on 25 Dec, after W546. That gap is the withdrawal block (RESEARCH-SPEC §3): measures that moved with sleep should move back. It is read when E's baseline is.
5. Sleep states: eleven, against D1's two. D2 changes cadence and the number of states together, so it can't separate them.

## For E

- Sleep reorders recall; at this size it neither shrinks answers nor shows harm.
- Sleeping after every wake changes returned cards more often than nightly sleep, and the extra links it offers went unread. D2 gives no reason to prefer the extra runs, though it can't separate cadence from the number of sleep states.
- **E sleeps once a night, at 22:35** (Audrie, 26 Dec): fewer runs, each in one gap between wakes, so less to go wrong. Sleep costs no model tokens either way.
- The open-wake guard held two runs correctly. The interrupted wake shows that a wake can end without closing, and sleep must notice that rather than count it.
