---
# GENERATED from the authors' drafts (19-match-tool-and-model-to-task.md).
# Please don't edit by hand: send changes to the authors of this page.
theme: "environment"
theme_title: "Environmental sustainability"
area: "proportionate-use"
area_title: "Use AI in proportion to your needs"
order: 19
---

## Consider matching the tool, and the model inside it, to what the task needs and no more.

*Principles: Proportionality · Sustainability*

### Examples of aims for this guideline

* Use AI in proportion to your needs.
* Use what is enough for the job.

<details markdown="1">
<summary><h3>Explanation and reasoning</h3></summary>

* Training and running large language models uses a lot of energy, which raises sustainability concerns. ([SSI, section 1](https://www.software.ac.uk/guide/responsible-use-ai-research-software))
* A smaller model that meets the need uses less energy, and leaner systems stay open to institutions with fewer resources. ([SSI stack, sections 1 and 2](https://www.software.ac.uk/guide/responsible-stack-edi-green-computing-and-ai))
* More capable tooling is not better by default. Higher-intensity use should solve a real problem, and the right answer is often less authority, less context, fewer tools or no AI for that task. ([RSQKit, CC8](https://everse.software/RSQKit/cross_cutting_practices))
* Environmental impact is on RSQKit's list of valid reasons not to use AI for a task. ([RSQKit, G2](https://everse.software/RSQKit/how_do_you_use_AI_to_develop_quality_research_software))
* A tool that does not fit the task also makes the work harder to check. A chat tool asked to regenerate a whole class loses the diff and the isolated test. ([Ten Rules, rule 3](https://github.com/poldracklab/10sr_ai_assisted_coding/blob/f1832c85d9b67e7943799c4a95315472f5e006e1/paper/rules/prep/rule3.md))
* More generated code, commits, comments or pull requests do not necessarily improve research software. ([RSQKit, G2](https://everse.software/RSQKit/how_do_you_use_AI_to_develop_quality_research_software))

</details>

<details markdown="1">
<summary><h3>Operational suggestions</h3></summary>

* Match the tool to the task: a chat for exploring a problem, an editor assistant for changes inside existing code, an agent for a well-specified and isolated piece of work. *[Proportionality · Sustainability]* ([Ten Rules, rule 3](https://github.com/poldracklab/10sr_ai_assisted_coding/blob/f1832c85d9b67e7943799c4a95315472f5e006e1/paper/rules/prep/rule3.md))
* Match the model to the task. Several tasks don't need very large models, so try the smallest one that meets the need, and write down why you chose it. *[Proportionality · Sustainability · Equity and access]* ([SSI stack, sections 1 and 3](https://www.software.ac.uk/guide/responsible-stack-edi-green-computing-and-ai))
* When using commercial LLM tools, opt in to automated features only where you need them. *[Proportionality · Bounded autonomy and control]* ([RSQKit, CC8](https://everse.software/RSQKit/cross_cutting_practices); [RSQKit, G3](https://everse.software/RSQKit/how_do_you_use_AI_to_develop_quality_research_software))
* Don't treat the number of tokens used as a sign of productivity. Judge the work by whether the software got better. *[Proportionality · Verifiability and independent acceptance]* ([RSQKit, G2](https://everse.software/RSQKit/how_do_you_use_AI_to_develop_quality_research_software); [RSQKit, G3](https://everse.software/RSQKit/how_do_you_use_AI_to_develop_quality_research_software))
* Start at the lowest intensity that fits and move up only when the work needs it. Now and then ask whether a lower-intensity practice would do. *[Proportionality]* ([RSQKit, CC8](https://everse.software/RSQKit/cross_cutting_practices); [RSQKit, G3](https://everse.software/RSQKit/how_do_you_use_AI_to_develop_quality_research_software))
* Treat efficiency as part of the engineering requirements, not an optional extra. *[Sustainability · Proportionality]* ([SSI stack, section 1](https://www.software.ac.uk/guide/responsible-stack-edi-green-computing-and-ai))

</details>
