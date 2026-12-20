---
codex: 1
project: Dissertation.LeaseFencedAgentMesh
code: DIS
layer: stories
status: living
updated: 2026-12-11
---
<!-- GENERATED from MindAttic.Tickets/data/Tickets.db by `tickets db render`. Do not edit: this file is rewritten from the database; change stories and tickets with the tickets CLI. -->

# Dissertation.LeaseFencedAgentMesh — User Stories
> ✅ done (shipped & tested) · 🟡 partial · ⬜ planned. Every ✅ cites the test.

## Priority backlog
_Nothing recorded yet._

## Tickets
> Permanent log of every change and fix — this repo's ticket system. Rows are append-only: never
> delete or reword one; only move its Status (open → closed / wont-do) and fill in Ref. Status is
> a word, not a glyph, so tickets don't count toward the story index. Keep this section last.

| ID | Date | Type | Status | Summary | Ref |
|---|---|---|---|---|---|
| DIS-T1 | 2026-12-11 | docs | closed | Start the permanent ticket log in the ticket database | — |
| DIS-T2 | 2026-12-11 | chore | closed | Exports live in the repo (exports/bundles, archived by version) instead of the shared ePub cache; exports/ root keeps the newest Lease-Fenced Agent Mesh copy | staged |
| DIS-T3 | 2026-12-11 | chore | open | Where a non-epic ticket filed without a parent is seated and flagged, so none enters the plan unseated; move its children to where they really belong | — |
| DIS-T4 | 2026-12-11 | chore | closed | Where a non-epic ticket filed without a parent is seated and flagged, so none enters the plan unseated; move its children to where they really belong | children done |
| DIS-T5 | 2026-12-11 | docs | closed | Export V2 (chapters 1, 5, 8.1.1, 11 and the abstract written since V1) and publish it to mindattic.com/dissertations | 7e59162 |
| DIS-T6 | 2026-12-11 | chore | closed | Where a non-epic ticket filed without a parent is seated and flagged, so none enters the plan unseated; move its children to where they really belong | children done |
| DIS-T7 | 2026-12-11 | feature | open | Intake works as one: wire its features together and prove the epic's acceptance end to end | — |
| DIS-T8 | 2026-12-14 | docs | open | Describe the mesh's dead-peer dial backoff (8 s doubling to 10 min, reset on link up or newer roster) in the LFAM reconnect section, from MindAttic.Orchestrator e9a27842a (M.ORCH-T5025) | — |
| DIS-T9 | 2026-12-14 | chore | open | Where a non-epic ticket filed without a parent is seated and flagged, so none enters the plan unseated; move its children to where they really belong | — |
| DIS-T10 | 2026-12-14 | chore | open | Owner 2026-12-14: update the dissertations as we learn; RESEARCH_LOG M8 with R15-R17 (remote store, 5-minute ticks, mesh parked, databases home). | — |
| DIS-T11 | 2026-12-14 | docs | open | RESEARCH_LOG and the matching chapter record the 2026-12-14 finding: a daemon doing many small SQL calls 109 ms away stalled 4.5 to 5.3 min every 12 min; the fix was local SQL Server and the mesh was parked; measured numbers from MAT-T682 | — |
| DIS-T12 | 2026-12-15 | docs | open | RESEARCH_LOG M9: laptop behind unmanaged NAT reachable only by relay; rendezvous ported to Linux (key sealing was a platform assumption); per-agent memory spike found the cost already gone; crash-fallback chat round trip was not idempotent | — |
| DIS-T13 | 2026-12-15 | docs | open | The Lease-Fenced Agent Mesh dissertation describes the single writer behind a hub gateway, spokes with no database credential, and outbound-only reach through a relay | — |
| DIS-T14 | 2026-12-15 | docs | closed | Research log M10 (2026-12-15): a revoked-node test passed only because every TLS handshake failed; TLS 1.3 client-certificate refusal reaches the dialler late; a consumer VPN lowered the overlay MTU below QUIC's minimum datagram and pushed links to the WSS fallback; the first two-machine run on a LAN under the VPN | — |
| DIS-T15 | 2026-12-20 | chore | open | Nightly growth (owner 2026-12-11): the scheduled 03:00 session grows this manuscript from the shared Dissertation.Tools SCRATCHPAD under the DT-T30 writing standard and re-exports with -Publish; standing ticket for those commits (first: the 2026-12-19 Koebis et al. 2025 pass left uncommitted) | — |
