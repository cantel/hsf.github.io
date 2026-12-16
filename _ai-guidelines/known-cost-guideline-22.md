---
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

* Measuring the environmental impact of GenAI use is not an easy task. The energy footprint depends on the data centre where the AI runs, and that information has to come from the model or the provider, and often this is considered sensitive data and it is not shared. Some relevant literature / examples as of 12/2026 are here: ([CLEER dashboard](https://cleerdash.sustainableaigroup.com/)), ([Joule (2026) 102430](https://arxiv.org/abs/2509.20241)), ([OpenAI 2026 paper](https://openai.com/index/how-much-water-and-electricity-does-ai-use/))
* Institutions who can host local models will make decision on which infrastructure you use and which hardware is bought for serving these models. Green computing practice includes favouring providers with verified renewable commitments, extending hardware lifetimes, auditing procurement chains and asking for recycling documentation. ([SSI stack, sections 1 and 2](https://www.software.ac.uk/guide/responsible-stack-edi-green-computing-and-ai))
* Published details of the model and hardware let others reuse them as metadata in environmental impact studies.
* Norms for documenting AI use and its impact are still forming. ([Ten Rules, discussion](https://arxiv.org/html/2510.22254v2#S3.SS0.SSS0.Px3))
* Energy use can be reported with the usual computational metrics, and measured next to performance. ([SSI stack, sections 1 and 3](https://www.software.ac.uk/guide/responsible-stack-edi-green-computing-and-ai))
* Authors are encouraged to disclose their use of AI, as well as their impact. ([SSI, section 2](https://www.software.ac.uk/guide/responsible-use-ai-research-software))
* Promoting scientific gains through responsible methods is important for the positive impact it can have on society and eventually on AI providers. 
</details>

<details markdown="1">
<summary><h3>Operational suggestions</h3></summary>

* Estimate the energy and carbon of GenAI use in a coding session, using calculators or tools. Some examples of online calculators are here: [EcoLogits Calculator](https://calculator.ecologits.ai/), [CLEER](https://cleerdash.sustainableaigroup.com/). *[Sustainability · Transparency, disclosure and provenance]*
* Publish and communicate the methods you used, the LLM and the hardware, and highlight the responsibilities involved. *[Transparency, disclosure and provenance · Human accountability]* ([SSI, section 2](https://www.software.ac.uk/guide/responsible-use-ai-research-software))
* If available, emphasise the optimisations and energy-saving techniques that you used (including matching models to the task). *[Sustainability · Transparency, disclosure and provenance]*
* Put the model, the hardware assumptions and your estimate where you already disclose AI use: the README, the top of the relevant modules, and the methods section of a paper. *[Transparency, disclosure and provenance]* ([SSI, conclusions](https://www.software.ac.uk/guide/responsible-use-ai-research-software); [Ten Rules, discussion](https://arxiv.org/html/2510.22254v2#S3.SS0.SSS0.Px3))
* Report energy next to the usual computational metrics, and measure it alongside performance when you compare options. *[Sustainability · Verifiability and independent acceptance]* ([SSI stack, sections 1 and 3](https://www.software.ac.uk/guide/responsible-stack-edi-green-computing-and-ai))
* Advocate for more transparency from industry and data centre providers. *[Transparency, disclosure and provenance · Sustainability]*
* When hardware is bought for local model hosting, ask for transparent recycling documentation, plan for longer lifetimes and check the sourcing of the supply chain. *[Sustainability · Equity and access]* ([SSI stack, section 1](https://www.software.ac.uk/guide/responsible-stack-edi-green-computing-and-ai))
* Work with your institution to add environmental criteria to the use of infrastructure and to hardware procurement. *[Sustainability]* ([SSI stack, sections 1 and 2](https://www.software.ac.uk/guide/responsible-stack-edi-green-computing-and-ai))

</details>
