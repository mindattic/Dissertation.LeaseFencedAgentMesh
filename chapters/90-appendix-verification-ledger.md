# Appendix A: Source Verification Ledger

Each source is recorded with the level at which it was actually read: full text, abstract or publisher page, or record located. The entries below were moved with their chapter from *Vision Down, Build Up* (its Appendix A, Section A.7, DNHA-T50, 2 December 2026); "Chapter 6, Section 6.x" in them names that manuscript's former chapter, now Chapters 3, 4, 6, 7, 8 and 9 here. Section A.2 records the sources of the literature review (Chapter 2).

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

## A.2 Literature review sources (DNHA-T52, 3 December 2026)

Chapter 2 and the chapters that draw on it cite forty-six works beyond those of A.1. The research pass numbered its sources R1 to R55; eight of them (R1, R2, R4, R9, R11, R13, R37 and R53) are works already recorded in A.1, at a level that stands, and one (R55) is listed and not cited. The pass used three levels. **Text-read:** the source's own text was opened and the claim seen. **Abstract-read:** the publisher, index or arXiv record and the abstract were opened; the paper was not read, and claims are confined to the abstract. **Unretrieved:** not opened; the work supports no claim. Extraction of text from PDF files failed in the pass, so no PDF paper was read in full. Quotations in the text from text-read sources (R46, R48) were transcribed from the pass's notes, and a writer must open the passage again before quoting more. Titles, journals, volumes and pages of works with a DOI were checked against the Crossref record on 3 December 2026 where the Crossref record agreed with the review.

**Text-read (11).** Web documents and one blog post: Sanfilippo (n.d.), "Is Redlock safe?" (R3); Kubernetes, "Leases" (R6); Nolan (n.d.), SRE book chapter 23 (R7); PostgreSQL, "The locking clause" (R16); Microsoft, "Table hints" (R17); Anderson (2020), Tailscale blog (R38; a vendor article, not peer reviewed); Kubernetes, "Assigning pods to nodes" (R41); Microsoft, "RESTORE VERIFYONLY" (R46); Microsoft, "Use marked transactions" (R47); Google, SRE book, "Data integrity" (R48); Hadfield et al. (2025), Anthropic Engineering (R52; a vendor report, not peer reviewed).

**Abstract-read (30).** Davis, Demirbas and Deng (2025), an arXiv preprint (R5); Lamport (1998) (R8); Howard and Mortier (2020) (R10); Brewer (2012) (R12); Schwarzkopf et al. (2013) (R14); Verma et al. (2015) (R15); Helland (2012) (R18); Wang et al. (2021) (R19); Kraft et al. (2022), preprint (R21); Chandra and Toueg (1996) (R22); Hayashibara et al. (2004) (R23); Das et al. (2002) (R24); Dadgar et al. (2018) (R25); Lamport (1978) (R26); Corbett et al. (2013) (R28); Fox and Brewer (1999) (R29); Bronson et al. (2021) (R30); Raghavan et al. (2007), whose "token bucket" wording was not confirmed (R31); Balegas et al. (2015), preprint (R32); Roy et al. (2015) (R33); Donenfeld (2017) (R34); Ward and Beyer (2014) (R36); Keränen et al. (2018), RFC 8445 (R39); Reddy et al. (2020), RFC 8656 (R40); Ullah et al. (2023) (R42); Rae et al. (2013) (R44); Zhang et al. (2021) (R45); Wu et al. (2023), Hong et al. (2023) and Cemri et al. (2025), all arXiv preprints whose venues were not confirmed (R49 to R51). The timing requirement in Ongaro and Ousterhout (R9) was not retrieved in the pass; A.1's reading of the extended version stands.

**Record only (3).** Lipp, Blanchet and Bhargavan (2019) (R35); Helland (2007), whose claim was not confirmed (R20); Kulkarni et al. (2014), whose record was read and whose claims come from a blog summary read in full at https://muratbuffalo.blogspot.com/2014/07/hybrid-logical-clocks.html (R27).

**Unretrieved, cited without a claim (2).** Vaño et al. (2023) (R43); O'Neil (1986) (R54).

**Listed by the pass and not cited.** Beldi, "Fault-tolerant and transactional stateful serverless workflows" (arXiv:2010.06706; R55; unretrieved). Lamport (2001) (R53) is cited at the level recorded in A.1, not the pass's.

