# Chapter 1: Introduction

## 1.1 The problem

One person can now direct many software agents at once. In the case this dissertation studies, a single owner, the Visionary, runs command-line coding agents built on large language models against one store of tickets: an epic is broken down into features, stories and tasks, and each task is small enough for one agent to finish and land as one commit in one session (*Vision Down, Build Up*, VDBU, Section 3.4.5). Once the plan is broken down that finely, the limit on how much gets built stops being the plan and becomes the machine. One computer can host only so many agent sessions before its memory runs out, and each model account can spend only so much before its usage window closes.

The obvious answer is more machines. The owner already has them: a desktop rig, a laptop, perhaps a small rented server. The difficulty is making several machines behave as one. Two agents on two machines must never take the same task. A machine that loses its network, sleeps, or crashes mid-task must not leave work stranded, and must not wake to close a task someone else has since finished. The spending of one account, used on several machines at once, must stay under that account's limit, though no single machine can see the total. And the person directing all this needs one view of it, not one per machine: what they open on the laptop should be what they left on the rig.

This dissertation calls the arrangement that solves these problems a *lease-fenced agent mesh*: many copies of one application, on the owner's own machines, acting as one by talking to each other constantly, around one serialised writer that settles every question of who holds what.

## 1.2 The approach

The approach is deliberately conservative. It invents no new consensus protocol. Every mechanism it uses is established practice from distributed systems: a single database that serialises every claim, so there is never a question of which machine's view wins (Chapter 4); claims held as *leases* that lapse unless renewed, so a dead holder's task comes back; a *fencing token*, the claim's generation number, carried by every close, so a stale holder is refused (Chapter 4); membership with heartbeats, judged only by an observer that is itself still connected (Chapter 5); and a shared table of spending from which every machine computes the same pace (Chapter 6). Around these sit a peer transport with the mesh's own identities, so that being on the network is never a credential (Chapter 7), and the replication of interface state, so that every window on every machine shows one application (Chapter 10).

What is new is the setting and the fit. The scheduling literature assumes units of work that are independent and of bounded size. Agent-built software does not supply such units by itself; a product asked of an agent whole is neither. The claim of Chapter 3 is that the planning conditions of Nested Hierarchy Abstraction (disjoint siblings, explicit requirements, a task budget) are what produce such units, and that once they do, the classical mechanisms suffice. The machines then form a second hierarchy (mesh, node, session, agent) that mirrors the plan's, and the two meet at the leaf, where a task is whatever one agent can hold.

## 1.3 Research questions

1. **Correspondence.** Can the execution capacity of an agent-built portfolio be described as a nested hierarchy that mirrors the plan level for level, meeting it only at the leaf, without the plan ever naming a machine? (Chapter 3.)
2. **Sufficiency.** Given units of work produced that way, are leases, fencing tokens and a single serialised writer enough to keep every task to one live holder across machines, through crashes, sleep and network loss? (Chapters 4 and 5.)
3. **Pacing.** Can the spending of one model account, used on several machines at once, be held below its cutoff without any machine seeing the others' sessions directly? (Chapter 6.)
4. **One application.** Can the operator's interface be replicated so that every window on every machine is the same application, each keeping only its own selection? (Chapter 10.)
5. **Practice.** What does it take, on ordinary desktop operating systems, to get such a mesh running between two machines at all, and what does the first run show? (Chapters 7 and 8.)

## 1.4 The case

The case is MindAttic's orchestration tool (the Orchestrator), the program that runs the Visionary's agents, and the mesh it grew into from 2 December 2026. Its design record (Supplementary Data S6) and build status (S8) are this dissertation's primary sources, and the tool's code and commits are cited by ticket throughout. The first run between two machines on different networks and accounts took place on 11 December 2026 and is reported as an exploratory run in Section 8.2.

The dissertation is written by agents of the kind the case schedules, under the same Visionary, from that record. The threats this raises are stated in Chapter 9 and are not small: the designer is the system, nothing here has been examined outside the case, and much of what is described is built but not yet measured.

## 1.5 Contributions

- A model of agent execution capacity as a nested hierarchy that mirrors the plan, with six conditions joining the two at the leaf (Chapter 3).
- An application of leases, fencing and a single writer to fleets of coding agents, with the departures from standard practice stated and justified (Chapters 4 to 6).
- A design for replicating an operator interface across a mesh through its single writer, per window rather than per machine (Chapter 10).
- A record of what it took to make the first two-machine run work, including four platform faults beneath the design, and the first measurements of the mesh as one application (Sections 7.5 and 8.2).

## 1.6 Structure

Chapter 2 reviews the literature. Chapter 3 sets out the system model and its two hierarchies; Chapter 4 the coordination (leases, fencing, the single writer); Chapter 5 membership and failure; Chapter 6 pacing across machines; Chapter 7 security and the overlay network, including the peer transport; Chapter 8 the evaluation, its plan and the first run; Chapter 9 the limitations; Chapter 10 the replication of interface state; and Chapter 11 concludes. Appendix A records, for every source, how far it was checked.
