# When the same hiring algorithm screens you across employers

**Research brief · Reviewed December 8, 2026**

**Source:** Bommasani, R., Bana, S. H., Creel, K. A., Jurafsky, D., & Liang, P. (2026), *Algorithmic Monocultures in Hiring*, ACM FAccT 2026.

- [Original research paper (accessible HTML)](https://arxiv.org/html/2605.27371v1)
- [Stanford HAI summary, May 26, 2026](https://hai.stanford.edu/news/ai-hiring-tools-can-yield-racial-bias-and-systemic-rejection)
- [Stanford Digital Economy Lab author Q&A, May 28, 2026](https://digitaleconomy.stanford.edu/news/qa-algorithmic-monoculture/)

## The finding in plain language

When many employers use models from the same screening vendor, applicants can encounter repeated **similar recommendations** across companies. Researchers call this an *algorithmic monoculture*. It is a possible source of repeat rejections that cannot always be fixed by changing resume wording.

The Stanford-led research analyzed **4,197,168 applications by 3,372,132 applicants** to **1,746 positions across 156 employers**, all screened by the **pymetrics** vendor. The records cover **December 2018–December 2022**. This paper was published in **May 2026** and presented at FAccT 2026; the dataset is **not** a snapshot of the entire 2026 hiring market.

**What was being assessed?** People played a series of online assessment games. The vendor's models classified them as **recommend** or **do not recommend** to the employer. These are **algorithmic recommendations**, not necessarily verified final employer hiring decisions. **This research is not a study of common résumé keyword filters, all ATS platforms, or generative AI chatbots.**

## Three important results

1. **Position-level adverse impact was obscured in overall averages.** Among applications from Black applicants, **25.87%** went to positions where the model's recommendations showed adverse impact against Black applicants under the study's operationalized four-fifths rule. Among applications from Asian applicants, the corresponding figure was **14.74%**. **These are shares of applications to affected positions, not percentages of Black or Asian applicants automatically rejected.**
2. **Repeated negative recommendations were more common than the independent-decisions comparison predicted.** **10%** of applicants who submitted **four** applications received a *do not recommend* result for all four; among those who submitted **ten**, **4%** received no recommendations. The researchers compare these repeated outcomes to a benchmark where decisions at different jobs are statistically independent.
3. **Shared vendor models can reproduce screening outcomes across employers.** The data included **42 models used across employers**. The concern is not merely one rejection, but a candidate repeatedly meeting similar filters in apparently different processes.

## What we cannot conclude

- **The authors explicitly say they do not have causal evidence.** The analyses show real patterns, not that sharing this vendor alone caused every outcome or explains precisely *why* any specific applicant was screened out.
- The data are from **one vendor** and **2018–2022**. Don't apply the exact rates to all current hiring platforms, all industries, or your personal job search.
- These numbers do not prove a particular employer discriminated unlawfully against a particular person. The four-fifths analysis identifies statistically evaluated **adverse-impact patterns**, not an individual legal adjudication.
- We cannot conclude that all recruiters use the same screening tool, that every applicant gets evaluated by AI, or that reformatting your resume will beat this mechanism.
- **Do not combine these rates with Greenhouse's 2026 hiring-funnel statistics** to invent a single probability of being rejected by AI. They measure different processes, periods, and populations.

## What job seekers can do

- **Show verifiable work, not just a polished resume.** Use project examples, documented accomplishments, and interview stories. Start with [your private master career record](../guides/master-resume-source-of-truth.md).
- **Diversify your routes to employers.** Strong-fit applications remain worthwhile, but don't depend exclusively on identical assessments or mass applications. Explore credible introductions, direct conversations, contract/project work, and adjacent role families when appropriate.
- **Look at the actual screening step.** If employers repeatedly use the same assessment vendor, don't assume each submission represents an entirely independent evaluation. You can keep a private note of which assessments you completed and when.
- **Don't buy claims of a guaranteed ATS bypass or a secret match score.** This study is not evidence that a paid resume service can defeat shared screening algorithms.
- **Document concerns factually.** Preserve job descriptions, assessment invitations, relevant dates, and notices if you believe a hiring process treated you unfairly. Avoid publishing other people's private information.

These steps are practical risk-reduction ideas, **not proven fixes** for adverse algorithmic outcomes. The primary responsibility for fair hiring processes belongs with employers and screening vendors, not applicants trying to reverse-engineer them.

### Related hiring-funnel data

For a separate dataset on application, interview, and hire rates at Greenhouse-using U.S. organizations in January–August 2026, see [Hiring-market evidence](hiring-market-numbers.md). **Do not conflate** Greenhouse's funnel results with pymetrics' assessment recommendations.

**Key takeaway:** It's entirely possible to have strong experience and still face a screening process you cannot meaningfully inspect. The solution is more transparency, independent auditing, and better routes to human evaluation, **not another promise to rewrite your resume until the algorithm loves you.**
