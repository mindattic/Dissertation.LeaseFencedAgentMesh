# Lease-Fenced Agent Mesh

*Working title; the name is still open.*

A dissertation on coordinating LLM coding agents across several machines that share nothing but one store. Every unit of work is claimed through a time-limited lease, and each claim carries a generation number. That number fences a holder whose lease has lapsed: it can no longer close the work or land its code. The machines pair directly over a private network, so their operators can see and drive each other's agent sessions.

The method is architecture agnostic. MindAttic.Orchestrator's mesh appears only as the case study. The companion manuscript, Dissertation.NestedHierarchyAbstraction, covers how work is planned and built. This one covers how several machines share that work safely.

- `chapters/`: the manuscript.
- `docs/SPEC.md`: what the dissertation argues and how it will be evaluated.
- `docs/RESEARCH_LOG.md`: dated findings from the running system, cited as a data appendix.
- `references/`: sources and the verification ledger.

Export it with `scripts/export.ps1`, which uses Dissertation.Tools.
