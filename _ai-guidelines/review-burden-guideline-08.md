---
# GENERATED from the authors' drafts (08-remove-technical-debt-not-add.md).
# Please don't edit by hand: send changes to the authors of this page.
theme: "quality-trust"
theme_title: "Quality and trust"
area: "review-burden"
area_title: "Keep the review burden manageable for humans"
order: 8
---

## Even where software is developed and reviewed by autonomous systems, consider using LLMs to remove technical debt rather than add to it.

*Principles: Verifiability and independent acceptance · Proportionality · Bounded autonomy and control*

### Examples of aims for this guideline

* Develop or refactor code with LLMs so that it carries less technical debt, not more.
* Keep the review burden of AI-assisted work manageable for the people who have to review it.
* Keep reviewers able to understand and accept changes with confidence.

<details markdown="1">
<summary><h3>Explanation and reasoning</h3></summary>

* AI use can add debt. One analysis of over 200 million lines of code found more copy-pasted code and less refactoring as AI use grew. ([Ten Rules, introduction](https://arxiv.org/html/2510.22254v2#S1))
* More generated code, commits or pull requests do not necessarily improve research software. The useful question is whether the workflow improves the software or only increases activity. ([RSQKit, G2](https://everse.software/RSQKit/how_do_you_use_AI_to_develop_quality_research_software); [RSQKit, G3](https://everse.software/RSQKit/how_do_you_use_AI_to_develop_quality_research_software))
* Automation can create activity without useful outcomes, and maintenance can turn into automatic churn. ([RSQKit, U7](https://everse.software/RSQKit/ai_usecases_across_the_spectrum); [RSQKit, U8](https://everse.software/RSQKit/ai_usecases_across_the_spectrum))
* An autonomous agent can act faster than a person can supervise, and make many small changes whose combined effect is hard to review. ([RSQKit, R10](https://everse.software/RSQKit/open_ended_autonomous_agents))
* Reading every generated line stops working for repository-wide or agentic work. Evaluation then leans on independent tests, invariants, reproducible checks and targeted or adversarial review, which still take expertise to design. ([RSQKit, U9](https://everse.software/RSQKit/ai_usecases_across_the_spectrum))
* Automated checks are what keep the speed of AI from turning into technical debt. ([Ten Rules, rule 7](https://github.com/poldracklab/10sr_ai_assisted_coding/blob/f1832c85d9b67e7943799c4a95315472f5e006e1/paper/rules/testing/rule7.md))

</details>

<details markdown="1">
<summary><h3>Operational suggestions</h3></summary>

* Even for fully autonomous development and review, aim to use LLMs to remove technical debt, not add to it. Judge the system by whether the software gets easier to maintain, not by how much it produces. *[Proportionality · Verifiability and independent acceptance]* ([Ten Rules, introduction](https://arxiv.org/html/2510.22254v2#S1); [RSQKit, G3](https://everse.software/RSQKit/how_do_you_use_AI_to_develop_quality_research_software))
* Ask the AI for diagnostic feedback before it changes anything: repeated code, deep nesting, long functions, tight coupling, magic numbers, inconsistent naming. Pick one issue and give a focused objective. *[Bounded autonomy and control · Proportionality]* ([Ten Rules, rule 10](https://github.com/poldracklab/10sr_ai_assisted_coding/blob/f1832c85d9b67e7943799c4a95315472f5e006e1/paper/rules/quality/rule10.md))
* Refactor one thing at a time with behaviour-preserving tests in place, and revert changes that break code, slow it down or bring no clear benefit. *[Verifiability and independent acceptance]* ([Ten Rules, rule 10](https://github.com/poldracklab/10sr_ai_assisted_coding/blob/f1832c85d9b67e7943799c4a95315472f5e006e1/paper/rules/quality/rule10.md); [RSQKit, Q5](https://everse.software/RSQKit/editor_integrated_local_assistant))
* Ask for the simplest solution: trim unnecessarily complex code and verbose documentation, choose the leanest root-cause fix, and pull the AI back from over-broad changes. *[Proportionality]* ([Microsoft, CC2, Table II(b)](https://arxiv.org/abs/2611.28996v1))
* Track whether the AI is helping, not how much it produces. Useful questions: how many suggestions are useful after review, how much maintainer time they take, whether they create quality debt, and whether they produce duplicate or low-value activity. *[Verifiability and independent acceptance · Proportionality]* ([RSQKit, Q9](https://everse.software/RSQKit/ci_pr_repository_agents))
* Ask from time to time whether this is still helping, whether the review burden is reasonable, whether the project is easier to understand, and whether a lower-intensity practice would do. *[Proportionality]* ([RSQKit, CC8](https://everse.software/RSQKit/cross_cutting_practices))
* Where review is automated, rely on independent tests, invariants and reproducible checks, and consider a separate review agent that checks the other agent's work before people look at it. *[Verifiability and independent acceptance]* ([RSQKit, U9](https://everse.software/RSQKit/ai_usecases_across_the_spectrum); [Microsoft, DV4, Table II(a)](https://arxiv.org/abs/2611.28996v1))
* Keep structural controls in place around autonomous agents, such as branch protection, required reviews and approval gates, so that AI activity can't bypass normal checks. Hold consequential changes for human sign-off. *[Bounded autonomy and control · Human accountability]* ([RSQKit, Q9](https://everse.software/RSQKit/ci_pr_repository_agents); [Microsoft, DV4, Table II(a)](https://arxiv.org/abs/2611.28996v1))
* Don't let maintenance become churn. If an update or refactor brings no clear benefit or adds unexplained behaviour, keep what you have. *[Proportionality]* ([RSQKit, U7](https://everse.software/RSQKit/ai_usecases_across_the_spectrum))

</details>
