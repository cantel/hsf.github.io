---
# GENERATED from the authors' drafts (18-highlight-domain-expertise.md).
# Please don't edit by hand: send changes to the authors of this page.
theme: "skills-careers"
theme_title: "Skills and careers"
area: "recognition"
area_title: "Stay recognised and employable, AI or not"
order: 18
---

## Consider highlighting the parts of your software work that still need domain expertise and human judgement.

*Principles: Transparency, disclosure and provenance · Human accountability · Capability preservation*

### Examples of aims for this guideline

* Stay recognised and employable regardless of how much you use AI coding tools.
* Make visible the parts of software work where domain-specific expertise is needed, for example infrastructure-level software packages and complex simulation packages.

<details markdown="1">
<summary><h3>Explanation and reasoning</h3></summary>

* Scientific assumptions can depend on domain knowledge, data provenance and experimental context that code alone does not reveal. ([RSQKit, G2](https://everse.software/RSQKit/how_do_you_use_AI_to_develop_quality_research_software))
* Consequences scale with software maturity and use. A quick visualisation script has different requirements from clinical, safety-critical or other high-consequence software. ([RSQKit, G2](https://everse.software/RSQKit/how_do_you_use_AI_to_develop_quality_research_software))
* Security- and performance-critical decisions and consequential design and planning decisions are reserved for people. ([Microsoft, DV6 and DP6, Table II(a)](https://arxiv.org/abs/2611.28996v1))
* Framing decisions that involve domain expertise and method stay with people. ([Ten Rules, rule 2](https://github.com/poldracklab/10sr_ai_assisted_coding/blob/f1832c85d9b67e7943799c4a95315472f5e006e1/paper/rules/prep/rule2.md))

</details>

<details markdown="1">
<summary><h3>Operational suggestions</h3></summary>

* In project pages, papers and reports, describe the decisions in the software that people made and why: assumptions, validation choices and rejected alternatives. *[Transparency, disclosure and provenance · Human accountability]* ([Microsoft, DP2 and DP6, Table II(a)](https://arxiv.org/abs/2611.28996v1))
* Mark which contributions were AI-generated and which were human-authored, so that the human work is visible. *[Transparency, disclosure and provenance]* ([Microsoft, CC6, Table II(b)](https://arxiv.org/abs/2611.28996v1); [RSQKit, Q9](https://everse.software/RSQKit/ci_pr_repository_agents))
* Say in an instruction or policy file what AI use is acceptable in the project, and why. *[Transparency, disclosure and provenance · Bounded autonomy and control]* ([RSQKit, G3](https://everse.software/RSQKit/how_do_you_use_AI_to_develop_quality_research_software))
* Give every important part of the system a named owner, so that responsibility and expertise are visible. *[Human accountability]* ([RSQKit, G3](https://everse.software/RSQKit/how_do_you_use_AI_to_develop_quality_research_software))
* Show where assurance matters most: say how the consequences of an error scale for your software, and what checks and reviews that calls for. *[Proportionality · Human accountability]* ([RSQKit, G2](https://everse.software/RSQKit/how_do_you_use_AI_to_develop_quality_research_software))
* Present design, specification, verification and domain judgement as part of the software work, next to the code. *[Capability preservation · Transparency, disclosure and provenance]* ([RSQKit, U1](https://everse.software/RSQKit/ai_usecases_across_the_spectrum); [RSQKit, U9](https://everse.software/RSQKit/ai_usecases_across_the_spectrum); [Ten Rules, rule 2](https://github.com/poldracklab/10sr_ai_assisted_coding/blob/f1832c85d9b67e7943799c4a95315472f5e006e1/paper/rules/prep/rule2.md))

</details>
