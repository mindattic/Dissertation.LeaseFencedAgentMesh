# Appendix A: Source Verification Ledger

Each source is recorded with the level at which it was actually read: full text, abstract or publisher page, or record located. The entries below were moved with their chapter from *Vision Down, Build Up* (its Appendix A, Section A.7, DNHA-T50, 2 December 2026); "Chapter 6, Section 6.x" in them names that manuscript's former chapter, now Chapters 3, 4, 6, 7, 8 and 9 here. TODO: entries for the literature review (Chapter 2) are added by the research pass.

## A.1 Moved with the system model (DNHA-T50, 2 December 2026; moved by DNHA-T54, 3 December 2026)

Chapter 6, added by DNHA-T50, cites seventeen works not cited before. The present chapter numbers shifted by one from Chapter 6 on (the former Chapters 6 to 10 are now 7 to 11); Section A.6 has been updated to the present numbers, and Sections A.1 to A.5 keep the first version's. Three read-only research agents located each work; every work was then re-opened for the chapter's notes (`references/research-notes/50-hardware.md`): the PDF downloaded from the URL given and its text extracted, or the web page fetched, and every quotation in Chapter 6 was found in that text. DOIs, volumes and pages were checked against Crossref where a DOI exists.

**Full text read (in whole or in the relevant sections).**

- **Abadi, D. (2012).** Consistency tradeoffs in modern distributed database system design: CAP is only part of the story. *Computer, 45*(2), 37–42. Author copy (cs.umd.edu), whole. The PACELC statement is quoted from p. 41. Chapter 6, Section 6.5.3.
- **Amdahl, G. M. (1967).** Validity of the single processor approach to achieving large scale computing capabilities. *AFIPS '67 Spring*, 483–485. Read in the IEEE Solid-State Circuits Society News reprint, whole; no formula is attributed to the paper, which has none. Chapter 6, Section 6.3.2.
- **Anderson, D. P. (2004).** BOINC: A system for public-resource computing and storage. *Fifth IEEE/ACM International Workshop on Grid Computing*, 4–10. Author's copy (boinc.berkeley.edu), whole. Chapter 6, Sections 6.3.1 and 6.5.5.
- **Blumofe, R. D., & Leiserson, C. E. (1999).** Scheduling multithreaded computations by work stealing. *Journal of the ACM, 46*(5), 720–748. Copy at cs.utexas.edu; abstract and Section 1 read. Chapter 6, Sections 6.3.1, 6.3.2 and 6.5.5.
- **Brown, S. (n.d.).** *Deployment diagram.* The C4 model. The page, whole, retrieved 2 December 2026; authorship from the site's home page. Chapter 6, Section 6.5.1.
- **Burrows, M. (2006).** The Chubby lock service for loosely-coupled distributed systems. *OSDI '06*, 335–350. USENIX copy; Sections 1 to 2.9 read. Chapter 6, Sections 6.5.2 and 6.5.3.
- **Dean, J., & Ghemawat, S. (2004).** MapReduce: Simplified data processing on large clusters. *OSDI '04*. Google's PDF and the USENIX HTML copy; Sections 3.1 to 3.6 read. Pages not confirmed and not given. Chapter 6, Section 6.3.1.
- **Gilbert, S., & Lynch, N. (2002).** Brewer's conjecture and the feasibility of consistent, available, partition-tolerant web services. *ACM SIGACT News, 33*(2), 51–59. Author copy, whole. Chapter 6, Section 6.5.3.
- **Gray, C. G., & Cheriton, D. R. (1989).** Leases: An efficient fault-tolerant mechanism for distributed file cache consistency. *SOSP '89*, 202–210. Scanned course copy (CMU) with an OCR text layer, whole; the page number is given only for the definition (p. 202). Chapter 6, Section 6.5.2.
- **Gustafson, J. L. (1988).** Reevaluating Amdahl's law. *Communications of the ACM, 31*(5), 532–533. Copy at cs.utah.edu, whole. Chapter 6, Section 6.3.2.
- **Kleppmann, M. (2016).** *How to do distributed locking.* Blog post, whole. Not peer reviewed; cited for the fencing-token formulation and the distinction between locks for efficiency and for correctness. Chapter 6, Section 6.5.2.
- **Kruchten, P. (1995).** The 4+1 view model of architecture. *IEEE Software, 12*(6), 42–50. Author copy (cs.ubc.ca), whole; the copy keeps no journal page numbers and none are cited. Chapter 6, Sections 6.2 and 6.5.1.
- **Lamport, L. (2001).** Paxos made simple. *ACM SIGACT News, 32*(4), 51–58. Author's copy, whole. Chapter 6, Section 6.5.3.
- **Ongaro, D., & Ousterhout, J. (2014).** In search of an understandable consensus algorithm. *USENIX ATC '14*, 305–319. The extended version (raft.github.io), Sections 1, 2 and 5.1 to 5.3; the conference PDF could not be opened, and the quotations are from the extended version. That a two-server cluster tolerates no failure is the chapter's arithmetic, not the paper's statement. Chapter 6, Section 6.5.3.
- **Rose, S., Borchert, O., Mitchell, S., & Connelly, S. (2020).** *Zero trust architecture* (NIST SP 800-207). NIST PDF; abstract and Sections 2 to 2.2 read; tenets quoted from Section 2.1, pp. 6–7. Chapter 6, Section 6.5.4.
- **Thain, D., Tannenbaum, T., & Livny, M. (2005).** Distributed computing in practice: The Condor experience. *Concurrency and Computation: Practice and Experience, 17*(2–4), 323–356. Author copy (research.cs.wisc.edu), Sections 1 to 3 and 5 read. Chapter 6, Sections 6.3.1 and 6.5.5.

**Abstract or publisher page read.**

- **ISO/IEC/IEEE (2022).** *Software, systems and enterprise: Architecture description* (ISO/IEC/IEEE 42010:2022). The publisher's preview sample, through Clause 5.2.3 (scope, conformance and the terms and definitions); the body beyond it, including Annex B on specifying viewpoints, was not read. Cited for its scope and its definitions of viewpoint, concern and correspondence only; the statement that it names no deployment viewpoint of its own is confined to the text that was read. Listed in `references/UNRETRIEVED.md`. Chapter 6, Section 6.5.1; Chapter 10, Section 10.4.

**Re-used.** Conway (1968), Parnas (1972) and Wirth (1971), at the levels recorded above.

**Located but not cited.** Fischer, Lynch and Paterson (1985), on the impossibility of consensus with one faulty process (abstract read by an agent; not needed for the argument); Brewer (2012), "CAP twelve years later" (read only as a republication through a summarising tool); the 2011 edition of ISO/IEC/IEEE 42010 (scope and contents preview only; the 2022 edition is cited).

