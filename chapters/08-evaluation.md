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

TODO: the pre-registration for the two-machine acceptance run, written before any result.
