# Research log

These are dated findings from the running system, cited from the manuscript as a data appendix. Chapters state settled principles in the present tense. This file keeps the record of how each one was found.

**M1. 2026-12-03: The claims audited against the code.** A read of the case's code against its owner's description ("both machines appear in each other's windows automatically, push-notified, every CLI in sync and typeable from either machine") found four gaps between the description and the code.

1. **Joining was nearly automatic.** A new machine creates its own login on the shared store, with a password generated locally and never sent anywhere. It writes its own configuration and pairs through a one-time nonce checked against the private network's identity service, with no trust on first use. A background pairer is the fallback. The remaining human steps are the ones that prove identity: a browser approval, an elevation prompt, and each agent login.
2. **Observation was polled, not pushed.** Each dashboard re-read the shared store every 30 seconds by default. One code path stopped the re-read whenever the local status stream was live, so an idle dashboard could miss a new peer until the user acted.
3. **Remote sessions were built but closed by default.** Live streaming and typing into another machine's session were implemented. The owner's peer token carries interact rights, and one keyboard holder per session is enforced. But a machine that joined shared none of its sessions, so nothing was visible. Remote sessions also opened only on request.
4. **Claims held as described.** A claim is a single conditional update on the store's own clock, with a lease, a grace period and a fencing generation. Both closing a ticket and pushing code check that generation.

Changes made in response:
- Landed the same day:
  - A machine shares its sessions with paired peers by default on its first join. An owner's later opt-out is remembered and never reversed by a re-join.
  - The dashboard re-reads on its own timer.
- In progress:
  - Peers send each other direct notifications on join, leave and session start/stop, with the poll kept as the fallback.
  - Every shared remote session opens as a tab automatically.

None of these is yet measured on two real machines.

Refinements:
- **R1.** Shared observation needs its own refresh path. It must not depend on whether a local feed happens to be live.
- **R2.** A capability that is off by default is, to its user, a capability that does not exist. Defaults decide what a mesh is.
- **R3.** Push is an optimisation over a poll that is always running. It is never the only way state arrives.
