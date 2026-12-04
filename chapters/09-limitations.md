# Chapter 9: Limitations

> **Draft, moved material.** The text below was moved from *Vision Down, Build Up* (Nested Hierarchy Abstraction), former Chapter 6 "Hardware Is a Level Too" (DNHA-T50), by DNHA-T54/DNHA-T52 on 3 December 2026, with its sources (Appendix A, Section A.1). Its headings and its references to its own sections are renumbered for this manuscript (DNHA-T52). "VDBU Section N.N" and "VDBU Chapter N" name *Vision Down, Build Up* (VDBU), which sets out Nested Hierarchy Abstraction (NHA); a bare "Section N.N" or "Chapter N" names this manuscript. Sources marked S1 to S8 are the supplementary data of that manuscript; S6 and S8 (the mesh design record and build status) become this manuscript's own primary sources.

## 9.1 Threats and limits

**The single shared server.** The design concentrates every claim and every ticket write in one database on one rented machine, reached over the public internet beneath the private overlay. If the machine or the link fails, the whole mesh stops taking new work, on every node at once (S6, section f). The design states the cost and chooses it, and its open questions include whether an outage of an hour or more is acceptable without a second, warm server (S6, "New open questions", 3). Until the backups and the restore drill are built and run, the recovery time is a design figure, not a measured one.

**Contention on the main line.** Claims with one live holder per ticket generation keep two agents off one task, but not off one file. Two tasks under different stories may touch the same file, and on one machine the commit gate of VDBU Section 4.9 sees both agents in one checkout and refuses the collision. Across machines no gate sees both: each machine has its own checkout, and the only arbiter is the merge at push time. The protection is the plan's: disjoint siblings and explicit requirements are what keep concurrent tasks off the same files, and the more nodes work one repository at once, the more those planning conditions carry. Commits from a stale holder are a second source of contention (Section 4.1). The rate of rejected pushes and merge conflicts across machines is not yet known.

**Accounts as the ceiling.** The design moves the ceiling from hardware to accounts. That is its aim, but it also means that adding machines past the point at which every account's windows are spent adds nothing, and that the ceiling depends on terms of service and usage limits that the Visionary does not control. Cluster-wide pacing, which keeps the sum of an account's spending across machines below its cutoff, is not yet built; until it is, two machines running one account can together overshoot a limit that each alone respects (S6, section d).

**The serial fraction is the Visionary.** Section 3.3.2 argued that once hardware stops binding, the Visionary's approvals and sign-offs do. The mesh therefore sharpens the finding of VDBU Section 9.4 rather than resolving it: a hierarchy that can build faster than its one human source can approve moves the bottleneck to the source.

**Leases and the lid.** The grace period trades a delayed requeue for the avoidance of duplicate work. A laptop closed mid-task holds its task for up to about forty minutes (what remains of a ten-minute lease, then a thirty-minute grace) before any other machine may take it. Whether those defaults are right is an empirical question the design leaves to measurement; all are settings, and the Visionary kept them as starting values (S6, "Owner decisions", 3).

**The claim that the hierarchies mirror.** The correspondence of Section 3.2 is argued, not measured. It could fail in ways the case would show: if placement had to know about the plan's structure (for example, if siblings had to be placed on one machine to avoid collisions), the plan would in effect name the hardware and the vocabulary condition across views would not hold; and if accounts, which cross the tree, came to dominate every placement decision, the capacity hierarchy would be better described as a pool of accounts than as a tree of machines.

**Restores rewind the fencing counters.** The generation numbers that fence a close live in the claim table, which a restore from backup rewinds. A stale holder whose generation was re-granted in the lost window could match again (Chapter 4, Section 4.3; Chapter 2, Section 2.1). A restore epoch is the planned remedy and is not built.

**Only the close is fenced.** Git pushes, commits, the `dump_commit` push and the work itself are not, and the commit gate fails open on timeout (Chapter 4, Section 4.3). The exposure is the overlap that the repository merge settles.

**Two databases, one restore.** The two shared databases are backed up and restored independently. Consistency between them after a restore needs marked transactions under full or bulk-logged recovery, and the restore drill compares only row counts (Chapter 2, Section 2.10).

**Recovery point and restore testing.** The nightly pull is the only copy, so the recovery point is up to 24 hours, though the architecture promised frequent log backups. `RESTORE VERIFYONLY ... WITH CHECKSUM` "does not attempt to verify the structure of the data", and the restore was tested once, not routinely (Chapter 2, Section 2.10).

**Heartbeats and leases measure the daemon.** A lost heartbeat cannot separate a dead node from one cut off from the database, and a lease is renewed by the daemon, so a hung session under a live daemon holds its ticket indefinitely (Chapter 2, Sections 2.1 and 2.4). Claim retries after an ambiguous timeout are not idempotent.

**The offline pacing margin is a constant.** The three-point margin does not scale with the burn rate or the staleness of readings (Chapter 6, Section 6.2).

**Security at the database.** The database connection does not authenticate the server, and a machine's password is held in plain text until the machine is removed (Chapter 7, Section 7.2).

**No published precedent.** No peer-reviewed study was found that applies leases with fencing tokens, or pacing of a usage quota across machines, to fleets of coding agents (Chapter 2, Section 2.11). The design is classical practice applied to a new setting, and the claim that it suffices rests on the reasoning of Chapters 3 and 4 and not on published evidence. The search was bounded, and the absence is not proof.

**The hardening is planned, not done.** The tickets M.ORCH-T2631 to M.ORCH-T2641 are the planned response to the gaps above. Until they are built and measured, every gap in this chapter is open.

**The designer is the system.** The design record was written by agents of the kind it schedules, under the same Visionary, in one day, and this chapter was written by the same kind of agent from that record. The threats of VDBU Section 10.1 apply in full, and nothing here has been examined by anyone outside the case.
