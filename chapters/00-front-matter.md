# Lease-Fenced Agent Mesh

*Subtitle (draft, to be settled): Coordinating Autonomous AI Coding Agents Across Personal Machines with a Single Serialized Writer*

# Abstract

One person directing many language-model coding agents soon outgrows one machine: memory caps the sessions a computer can host, and each model account's usage window caps what it can spend. This dissertation studies how a single owner's personal machines can be made to act as one application, a *lease-fenced agent mesh*, around one serialised writer. It argues that the execution capacity of an agent-built portfolio is itself a nested hierarchy (mesh, node, session, agent) that mirrors the plan's hierarchy of epics, features, stories and tasks, and that the two meet only at the leaf, where a task is whatever one agent can hold and the plan never names a machine. Given units of work decomposed that way, the dissertation argues that established mechanisms suffice in place of consensus: claims held as leases, fencing tokens that refuse a stale holder's close, one database that serialises every claim, membership judged only by an observer that is still connected, and a shared table from which every machine computes the same pace against each account's ceiling. A peer transport with the mesh's own certificates keeps network membership from serving as a credential, and the operator's interface is replicated through the same writer so that every window on every machine shows one application, each keeping only its own selection. The case is the orchestration tool of one software portfolio, built as the dissertation was written. A first, exploratory run on two machines on different networks and accounts (11 December 2026) found their replicated interface state identical and terminal text crossing between them in a median of 12 to 13 ms, after four faults beneath the design, in key storage, firewall prompts, an overlay adapter's packet size and a transport's stream limit, were found and fixed. The central claims, one live holder across machines, safe behaviour through outages, and pacing near a cutoff, are designed and built but not yet measured; the dissertation states them with the pre-registered run that will test them.

**Keywords:** distributed coordination; leases; fencing tokens; single serialised writer; AI coding agents; large language models; peer-to-peer mesh; replicated interface state; QUIC; nested hierarchy abstraction

# Statement on Authorship and Method

This dissertation was written by language-model agents under the direction of the owner of the software portfolio it studies, who plays the Visionary in the case it reports. The owner supplied the question and the vision, set the requirements the mesh was built to (among them that every window on every machine be one application), approved each change to the machines on which it was tested, and holds the final sign-off. Agent sessions wrote the design record, the code and the chapters, and took the measurements of Section 8.2 with the system's own checks. Chapter 9 records what this cannot show, above all that the designer is the system: the agents that wrote the design also built it, measured it and described it here.

No source is cited as checked unless it was. Every cited work is recorded in the verification ledger (Appendix A) at the level at which it was read: full text, abstract or publisher page, or record located. Claims rest only on what was read at that level, and quotations appear only where the exact text was seen.

# Relation to Vision Down, Build Up

This dissertation began as Chapter 6 of *Vision Down, Build Up* (Nested Hierarchy Abstraction), "Hardware Is a Level Too" (DNHA-T50), and was moved here when that work was refocused on nested ticket hierarchies (DNHA-T54). It takes the plan's hierarchy and its smallest unit of work, the task one agent can complete in one session, as given, and studies the machines, sessions and agents that execute it.

# Supplementary Data

| Label | Content | Location |
|---|---|---|
| S6 | The mesh design record, with its decisions, rejected alternatives and "Built so far" | MindAttic.Orchestrator `docs/MESH_ARCHITECTURE.md` |
| S7 | The work-unit rule (only leaves are worked; a task fits a token budget) and the run costs that motivated it | MindAttic.Orchestrator |
| S8 | The mesh build status and definition of done, 2 December 2026 | workspace `docs/plans/mesh-build-status.md` |

The labels are kept as they were in *Vision Down, Build Up* so that the moved text's citations still resolve; they are renumbered in the drafting pass (TODO).
