# Lease-Fenced Agent Mesh: specification

## 1. Place in the ecosystem
This is a writing product under ECOSYSTEM.md section 2.2. Its case study is the MindAttic.Orchestrator mesh: the platform's "Agent execution" concern, run across machines. Its sibling is Dissertation.NestedHierarchyAbstraction, which covers how the work is planned and built; this manuscript covers how several machines share that work safely.

## 2. Thesis (draft)
Several machines can run LLM coding agents against one shared plan with no central scheduler. Three things are enough:
- **Leases:** each unit of work is claimed through an atomic, time-limited lease, stamped by the shared store's own clock.
- **Fencing:** a generation number on every claim lets the systems that receive the work refuse a holder whose lease has lapsed. That covers both closing the ticket and pushing the code.
- **Direct pairing:** machines pair peer to peer over a private network, so humans can see and drive any machine's sessions.

Membership, resource readings and session lists are shared state that each machine refreshes. They are never a source of authority.

## 3. Epics (on paper)
1. **The coordination model:** leases, grace periods, fencing, a crashed or cut-off holder, and clock authority.
2. **Membership and pairing:** joining, nonce-checked pairing, minted peer keys, and leaving.
3. **Shared observation:** resource panels, session lists, poll versus push, and how stale a reading can get.
4. **Remote control:** attaching to another machine's session, one keyboard holder, and remote start and stop under that machine's own rules.
5. **Evaluation:** the mesh emulator (N simulated machines with fault injection), the two-machine owner acceptance run, and threats to validity.

## 4. Evaluation plan
- The emulator timelines, as built (MeshLab: partition, unreachable store, protocol skew, crash mid-claim, stale generation).
- The two-machine acceptance run (MESH_ACCEPTANCE steps 1-9), with results recorded exactly as measured.

## 5. Rules
The manuscript is a paper about an established system, written in the present tense; it is not a diary. Dated findings go in docs/RESEARCH_LOG.md. It is architecture agnostic, with MindAttic only as the case study, and contains no secrets, addresses or connection details.

## 6. Relies on
Dissertation.Tools (export), MindAttic.Orchestrator (the case), MindAttic.Tickets (the claim-checked close).