**Not found.** No peer-reviewed study of leases with fencing tokens for coding-agent fleets, and none of quota pacing across machines for such fleets, was found. The search was bounded, and the result is stated in Chapter 2, Section 2.11, as a limit of the search.

**Findings that are not citations.** The engineering findings recorded in Chapter 2, Section 2.12 (restore rewinding fencing counters, the unfenced commit path, the independent restores of two databases, the 24-hour recovery point, unauthenticated TLS, the static offline margin, the daemon-held lease, plain SQL passwords in a configuration file) come from the pass's reading of the Orchestrator's design and code as of 3 December 2026, not from the literature, and are design observations. They were not re-checked against the code when this manuscript was drafted.

## A.3 Interface-state replication sources (M.ORCH-T2914, 4 December 2026)

Chapter 10 cites fourteen works beyond those of A.1 and A.2, and re-uses six at the levels recorded there (Lamport, 1978; Kulkarni et al., 2014; Helland, 2012; Anderson, 2020; Donenfeld, 2017, by way of Section 7.2; and the research log). The pass used four levels. **Text-read:** the page's own text was returned and read. **Tool-read:** the page was retrieved, but read through a fetching tool's summary of it; the two quotations in Chapter 10 (Wallace, 2019; and the paraphrased Automerge self-description) were returned by that tool as verbatim and must be re-opened before more is quoted. **Abstract-read:** an abstract or a search record of it was read. **Record:** the bibliographic record was checked on Crossref on 4 December 2026; the paper was not opened. Publisher and HAL pages for the CRDT and clock papers refused automated access, and PDF text extraction was again unavailable.

**Text-read (1).** Microsoft (n.d.), SignalR configuration: the keepalive, timeout and stateful-reconnect defaults.

**Tool-read (10).** Wallace (2019); Fiedler (2015a); Fiedler (2015b); Kleppmann et al. (2019), the web version of the essay (DOI, pages and venue checked on Crossref); Automerge (n.d.), both pages; Yjs (n.d.); Leach (2017); Fette and Melnikov (2011), RFC 6455, the first part of the document (abstract, ordering of fragments, Ping and Pong); Tailscale (n.d.), DERP servers; Nielsen (1993), whose attribution of the limits to Miller (1968) and Card et al. (1991) is his, not checked. All are web documents; Wallace, Fiedler and Leach are vendor or practitioner articles, not peer reviewed.

**Abstract-read (1).** Boulanger, Kienzle and Verbrugge (2006): the claims (cheap tile-based filtering approximates visibility-based filtering; obstacle-aware filtering cuts updates by up to six times) come from a search engine's rendering of the abstract; the PDF was retrieved and could not be read.

**Record (2).** Shapiro et al. (2011), cited for the standard state-based and operation-based characterisation, not quoted; Ellis and Gibbs (1989), cited for originating operational transformation.

**Not reached.** Valve's *Source Multiplayer Networking* page (HTTP 403); no claim about Source-engine tick or interpolation figures is made. Vector clocks (Fidge, 1988; Mattern, 1989) are mentioned in the Orchestrator note only, not in this chapter.

## A.4 Two-machine run sources (M.ORCH-T4826 and M.ORCH-T4840, 11 December 2026)

Sections 7.5 and 8.2 cite no outside work. Their sources are the Orchestrator's own commits on `main` and the run's record on ticket M.ORCH-T4826, each read in full by the author of those sections: 46d6544a3 (T4832, key storage for TLS and QUIC), 29f31a5b0 (T4835, the gateway's firewall grant), 0c05d82ba (T4836, the WebSocket fallback), 1f5c1aee2 (T4839, the move to QUIC), 4e7cdb781 (T4838, the diagnostic's MTU check), 59cfc9343 (T4842, the dialler's stream limit), and 276f47c62, f8f338d7a and ea89a23c2 (T4825, T4827, T4829, unattended updates). The figure of 1200 bytes as QUIC's smallest datagram is RFC 9000's (Iyengar & Thomson, 2021, Section 14), cited from the standard's text as known to the author and not re-opened for this pass; it must be re-opened before it is quoted. The latency figures were computed from the fifteen mirror-check rounds recorded on M.ORCH-T4826.
