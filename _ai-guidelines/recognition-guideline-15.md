---
# GENERATED from the authors' drafts (15-domain-knowledge-and-coding-skills.md).
# Please don't edit by hand: send changes to the authors of this page.
theme: "skills-careers"
theme_title: "Skills and careers"
area: "recognition"
area_title: "Stay recognised and employable, AI or not"
order: 15
---

## Consider keeping your domain knowledge and your coding skills at the same standard: together they are what lets you judge scientific code.

*Principles: Verifiability and independent acceptance · Human accountability · Capability preservation*

### Examples of aims for this guideline

* Stay recognised and employable regardless of how much you use AI coding tools.

<details markdown="1">
<summary><h3>Explanation and reasoning</h3></summary>

* Scientific assumptions can depend on domain knowledge, data provenance and experimental context that code alone does not reveal. ([RSQKit, G2](https://everse.software/RSQKit/how_do_you_use_AI_to_develop_quality_research_software))
* Code often embodies scientific reasoning and methodological decisions. ([Ten Rules, introduction](https://arxiv.org/html/2510.22254v2#S1))
* Without domain knowledge you cannot evaluate what comes back. With it, you can judge the output, and the code is more likely to follow community conventions. ([Ten Rules, rule 1](https://github.com/poldracklab/10sr_ai_assisted_coding/blob/f1832c85d9b67e7943799c4a95315472f5e006e1/paper/rules/prep/rule1.md))
* Scientific correctness stays anchored in the research, not in generated tests. ([RSQKit, U4](https://everse.software/RSQKit/ai_usecases_across_the_spectrum))
* Developers still need to understand code, tests, architecture and scientific constraints, whatever the AI intensity. ([RSQKit, U9](https://everse.software/RSQKit/ai_usecases_across_the_spectrum))

</details>

<details markdown="1">
<summary><h3>Operational suggestions</h3></summary>

* Learn how your field handles the problem before you ask for code: standard tools, data formats, existing implementations and reporting conventions. *[Capability preservation · Verifiability and independent acceptance]* ([Ten Rules, rule 1](https://github.com/poldracklab/10sr_ai_assisted_coding/blob/f1832c85d9b67e7943799c4a95315472f5e006e1/paper/rules/prep/rule1.md); [Microsoft, DP1, Table II(a)](https://arxiv.org/abs/2611.28996v1))
* Keep the decomposition, method and architecture decisions that need domain expertise, and keep your coding skills rigorous enough to review what the AI writes. *[Capability preservation · Human accountability]* ([Ten Rules, rule 2](https://github.com/poldracklab/10sr_ai_assisted_coding/blob/f1832c85d9b67e7943799c4a95315472f5e006e1/paper/rules/prep/rule2.md))
* Verify scientific appropriateness and methodological soundness yourself, not only that the code runs. *[Verifiability and independent acceptance · Human accountability]* ([Ten Rules, rule 9](https://github.com/poldracklab/10sr_ai_assisted_coding/blob/f1832c85d9b67e7943799c4a95315472f5e006e1/paper/rules/quality/rule9.md))
* Require explicit domain review for changes to analysis logic, preprocessing, numerical methods, units, thresholds or data interpretation. *[Verifiability and independent acceptance · Human accountability]* ([RSQKit, R8](https://everse.software/RSQKit/managed_or_cloud_coding_agents))
* Write checks from the science: invariants that should always hold, small cases you can work out by hand, and reference outputs. *[Verifiability and independent acceptance]* ([RSQKit, U4](https://everse.software/RSQKit/ai_usecases_across_the_spectrum); [Ten Rules, rule 2](https://github.com/poldracklab/10sr_ai_assisted_coding/blob/f1832c85d9b67e7943799c4a95315472f5e006e1/paper/rules/prep/rule2.md))

</details>
