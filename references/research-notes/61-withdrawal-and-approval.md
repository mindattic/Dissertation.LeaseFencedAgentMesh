# Withdrawing an agent's authority, and approving its actions (nightly pass, 2026-12-27)

Bears on Chapter 2, Sections 2.1 and 2.11; Chapter 4, Section 4.3; Chapter 7, Section 7.2; Chapter 9, Section 9.1. Ledger: Appendix A, Section A.5.

"Delegated" means a second language-model reader read the page through a fetching tool and returned quotations with section numbers. The quotations below were not seen on the page by the author of this pass. Check them there before submission.

## ZhuWang2026

Zhu, G., & Wang, C. (2026). *Authorization revocation for long-running AI agents: Root-scoped quiescence under delegation and asynchronous execution* (arXiv:2609.21284v1) [Preprint]. arXiv. https://doi.org/10.48550/arXiv.2609.21284

- **Verification: Full text read, delegated** [https://arxiv.org/html/2609.21284v1: Abstract, Sections 1 to 11, Appendix A.1 to A.3, A.4 through the Theorem 12 proof. Not read: the rest of A.4, A.5, the reference list]. DOI "findable" in DataCite with this title and these authors.
- **Content, claim.** Cancellation does not close every path by which an agent's authority can still act: "global cancellation orchestration without provider effect fences cannot exclude a late commit" (Section 1.2). "Commit" here is any protected effect. The certificate covers a declared set of endpoints and is "not global idleness, rollback, or business completion" (Abstract). "An endpoint lacking a registered enumeration, fence, or frontier mechanism remains visible as indeterminate" (Section 3.2).
- **Content, evidence.** 17 cases (Section 7.2, Table 5; Section 8, Table 6). Late effect accepted: cancellation only, 2 of 2; root cut without fence, 1 of 1. Rejected: cut with fence, 2 of 2. There is no fence-only case. Root decisions in Table 6 are 6 Quiescent, 3 Not-Quiescent, 2 Indeterminate, which sum to 11 and not 17; the reason was not established.
- **Content, limits.** No network request, provider, coding agent or repository. "A deployment claim requires concrete adapters to satisfy the correspondence contracts" and "no such claim is inferred from this artifact" (Section 8.4). The suite has no multi-level delegation case, although delegation is in the model (Section 3.3).
- **Content, leases.** Cites Gray and Cheriton (Sections 2.2 and 9.7). Kleppmann, Chubby and the term "fencing token" were not found in the text read. Its fence is a barrier at the endpoint.
- **Use.** Section 2.1 (nearest work, with limits); Section 4.3 (a stale holder is stopped only where an endpoint checks the generation; outside effects are unchecked); Section 9.1. That deployments, packages and messages are unchecked in the mesh is this manuscript's reading of its own design description, not the paper's finding, and was not checked against the code.

## Yan2026

Yan, T. (2026). *Do user-authored permission policies improve protection against AI agent overreach?* (arXiv:2608.27443v3) [Preprint]. arXiv. https://doi.org/10.48550/arXiv.2608.27443

- **Verification: Full text read, delegated** [https://arxiv.org/html/2608.27443v3, whole, including appendices; figures seen only as captions]. DOI "findable" in DataCite. The shared scratch pad read v2; the figures below are the same in v3.
- **Content, design.** Preregistered; 113 analysed (HITL 34, AUTO 44, POLICY 35); 18 scripted actions, 7 of them overreach (Sections 7.2, 7.3, 8.1).
- **Content, results.** Overreach blocked: HITL 59.6%, AUTO 53.9%, POLICY 39.6%. POLICY against HITL −20.1 points [−32.1, −8.1]; against AUTO −14.5 [−25.8, −3.2] (Table 4). In a stricter post hoc family of six tests, Holm-adjusted p = .0089 and .0679 (Section A.5). H1a and H2 were not supported after correction (Section A.5). 133 of the 148 overreach actions that ran under POLICY had been approved by the participant (Section 8.5).
- **Content, limits.** Simulated actions with no consequences; rules set once and not revisable (Section 9.6); one brief session (Section 9.2). It compares whole designs, not authorship alone (Section 9.6).
- **Use.** Section 2.11, Section 7.2 and Section 9.1. **Correction to the pad's reading:** the pad took the study to favour enforced limits. It did not test them, and limits set in advance did worst in it. The manuscript reports both.

## SwaminathanGlassKohler2026

Swaminathan, A., Glass, C., & Kohler, K. (2026). *Cross-provider refusal of AI agents: Lessons from revocation in the web PKI* (arXiv:2612.38116) [Preprint]. arXiv. https://doi.org/10.48550/arXiv.2612.38116

- **Verification: Full text read [v1 PDF, all 14 pages]**, at the level recorded in the shared scratch pad on 2026-12-27. **Not re-opened in this pass:** arXiv returned 404 for the HTML version and the PDF's text could not be extracted. Only the abstract page was read again (delegated). DOI "findable" in DataCite.
- **Content (from the pad; page numbers are the pad's).** Five constructed scenarios and 84 clauses from 41 documents, a snapshot of 4 December 2026. No document limits how long an agent may renew its authority, or makes renewal depend on a living principal's consent (pp. 8-9). The authors propose that renewal depend on someone other than the agent (p. 9). Generative AI extracted and labelled the clauses, with no reliability figure.
- **Use.** Section 2.11 and Section 9.1 ("Renewal needs no person"). Paraphrased only. That the mesh's renewals ask nobody follows from Sections 5.3 and 7.1, not from this source.

## Corrections to the draft

- Section 4.3 now says what the fence does not establish: a stale holder cannot close a ticket, but the design does not show that it can do nothing.
- No earlier claim was withdrawn.

## Synthesis notes

- A lease that lapses, a generation that rises and a person who approves are three partial controls. Each stops a different failure, and none of the three sources tests them together (*hypothesis*: they are complementary).
- Open: the quotations above against the page; the unread proofs; the body of Swaminathan et al.; a list of a task's possible outside effects and which endpoints could check a generation; and the disagreement between Chapters 2 to 4 (hardening planned) and Section 9.1 (mostly built).
