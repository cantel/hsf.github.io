---
# GENERATED from the authors' drafts (07-explain-what-you-submit.md).
# Please don't edit by hand: send changes to the authors of this page.
theme: "quality-trust"
theme_title: "Quality and trust"
area: "review-burden"
area_title: "Keep the review burden manageable for humans"
order: 7
---

## Consider holding AI-assisted work to the standard you would apply to work written by hand: you can explain what you submit.

*Principles: Human accountability · Verifiability and independent acceptance · Transparency, disclosure and provenance*

### Examples of aims for this guideline

* Keep the review burden of AI-assisted work manageable for the people who have to review it.
* Keep reviewers able to understand and accept changes with confidence.

<details markdown="1">
<summary><h3>Explanation and reasoning</h3></summary>

* A generated branch, patch or pull request is a candidate contribution, not an accepted one. The question is whether a person understands it, accepts it and can explain why it is correct. ([RSQKit, CC3](https://everse.software/RSQKit/cross_cutting_practices))
* Plausible, familiar-looking work can still be wrong, so it deserves the same critical review as work from outside the project team. ([RSQKit, Q8](https://everse.software/RSQKit/managed_or_cloud_coding_agents))
* Responsibility stays with the person. "The AI wrote it" is not a defence, and you are expected to understand an implementation well enough to defend it. ([Ten Rules, discussion](https://arxiv.org/html/2510.22254v2#S3.SS0.SSS0.Px1))
* AI-generated activity can look useful while consuming review capacity: duplicate issues, noisy comments, plausible but low-value pull requests and broad refactors. ([RSQKit, CC4](https://everse.software/RSQKit/cross_cutting_practices))
* A workflow that turns a researcher or maintainer into a rubber stamp is not a quality workflow. ([RSQKit, G3](https://everse.software/RSQKit/how_do_you_use_AI_to_develop_quality_research_software))
* When AI work arrives as an ordinary-looking pull request, it can become unclear who owns the change, who checked it and why it is correct. ([RSQKit, R9](https://everse.software/RSQKit/ci_pr_repository_agents))

</details>

<details markdown="1">
<summary><h3>Operational suggestions</h3></summary>

* Hold yourself and others to the same standard as before Gen-AI: as a developer, be able to explain what you submit. *[Human accountability]* ([RSQKit, CC3](https://everse.software/RSQKit/cross_cutting_practices); [RSQKit, Q5](https://everse.software/RSQKit/editor_integrated_local_assistant))
* Follow the same practices as earlier for pull requests:
  * Keep each one specific, with a single objective. *[Bounded autonomy and control]* ([Ten Rules, rule 10](https://github.com/poldracklab/10sr_ai_assisted_coding/blob/f1832c85d9b67e7943799c4a95315472f5e006e1/paper/rules/quality/rule10.md); [RSQKit, G3](https://everse.software/RSQKit/how_do_you_use_AI_to_develop_quality_research_software))
  * Show the tests that go with the change, and say whether tests were added or updated. *[Verifiability and independent acceptance]* ([Ten Rules, rule 6](https://github.com/poldracklab/10sr_ai_assisted_coding/blob/f1832c85d9b67e7943799c4a95315472f5e006e1/paper/rules/testing/rule6.md); [RSQKit, Q5](https://everse.software/RSQKit/editor_integrated_local_assistant))
  * Commit incrementally and write a good commit story, with the rationale for each change. *[Transparency, disclosure and provenance]* ([RSQKit, Q5](https://everse.software/RSQKit/editor_integrated_local_assistant); [RSQKit, Q9](https://everse.software/RSQKit/ci_pr_repository_agents); [Ten Rules, rule 10](https://github.com/poldracklab/10sr_ai_assisted_coding/blob/f1832c85d9b67e7943799c4a95315472f5e006e1/paper/rules/quality/rule10.md))
  * Show the intent and design behind the change, as in the guidelines on context and intent and on project planning. *[Transparency, disclosure and provenance]* ([Ten Rules, rule 4](https://github.com/poldracklab/10sr_ai_assisted_coding/blob/f1832c85d9b67e7943799c4a95315472f5e006e1/paper/rules/context/rule4.md))
* Before you submit, check what changed: which files, whether only the expected ones, whether behaviour changed, whether tests were added or updated, and whether defaults, tolerances or dependencies changed. *[Verifiability and independent acceptance]* ([RSQKit, Q5](https://everse.software/RSQKit/editor_integrated_local_assistant))
* Start from the original task or issue and check that the change does it. Don't let a useful-looking branch redefine the task afterwards. *[Human accountability · Verifiability and independent acceptance]* ([RSQKit, Q8](https://everse.software/RSQKit/managed_or_cloud_coding_agents))
* Ask the agent to summarise what it changed and why, what it ran, what it did not verify and what it assumed. Then check the branch yourself. *[Verifiability and independent acceptance]* ([RSQKit, Q8](https://everse.software/RSQKit/managed_or_cloud_coding_agents))
* Own the commit message and rationale yourself, even if the agent drafts the text, and commit only changes you understand. *[Human accountability]* ([RSQKit, Q5](https://everse.software/RSQKit/editor_integrated_local_assistant); [RSQKit, Q7](https://everse.software/RSQKit/constrained_local_tool_using_agents))
* As a reviewer, treat AI-prepared work as candidate work and review it as critically as work from outside the project team. *[Verifiability and independent acceptance · Human accountability]* ([RSQKit, Q8](https://everse.software/RSQKit/managed_or_cloud_coding_agents))
* Mark AI-assisted pull requests and comments so reviewers can see them, and mark generated content as AI-generated and human-reviewed. *[Transparency, disclosure and provenance]* ([RSQKit, Q9](https://everse.software/RSQKit/ci_pr_repository_agents); [Microsoft, CC6, Table II(b)](https://arxiv.org/abs/2611.28996v1))
* Protect reviewer attention: don't expect every AI-generated suggestion to be reviewed, and consider rate limits, labels, a staging area for machine-generated changes and maintainer opt-in review. *[Bounded autonomy and control]* ([RSQKit, CC4](https://everse.software/RSQKit/cross_cutting_practices))

</details>
