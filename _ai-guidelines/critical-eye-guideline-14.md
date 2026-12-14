---
# GENERATED from the authors' drafts (14-build-an-ai-workflow-for-quality.md).
# Please don't edit by hand: send changes to the authors of this page.
theme: "skills-careers"
theme_title: "Skills and careers"
area: "critical-eye"
area_title: "Keep a critical eye on AI for coding"
order: 14
---

## Consider building an AI workflow of your own that carries the quality and trust guidelines, so they are part of how you work.

*Principles: Bounded autonomy and control · Verifiability and independent acceptance · Proportionality*

### Examples of aims for this guideline

* Keep a critical, evidence-based view of using AI for coding.

<details markdown="1">
<summary><h3>Explanation and reasoning</h3></summary>

* Natural-language instructions are guidance, not controls. Safe behaviour should not depend on the model choosing correctly, so guidance needs structural controls behind it. ([RSQKit, CC7](https://everse.software/RSQKit/cross_cutting_practices))
* Start with the work and start simple. You don't need to apply every practice at once, only those that give your project the most benefit. ([RSQKit, CC1](https://everse.software/RSQKit/cross_cutting_practices))
* For each practice, decide the task, the AI intensity, what the tool may see and control, which checks apply and how correctness will be reviewed. ([RSQKit, G3](https://everse.software/RSQKit/how_do_you_use_AI_to_develop_quality_research_software))
* Most systems are stateless, so what you want kept has to live in files. ([Ten Rules, rule 5](https://github.com/poldracklab/10sr_ai_assisted_coding/blob/f1832c85d9b67e7943799c4a95315472f5e006e1/paper/rules/context/rule5.md); [RSQKit, Q6](https://everse.software/RSQKit/repository_aware_assistance))

</details>

<details markdown="1">
<summary><h3>Operational suggestions</h3></summary>

* Plan each use before you start: what the tool may see and control, which quality checks apply, and how you will review correctness. *[Bounded autonomy and control · Verifiability and independent acceptance]* ([RSQKit, G3](https://everse.software/RSQKit/how_do_you_use_AI_to_develop_quality_research_software))
* Keep project context in files the agent reads: an instruction file (such as `AGENTS.md`), a memory file with architecture decisions and known issues, and a file for non-negotiables such as security or methodological constraints. *[Transparency, disclosure and provenance · Bounded autonomy and control]* ([RSQKit, G3](https://everse.software/RSQKit/how_do_you_use_AI_to_develop_quality_research_software); [Ten Rules, rule 5](https://github.com/poldracklab/10sr_ai_assisted_coding/blob/f1832c85d9b67e7943799c4a95315472f5e006e1/paper/rules/context/rule5.md); [Ten Rules, Appendix A](https://arxiv.org/html/2510.22254v2#A1))
* Encode repeated work as checked-in skills, instructions or custom agents, and use only skills you trust. *[Security and privacy · Verifiability and independent acceptance]* ([Microsoft, DV1, Table II(a)](https://arxiv.org/abs/2611.28996v1))
* Give the agent its own working copy or branch, so that a person reviews and promotes the work. *[Bounded autonomy and control · Human accountability]* ([RSQKit, CC9](https://everse.software/RSQKit/cross_cutting_practices); [RSQKit, CC3](https://everse.software/RSQKit/cross_cutting_practices))
* Back your instructions with structural controls such as least privilege, protected branches, approval gates and audit logs. *[Bounded autonomy and control]* ([RSQKit, CC7](https://everse.software/RSQKit/cross_cutting_practices))
* Set up independent checks that the agent can't edit: tests that run in CI, and a separate reviewer (a person or a different system) for the agent's work. *[Verifiability and independent acceptance · Bounded autonomy and control]* ([RSQKit, CC2](https://everse.software/RSQKit/cross_cutting_practices); [Microsoft, DV4, Table II(a)](https://arxiv.org/abs/2611.28996v1))
* Start with one small workflow, see how it goes, and extend it only if it helps. Ask now and then whether the review burden is reasonable and whether a lower-intensity practice would do. *[Proportionality]* ([RSQKit, CC1](https://everse.software/RSQKit/cross_cutting_practices); [RSQKit, CC8](https://everse.software/RSQKit/cross_cutting_practices))
* Check whether the workflow improves the software as a whole (maintainability, review burden, reproducibility, security, provenance) or only increases activity. *[Verifiability and independent acceptance · Proportionality]* ([RSQKit, G3](https://everse.software/RSQKit/how_do_you_use_AI_to_develop_quality_research_software))

</details>
