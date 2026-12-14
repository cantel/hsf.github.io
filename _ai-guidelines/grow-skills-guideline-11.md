---
# GENERATED from the authors' drafts (11-specification-design-verification-skills.md).
# Please don't edit by hand: send changes to the authors of this page.
theme: "skills-careers"
theme_title: "Skills and careers"
area: "grow-skills"
area_title: "Grow your skills and judgement, AI or not"
order: 11
---

## Consider building your specification, design and verification skills: they are where your judgement counts most when AI writes the code.

*Principles: Capability preservation · Verifiability and independent acceptance · Human accountability*

### Examples of aims for this guideline

* Develop your skills and judgement even when you use AI coding tools.

<details markdown="1">
<summary><h3>Explanation and reasoning</h3></summary>

* Automation does not resolve unclear requirements or design choices. It only implements the uncertainty faster. ([RSQKit, U1](https://everse.software/RSQKit/ai_usecases_across_the_spectrum))
* Specifications and tests give people and AI tools a stable target, and keep the intended behaviour apart from the implementation. ([RSQKit, CC2](https://everse.software/RSQKit/cross_cutting_practices))
* As AI intensity rises, evaluation leans on independent tests, invariants and reproducible checks. These still take expertise to design and to read for weak evidence. ([RSQKit, U9](https://everse.software/RSQKit/ai_usecases_across_the_spectrum))
* With a plan in hand you can judge the output, and the AI does not fill the gaps with assumptions that are probably wrong for your project. ([Ten Rules, rule 4](https://github.com/poldracklab/10sr_ai_assisted_coding/blob/f1832c85d9b67e7943799c4a95315472f5e006e1/paper/rules/context/rule4.md))
* Strategic direction and consequential design decisions belong with people. ([Microsoft, DP6 and DP7, Table II(a)](https://arxiv.org/abs/2611.28996v1))

</details>

<details markdown="1">
<summary><h3>Operational suggestions</h3></summary>

* Practise writing the specification yourself before you prompt: inputs, outputs, constraints, edge cases and success criteria. *[Capability preservation · Human accountability]* ([Ten Rules, rule 4](https://github.com/poldracklab/10sr_ai_assisted_coding/blob/f1832c85d9b67e7943799c4a95315472f5e006e1/paper/rules/context/rule4.md); [RSQKit, U1](https://everse.software/RSQKit/ai_usecases_across_the_spectrum))
* Practise design: ask the AI for several options with trade-offs, and ask it to critique your draft design for gaps and unstated assumptions. Then choose yourself. *[Capability preservation · Human accountability]* ([Microsoft, DP2, Table II(a)](https://arxiv.org/abs/2611.28996v1); [RSQKit, U1](https://everse.software/RSQKit/ai_usecases_across_the_spectrum))
* Learn to write acceptance tests from your own requirements or domain examples, and to name the invariants that should always hold in your field. *[Verifiability and independent acceptance · Capability preservation]* ([RSQKit, CC2](https://everse.software/RSQKit/cross_cutting_practices); [RSQKit, U4](https://everse.software/RSQKit/ai_usecases_across_the_spectrum); [Ten Rules, rule 6](https://github.com/poldracklab/10sr_ai_assisted_coding/blob/f1832c85d9b67e7943799c4a95315472f5e006e1/paper/rules/testing/rule6.md))
* Practise judging evidence. A passing generated test suite does not show that the science is right, so learn what weak tests look like: weakened tolerances, placeholder data, mocks. *[Verifiability and independent acceptance]* ([RSQKit, U4](https://everse.software/RSQKit/ai_usecases_across_the_spectrum); [Ten Rules, rule 6](https://github.com/poldracklab/10sr_ai_assisted_coding/blob/f1832c85d9b67e7943799c4a95315472f5e006e1/paper/rules/testing/rule6.md); [RSQKit, Q7](https://everse.software/RSQKit/constrained_local_tool_using_agents))
* Use the AI as a coach: ask for explanations and for uncertainty, and learn by solving real tasks with it. *[Capability preservation]* ([Microsoft, DV5 and MW3, Table II(a) and II(b)](https://arxiv.org/abs/2611.28996v1))

</details>
