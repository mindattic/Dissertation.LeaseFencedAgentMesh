# Mesh Network Orchestration

*Subtitle (draft, to be settled): Coordinating Autonomous AI Coding Agents Across Personal Machines with a Single Serialized Writer*

# Abstract

*Placeholder (DNHA-T52). To be written when Chapters 1 to 10 are drafted.*

TODO: the problem (one owner's agents outgrow one machine), the system model (a mesh of the owner's own machines around one source of truth for the plan), the coordination design (leases, fencing tokens and one serialized writer instead of consensus), membership and failure, pacing against model-account ceilings, security on an overlay network, the evaluation design, and what is claimed and not claimed.

**Keywords:** TODO

# Statement on Authorship and Method

TODO: as in the sibling dissertations: written with a language model under the verification rule (no source cited as checked unless it was; levels recorded in Appendix A).

# Relation to Vision Down, Build Up

This dissertation began as Chapter 6 of *Vision Down, Build Up* (Nested Hierarchy Abstraction), "Hardware Is a Level Too" (DNHA-T50), and was moved here when that work was refocused on nested ticket hierarchies (DNHA-T54). It takes the plan's hierarchy and its smallest unit of work, the task one agent can complete in one session, as given, and studies the machines, sessions and agents that execute it.

# Supplementary Data

| Label | Content | Location |
|---|---|---|
| S6 | The mesh design record, with its decisions, rejected alternatives and "Built so far" | MindAttic.Orchestrator `docs/MESH_ARCHITECTURE.md` |
| S7 | The work-unit rule (only leaves are worked; a task fits a token budget) and the run costs that motivated it | MindAttic.Orchestrator |
| S8 | The mesh build status and definition of done, 2 December 2026 | workspace `docs/plans/mesh-build-status.md` |

The labels are kept as they were in *Vision Down, Build Up* so that the moved text's citations still resolve; they are renumbered in the drafting pass (TODO).
