---
# GENERATED from the authors' drafts (22-estimate-and-disclose-the-footprint.md).
# Please don't edit by hand: send changes to the authors of this page.
theme: "environment"
theme_title: "Environmental sustainability"
area: "known-cost"
area_title: "Use AI at a cost you know and can justify"
order: 22
---

## Consider estimating the energy and carbon of your AI-assisted coding, and sharing how you did it, which model and hardware were involved, and what you did to save energy.

*Principles: Transparency, disclosure and provenance · Sustainability*

### Examples of aims for this guideline

* Estimate and disclose the energy and carbon of GenAI use in a coding session.
* Make your methods and their cost visible, so that others can use the metadata in environmental impact studies.
* Show that scientific gains can come from responsible scientific methods.

<details markdown="1">
<summary><h3>Explanation and reasoning</h3></summary>

* This is hard to do. The energy footprint depends on the data centre where the AI runs, and that information has to come from the model or the provider.
* Promoting scientific gains through responsible methods matters for the positive impact it can have on society, and raising awareness is one of the few tools available.
* Published details of the model and hardware let others reuse them as metadata in environmental impact studies.
* Norms for documenting AI use are still forming. They are expected to cover naming the systems used, describing the prompting approach and documenting validation. ([Ten Rules, discussion](https://arxiv.org/html/2510.22254v2#S3.SS0.SSS0.Px3))
* Energy use is best reported with the usual computational metrics, and measured next to performance. ([SSI stack, sections 1 and 3](https://www.software.ac.uk/guide/responsible-stack-edi-green-computing-and-ai))
* Authors are expected to disclose their use of AI and to stay responsible for the outcome. ([SSI, section 2](https://www.software.ac.uk/guide/responsible-use-ai-research-software))

</details>

<details markdown="1">
<summary><h3>Operational suggestions</h3></summary>

* Estimate the energy and carbon of GenAI use in a coding session, using calculators or tools. [List of calculators and tools: to add] *[Sustainability · Transparency, disclosure and provenance]*
* Publish and communicate the methods you used, the LLM and the hardware, and highlight the responsibilities involved. *[Transparency, disclosure and provenance · Human accountability]* ([SSI, section 2](https://www.software.ac.uk/guide/responsible-use-ai-research-software))
* Emphasise the optimisation and energy-saving techniques you used. *[Sustainability · Transparency, disclosure and provenance]*
* Put the model, the hardware and your estimate where you already disclose AI use: the README, the top of the relevant modules, and the methods section of a paper. *[Transparency, disclosure and provenance]* ([SSI, conclusions](https://www.software.ac.uk/guide/responsible-use-ai-research-software); [Ten Rules, discussion](https://arxiv.org/html/2510.22254v2#S3.SS0.SSS0.Px3))
* Report energy next to the usual computational metrics, and measure it alongside performance when you compare options. *[Sustainability · Verifiability and independent acceptance]* ([SSI stack, sections 1 and 3](https://www.software.ac.uk/guide/responsible-stack-edi-green-computing-and-ai))

</details>
