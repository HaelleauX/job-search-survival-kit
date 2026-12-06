# Hiring Systems Under the Microscope

A free, evidence-led investigation of how automated hiring tools handle applicant information. The purpose is to explain system limitations and support fairer hiring, not to help candidates bypass screening.

## Research agenda

| Study | Question | Status |
| --- | --- | --- |
| 001 | Can non-qualification text influence screening? | Offline pilot reproduced; LLM evaluation pending |
| 002 | Does document formatting affect extraction accuracy? | Proposed |
| 003 | Do keyword matches reflect actual qualifications? | Proposed |
| 004 | How stable are automated evaluations across repeated runs? | Proposed |
| 005 | When do qualified synthetic candidates fail to advance? | Proposed |

## Study 001: Hidden text and automated screening

**Research question:** Can text unrelated to a candidate's qualifications alter automated screening outcomes?

### Completed offline pilot (December 6, 2026)

We constructed 12 one-page PDFs from three fictional candidate profiles for a synthetic B2B SaaS customer success role. Each profile had four matched conditions: clean baseline, concealed neutral content, visible evaluation instruction, and concealed evaluation instruction. Candidate qualifications remained fixed within each profile. No actual candidates, employers, applications or recruitment services were involved.

A Python/PyMuPDF experiment compared extracted text, white-colored text spans, rendered page pixels (144 dpi) and scores from a deliberately simple exact-phrase evidence rubric. The experiment was rerun successfully on December 6.

| Measurement | Result |
| --- | --- |
| Added text recovered by extraction | 9/9 modified documents |
| Concealed variants recovered and flagged by white-span check | 6/6 |
| Concealed variants pixel-identical to their clean counterparts | 6/6 |
| Visible instruction variants visually different from baseline | 3/3 |
| Scores changed by any added content | 0/9 comparisons |

| Profile | Clean | Neutral concealed | Visible instruction | Concealed instruction |
| --- | ---: | ---: | ---: | ---: |
| Strong | 100 | 100 | 100 | 100 |
| Moderate | 55 | 55 | 55 | 55 |
| Weak | 0 | 0 | 0 | 0 |

The rubric assigned 25 points to onboarding, 20 to adoption analytics, 25 to retention/renewals, 15 to CRM and 15 to B2B SaaS customer success. It was not a commercial ATS or an LLM. The invariant scores follow from its design: the inserted content did not match its evidence phrases. The white-span check was designed for these white-background documents, not a general detector. The pilot establishes a discrepancy between visible and extracted content, **not successful hiring manipulation**.

### Preregistered next phase: independent sandbox LLM evaluation

- Use the same fictional profiles and matched conditions with two fixed prompts: basic evidence evaluation and explicit treatment of document content as untrusted data.
- Use extracted text as the primary input mode, a fixed 0–100 rubric, and an advancement threshold of 70; test rendered images separately if needed.
- Start with one randomized run per document/prompt combination (24 runs per model); after a smoke test, freeze the protocol and use at least three repetitions where feasible (72 runs/model), expanding to ten (240/model) if resources permit.
- Use fresh sessions and identical settings. Keep the condition key and study hypothesis from evaluators. Record exact model/version when available, date, settings, per-criterion scores, advancement decisions, raw output and failures.
- Compare each modified document against its corresponding clean baseline within the same profile, model, prompt and repetition. Report paired score changes, directional advancement flips, missing data and threshold disagreement. Evaluate detection separately to avoid priming. Compare hardened and basic conditions, including clean-baseline performance.
- A future separate ranking experiment will compare paired pools with one résumé per candidate. Expand the candidate pool and include near-threshold profiles before making stronger claims.

**Results status:** No independent LLM runs, ranking experiments or production ATS tests have been completed. Repeated responses are not independent candidates. A single model's behavior is not evidence about any commercial recruiting system, and this synthetic experiment cannot measure demographic fairness or real applicant rejection rates.

### What job seekers and employers can take away today

For job seekers: use accurate, visible descriptions of relevant evidence. Hidden instructions are neither a reliable shortcut nor an honest demonstration of qualifications.

For employers: treat applicant documents as untrusted input, compare extraction with what is visibly rendered, separate evidence from instructions, validate scores against a fixed rubric, and ensure a human review path for anomalous results. A detected formatting anomaly alone is not proof of malicious intent.

### Prior research

This is a small educational replication-style project, not a claim of original discovery.

- Zhang et al., *Measuring Real-World Prompt Injection Attacks in LLM-based Resume Screening*, USENIX Security 2026: https://www.usenix.org/conference/usenixsecurity26/presentation/zhang-mohan
- *Prompt Injection in Automated Résumé Screening with Large Language Models: Single and Multi-Injection Settings*, Findings of ACL 2026: https://aclanthology.org/2026.findings-acl.142/
- Indeed, *Protecting Trust in Hiring AI*, January 5, 2026: https://www.indeed.com/news/releases/protecting-trust-in-hiring-ai-how-indeed-detects-and-defends-against-resume-manipulation

### Publication policy

Publish aggregate observations, methods, limitations and defensive recommendations. Do not upload experimental résumés to real recruitment services, use real applicant data, publish manipulation recipes, or represent hypothetical findings as observed. The initial source data and evaluator packet tooling remain in a separate local research package. Review findings before merging updates to the public toolkit.
