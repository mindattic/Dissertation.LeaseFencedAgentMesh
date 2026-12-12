# Chapter 8: Evaluation

> **Draft, moved material.** The text below was moved from *Vision Down, Build Up* (Nested Hierarchy Abstraction), former Chapter 6 "Hardware Is a Level Too" (DNHA-T50), by DNHA-T54/DNHA-T52 on 3 December 2026, with its sources (Appendix A, Section A.1). Its headings and its references to its own sections are renumbered for this manuscript (DNHA-T52). "VDBU Section N.N" and "VDBU Chapter N" name *Vision Down, Build Up* (VDBU), which sets out Nested Hierarchy Abstraction (NHA); a bare "Section N.N" or "Chapter N" names this manuscript. Sources marked S1 to S8 are the supplementary data of that manuscript; S6 and S8 (the mesh design record and build status) become this manuscript's own primary sources.

## 8.1 What will be measured

Neither pre-registration covers the mesh, and no result for it is claimed. The repository's practice is to register criteria and bars before the evidence exists (VDBU Sections 7.3 and 7.4), and the measures below are written so that they can be registered in that way before the two-machine acceptance run of the design record (S6, section h, steps 1 to 9). They are stated here as the plan, not as a registration.

**One live holder.** Over every claim made while two or more machines are active: the number of tasks held by two agents at once (the design's claim is zero), and the number of fenced closes refused, each traced to its cause.

**Throughput against its ceiling.** Leaves closed per hour per account, with one machine and with two, against each account's usage in the same hours, to test whether adding a machine raises throughput until the accounts, not the memory, bind.

**Outage behaviour.** With the database made unreachable from one machine: no claim granted and no ticket written by that machine during the outage; no claim requeued before the grace period after recovery; running agents and code pushes unaffected.

**Contention.** Rejected pushes and merge conflicts per landed commit, per repository, with one machine and with two, and the share traced to tasks whose files overlapped despite disjoint siblings.

**Pacing.** For every account run on two machines near its cutoff, whether the combined spending stopped at or below the cutoff.

**Joining.** Whether the setup script, run on a fresh machine, reaches a joined, working node with no manual step other than the sign-ins and approvals the design reserves to the Visionary, and whether running it again changes nothing.

**Correspondence.** The number of placements that needed knowledge of the plan's structure beyond a task's own requirements, which the vocabulary condition across views says should be none.

## 8.1.1 Pre-registration of the two-machine acceptance run (written 11 December 2026, before the run)

This section is fixed before the run. Its bars were set after the exploratory run of Section 8.2, which informed what is realistic but is not part of the evidence; any change to a bar after the run starts is reported as a deviation, with its reason.

**Set-up.** Two machines (the rig and the laptop of Section 8.2), each on the same build, on different networks, each with at least two command-line sessions under at least two model accounts, one account used on both machines. Both run the mesh's own transport with the overlay as fallback. At least two repositories have open tasks, some of whose files overlap.

**Procedure.** Five working sessions of at least two hours each, on different days. In each, both machines take work through their normal allocation, and the following are injected once each at a time chosen in advance by lot: (a) the laptop's network is cut for ten minutes; (b) the laptop sleeps for twenty minutes mid-task; (c) the shared database is made unreachable from the rig for ten minutes; (d) one machine's orchestrator is killed and restarted; (e) the operator sends a prompt and edits shared interface state from each machine's windows while the other machine is watched.

**Measures and bars.** Each is pass or fail; the run passes only if every one does.

| # | Measure | Bar |
|---|---|---|
| 1 | Tasks held by two live holders at once, over every claim in the run | 0 |
| 2 | Fenced closes, commits or pushes accepted from a stale generation | 0 (refusals are counted and each traced to its cause) |
| 3 | During (a) to (c): claims granted or ticket rows written by the cut-off machine | 0 |
| 4 | After (a) to (c): a task requeued before its lease plus grace expired | 0 |
| 5 | Pacing: the shared account's combined spending past its cutoff, in any window | none past the cutoff plus the offline margin of Section 6.2 |
| 6 | Interface state: keys differing between the machines' replicas, sampled every five minutes, excluding writes younger than 5 s | 0 at every sample |
| 7 | Interface latency: a change in one window seen in every window on both machines | median under 250 ms, 95th percentile under 1 s |
| 8 | Terminal mirroring: text typed on one machine seen on the other | median under 100 ms over at least 200 samples |
| 9 | Per-window state: a selection or open dialog in one window changing any other window | 0 occurrences |
| 10 | Peer link: share of the run the machines are linked (any path) | at least 99% outside the injected cuts |

**Reported, without a bar.** Leaves closed per hour per account with one machine and with two; rejected pushes and merge conflicts per landed commit; which transport path carried the link, and for how long; every fault found, whether in the design or beneath it.

**Analysis.** Measures 1 to 4 and 9 are counted from the claim table, the commit trailers and the interface's own event log; 5 from the shared burn table; 6 to 8 by the mesh's comparison and mirror checks; 10 from the gateways' link logs. Nothing is excluded after the fact except what this section excludes now.

## 8.2 First two-machine results (11 December 2026)

These results were not pre-registered, so they are reported as an exploratory run, not as the acceptance run of Section 8.1. Two Windows machines took part: the rig (SnowCrash) and a laptop (Omni), on different networks with the overlay relaying between them (a commercial VPN on the rig, Section 7.3), each running the same build, with CLIs signed in to different accounts on each. The mesh transport was set to prefer the mesh's own links with the overlay as the fallback.

**Shared interface state.** The rig read the laptop's replicated interface state over the mesh link and found it identical to its own: 2,305 keys at the same watermark (Chapter 10). The dashboards' window captures were not compared in this run.

**Two-way terminal mirroring.** Fifteen consecutive rounds of the mirror check, in which text typed into a CLI on one machine must appear, unchanged, in the other machine's view of it, and then the reverse, all passed. Text typed on the rig appeared on the laptop in a median of 12 ms (95th percentile 23 ms, maximum 29 ms) and its echo returned in a median of 15 ms (95th percentile 32 ms); from the laptop to the rig the medians were 13 ms and 17 ms (95th percentiles 32 and 35 ms). Whether that traffic rode the mesh link or the overlay's gateway path was not separated.

**Presence and mail.** A CLI started on the laptop under a second account appeared in the rig's live directory of agents, and mail sent from the rig was delivered into its mailbox across the mesh; it was not read during the run, because the receiving CLI reads its mail at its next prompt.

**The link itself.** During the run the link ran over the WebSocket fallback (Section 7.5), at a round trip of 56 to 154 ms through the overlay's relay; QUIC between the machines was shown to connect, at about 100 ms in each direction, only after the MTU fault was fixed. The first build that preferred QUIC then exposed one more fault: the dialling side accepted no streams opened by its peer (the platform's client default is none), so every QUIC link closed the instant it opened and the pair had no link at all for some minutes (M.ORCH-T4842). With that fixed, the link came up over QUIC on the direct path and held, with no drop in the minute it was watched; the mirror-check figures above were taken before that, so none of this section's latencies were measured over QUIC.

**Joining.** Bringing the laptop to the current build needed five fixes before an unattended update succeeded (missing sibling sources, a stale package pin, an unbuilt shared kit, packages absent from the local feed, and a firewall prompt answered by nobody), each now automated (M.ORCH-T4825, T4827, T4829, T4835). The measure of Section 8.1 ("no manual step other than the sign-ins and approvals") was therefore not met on this run; whether it is met on the next fresh machine is the test.
