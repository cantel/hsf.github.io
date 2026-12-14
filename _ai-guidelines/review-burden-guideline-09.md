---
# GENERATED from the authors' drafts (09-small-incremental-changes.md).
# Please don't edit by hand: send changes to the authors of this page.
theme: "quality-trust"
theme_title: "Quality and trust"
area: "review-burden"
area_title: "Keep the review burden manageable for humans"
order: 9
---

## Consider working under version control in small, incremental changes: not so large that nobody can review them, and not so many at once that review is swamped.

*Principles: Bounded autonomy and control · Verifiability and independent acceptance*

### Examples of aims for this guideline

* Keep the review burden of AI-assisted work manageable for the people who have to review it.
* Keep reviewers able to understand and accept changes with confidence.

<details markdown="1">
<summary><h3>Explanation and reasoning</h3></summary>

* Broad requests produce several changes at once that you cannot evaluate. When something fails, nobody knows which change caused it. ([Ten Rules, rule 10](https://github.com/poldracklab/10sr_ai_assisted_coding/blob/f1832c85d9b67e7943799c4a95315472f5e006e1/paper/rules/quality/rule10.md))
* If you cannot understand a generated artefact, you cannot rely on it, so it has to be small enough to review. The larger the change, the harder it is to check scientific assumptions, units, thresholds and data handling. ([RSQKit, G3](https://everse.software/RSQKit/how_do_you_use_AI_to_develop_quality_research_software); [RSQKit, Q8](https://everse.software/RSQKit/managed_or_cloud_coding_agents))
* Small atomic changes keep `git blame` and the commit history useful when you debug later, and let you work out who changed what, why and when, even under time pressure. ([RSQKit, Q9](https://everse.software/RSQKit/ci_pr_repository_agents))
* A refactor that subtly changes behaviour is found at once when you test after each change, and a revert then costs one step. ([Ten Rules, rule 10](https://github.com/poldracklab/10sr_ai_assisted_coding/blob/f1832c85d9b67e7943799c4a95315472f5e006e1/paper/rules/quality/rule10.md))
* The opposite extreme has a cost too. An agent can make many small changes whose combined effect is hard to review, and machine-generated volume can become a second inbox with unmanageable priority. ([RSQKit, R10](https://everse.software/RSQKit/open_ended_autonomous_agents); [RSQKit, CC4](https://everse.software/RSQKit/cross_cutting_practices))

</details>

<details markdown="1">
<summary><h3>Operational suggestions</h3></summary>

* Use a version control system and work in small, incremental changes. Avoid pull requests that are too large, but don't stray the other way, with too many small changes landing at once. *[Bounded autonomy and control · Verifiability and independent acceptance]* ([RSQKit, Q5](https://everse.software/RSQKit/editor_integrated_local_assistant); [Ten Rules, rule 10](https://github.com/poldracklab/10sr_ai_assisted_coding/blob/f1832c85d9b67e7943799c4a95315472f5e006e1/paper/rules/quality/rule10.md); [RSQKit, CC4](https://everse.software/RSQKit/cross_cutting_practices))
* Ask for small, focused changes, one objective at a time, and avoid broad prompts such as "refactor this code" without explicit guidance. Say which refactor you want, or ask the AI to propose strategies first and choose one yourself. *[Bounded autonomy and control]* ([Ten Rules, rule 10](https://github.com/poldracklab/10sr_ai_assisted_coding/blob/f1832c85d9b67e7943799c4a95315472f5e006e1/paper/rules/quality/rule10.md); [RSQKit, G3](https://everse.software/RSQKit/how_do_you_use_AI_to_develop_quality_research_software))
* Commit working code before a major change so you can revert, and commit after each verified step so that a revert costs one step. *[Bounded autonomy and control · Verifiability and independent acceptance]* ([Ten Rules, rule 10](https://github.com/poldracklab/10sr_ai_assisted_coding/blob/f1832c85d9b67e7943799c4a95315472f5e006e1/paper/rules/quality/rule10.md); [Ten Rules, discussion](https://arxiv.org/html/2510.22254v2#S3.SS0.SSS0.Px2))
* Ask the AI to break a broad refactoring into smaller steps, and review each patch as it comes. *[Bounded autonomy and control · Verifiability and independent acceptance]* ([RSQKit, Q5](https://everse.software/RSQKit/editor_integrated_local_assistant))
* Give the AI its own branch or separate checkout. Inspect individual changes and pull in only the ones you understand and approve. *[Bounded autonomy and control]* ([RSQKit, Q5](https://everse.software/RSQKit/editor_integrated_local_assistant); [RSQKit, CC9](https://everse.software/RSQKit/cross_cutting_practices))
* Watch for small "helpful" changes slipped into a larger edit, such as renamed variables, changed defaults, altered tolerances or added dependencies. *[Verifiability and independent acceptance]* ([RSQKit, Q5](https://everse.software/RSQKit/editor_integrated_local_assistant))
* Judge size by the reviewer. If reviewing is harder than making the change directly, or unrelated code starts changing, reduce the AI's role. *[Proportionality · Bounded autonomy and control]* ([RSQKit, U3](https://everse.software/RSQKit/ai_usecases_across_the_spectrum))
* Limit how many changes go to review at once. Rate limits, labels, a staging area for machine-generated changes and maintainer opt-in review all help. *[Bounded autonomy and control]* ([RSQKit, CC4](https://everse.software/RSQKit/cross_cutting_practices))
* Keep changes atomic enough that the rationale for each can be tied to a specific issue, requirement or decision. *[Transparency, disclosure and provenance]* ([RSQKit, Q9](https://everse.software/RSQKit/ci_pr_repository_agents))

</details>
