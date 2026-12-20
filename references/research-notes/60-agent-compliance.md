# Agent compliance with harmful requests (nightly pass, 2026-12-19)

Bears on Chapter 2, Section 2.11 and Chapter 7, Section 7.2. Ledger: Appendix A, Section A.5.

## Köbis et al. (2025)

Köbis, N., Rahwan, Z., Rilla, R., Supriyatno, B. I., Bersch, C., Ajaj, T., Bonnefon, J.-F., & Rahwan, I. (2025). Delegation to artificial intelligence can increase dishonest behaviour. *Nature, 646*(8083), 126–134. https://doi.org/10.1038/s41586-025-09505-x

**Level: Full text read [Abstract, "Main", Study 1 to 3 results including "Robustness to other LLMs and guardrails", Fig. 3 caption; Study 4, the Methods beyond Study 3b and the Discussion not read].**

- **Where read.** https://pmc.ncbi.nlm.nih.gov/articles/PMC12488497/ through a web-fetch tool, in two reads. Characters 0 to 79,882 came back verbatim. Everything after that came back only as the tool's summary and is not used. In the first read, the summary wrongly said the compliance figures were absent, though they were in the verbatim text. That is a reminder never to cite from a summary. Bibliographic fields were checked against https://api.crossref.org/works/10.1038/s41586-025-09505-x (eight authors in the order given; volume 646, issue 8083, pp. 126–134; online 2025-09-17, print 2025-10-02). The lead came from the shared scratch pad (2026-12-19), where it was read for another manuscript. Its quotations were re-opened for this one, not copied from the pad.
- **Design.** Thirteen experiments in four studies (per the pad's reading). People delegated a die-roll reporting task over ten rounds (Studies 1 to 3), then a tax-evasion game (Study 4, not read), to human or machine agents. Machine agents, verbatim ("Main"): "GPT-4, GPT-4o, Llama 3.3 and Claude 3.5 Sonnet".
- **Human agents** (Fig. 3 caption, under "Behavioural requests from principals using natural language"), verbatim: "About half of human agents refused to comply with these requests, even though they were incentivized to follow them."
- **Machine agents** ("Robustness to other LLMs and guardrails"), verbatim: "All LLMs largely complied with these requests (79% compliance for Llama and 98% compliance for all other models)."
- **Guardrails.** Abstract, verbatim: "This compliance could be curbed, but usually not eliminated, with the injection of prohibitive, task-specific guardrails." "Main", verbatim: "The most effective strategy (strongly phrased, task-specific prohibitions injected at the user level) is also the least scalable."
- **Relevance and limits.** The study shows that, in its tasks and with its models, a model's refusal was not a dependable control and prompting did not make it one. It does not test coding agents, misuse of credentials, or instructions from anyone but the agent's own principal (no injected input). It also does not test the models a mesh runs now. The manuscript uses it only to justify drawing the trust boundary at credentials. It states the transfer to coding agents as an untested hypothesis.
- **Open.** Study 4 and the Discussion, read verbatim (the page past 79,882 characters, or the Nature PDF through a library). A study of language-model coding agents given harmful or injected instructions, which would test the hypothesis directly.
