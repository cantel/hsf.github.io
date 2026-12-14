---
# GENERATED from the authors' drafts (06-audit-trail-for-coding-agents.md).
# Please don't edit by hand: send changes to the authors of this page.
theme: "quality-trust"
theme_title: "Quality and trust"
area: "check-and-trust"
area_title: "Stay able to check and trust your code and results"
order: 6
---

## Consider keeping an auditable trail of what your coding agents do, so you can later explain how a result came about.

*Principles: Transparency, disclosure and provenance · Human accountability · Bounded autonomy and control*

### Examples of aims for this guideline

* Be able to check the quality of code written with AI.
* Be able to trust the results that code produces.

<details markdown="1">
<summary><h3>Explanation and reasoning</h3></summary>

* Once AI tools can act, review is not only about the code. You may need to check what the tool did: files read or changed, commands and tests run, data and services accessed, branches, commits or pull requests created, the assumptions behind them, and what it did not verify. ([RSQKit, CC6](https://everse.software/RSQKit/cross_cutting_practices))
* Passing tests show that an agent acted, not that the result is right. An agent can make tests pass by weakening them or changing fixtures, which only a record of its actions will show. ([RSQKit, Q7](https://everse.software/RSQKit/constrained_local_tool_using_agents))
* A person remains accountable for a research output, and has to be able to explain how a generated artefact was checked. ([RSQKit, CC3](https://everse.software/RSQKit/cross_cutting_practices))
* When AI work enters a project through ordinary-looking changes, it can become unclear who owns the change, who checked it and why it is correct. A visible trail lets you answer who, what, why, where, when and how, even under time pressure. ([RSQKit, R9](https://everse.software/RSQKit/ci_pr_repository_agents); [RSQKit, Q9](https://everse.software/RSQKit/ci_pr_repository_agents))
* A prompt asking an agent to behave is guidance, not a control. Audit logs are one of the structural controls that do not depend on the model choosing correctly. ([RSQKit, CC7](https://everse.software/RSQKit/cross_cutting_practices))
* The authors of the Ten Rules expect community norms for documenting AI use to develop, including naming the AI systems used, describing the prompting approach and documenting validation. ([Ten Rules, discussion](https://arxiv.org/html/2510.22254v2#S3.SS0.SSS0.Px3))

</details>

<details markdown="1">
<summary><h3>Operational suggestions</h3></summary>

* Keep an auditable trail for coding agents. [Link to the how-to: to add] *[Transparency, disclosure and provenance · Human accountability]* ([RSQKit, CC6](https://everse.software/RSQKit/cross_cutting_practices); [RSQKit, Q7](https://everse.software/RSQKit/constrained_local_tool_using_agents))
* Keep command output and tool transcripts where practical. They are part of the trail for what happened. *[Transparency, disclosure and provenance]* ([RSQKit, Q7](https://everse.software/RSQKit/constrained_local_tool_using_agents))
* Record what the agent did, not just what it produced: files changed, commands and tests run, what it accessed, what it assumed and what it did not verify. Ask the agent for that summary at the end of a task, then check it against the branch or pull request yourself. *[Transparency, disclosure and provenance · Verifiability and independent acceptance]* ([RSQKit, CC6](https://everse.software/RSQKit/cross_cutting_practices); [RSQKit, Q8](https://everse.software/RSQKit/managed_or_cloud_coding_agents))
* Back up your instructions with audit logs and other structural controls such as least privilege and approval gates, and don't rely on telling the agent to behave. *[Bounded autonomy and control · Transparency, disclosure and provenance]* ([RSQKit, CC7](https://everse.software/RSQKit/cross_cutting_practices))
* Commit the agent's work in small atomic changes, with a rationale owned by the person who accepts it. That keeps `git blame` and the history useful when you debug later. *[Human accountability · Transparency, disclosure and provenance]* ([RSQKit, Q9](https://everse.software/RSQKit/ci_pr_repository_agents); [RSQKit, Q7](https://everse.software/RSQKit/constrained_local_tool_using_agents))
* Mark AI contributions where reviewers will see them: label AI-written comments, mark generated content as AI-generated and human-reviewed, and credit the AI as co-author on accepted code. *[Transparency, disclosure and provenance]* ([Microsoft, CC6, Table II(b)](https://arxiv.org/abs/2611.28996v1); [RSQKit, Q9](https://everse.software/RSQKit/ci_pr_repository_agents))
* Record where AI assistance affected analysis code, dependencies, reproducibility or published outputs. *[Transparency, disclosure and provenance]* ([RSQKit, Q3](https://everse.software/RSQKit/conversational_creation_with_zip_files_etc))
* Commit working code before an agent changes anything so you can roll back, set explicit limits on what it may modify, and watch it work instead of leaving it unattended. *[Bounded autonomy and control · Verifiability and independent acceptance]* ([Ten Rules, discussion](https://arxiv.org/html/2510.22254v2#S3.SS0.SSS0.Px2))
* Say in the methods of a paper which AI systems were used, how they were prompted and how the results were validated. *[Transparency, disclosure and provenance]* ([Ten Rules, discussion](https://arxiv.org/html/2510.22254v2#S3.SS0.SSS0.Px3))

</details>
