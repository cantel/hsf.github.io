---
theme: "ethics-equity"
theme_title: "Ethics and equity"
area: "community"
area_title: "Bring the community forward, together"
order: 24
---

## Prefer tools that others can afford and that you can easily leave

*Principles: Equity and access · Bounded autonomy and control· Proportionality*

### Examples of aims for this guideline

* Bring the community forward, together, as equitably as possible.
* Avoid financial risks from lock-in with individual commercial providers.
* Keep the ability to switch between different LLMs/coding tool providers. 
* Aim for a "democratisation" of access to LLMs that are fit for purpose, by finding what is fit for the task and investing time and effort in sustainable solutions.

<details markdown="1">
<summary><h3>Explanation and reasoning</h3></summary>

* If you have to change the provider of your coding tools (e.g. because your lab/university is changing contracts, or implementing a new platform), you want the process to be as painless as possible.
* A smaller/cheaper model that meets the need also generally uses less energy (with caveats!), so the same choice can fit both access and sustainability. ([SSI stack, sections 1 and 3](https://www.software.ac.uk/guide/responsible-stack-edi-green-computing-and-ai))
* The financial cost of LLMs for coding is (or is about to become) substantial. Compute-heavy / expensive systems can exclude under-resourced institutions and regions, while leaner / cheaper systems open access to more people. ([SSI stack, section 2](https://www.software.ac.uk/guide/responsible-stack-edi-green-computing-and-ai))
* AI tools could widen access to computational methods for people without software skills, but it could also limit this access to those who can afford them. ([Edinburgh vision statement, description](https://zenodo.org/records/20321134))
* In order to ensure transparent and open research underpinned and enhanced by research software, GenAI should ideally be placed within an open, reproducible, computational research enterprise. ([RSE-AI statement, Sustainability and transparency matter more than ever](https://github.com/Academic-Data-Science-Alliance/rse-ai-position-statement/blob/main/RSE-AI-Final_Statement.md))
* "Democratisation" does not necessarily mean widespread adoption of commercial frontier models. It can also mean finding what is fit for the task and investing time and effort in sustainable solutions, and avoiding using compute or paid resources without clear benefits. ([RSQKit, G2](https://everse.software/RSQKit/how_do_you_use_AI_to_develop_quality_research_software); [RSQKit, R8](https://everse.software/RSQKit/managed_or_cloud_coding_agents))
* Community services (e.g. arXiv) have a long-standing usefulness for the community. Part of this usefulness comes from being transparent and not having subscription models. LLMs and platforms for serving them could also follow that model, but will require resources (including technical professionals) for set up and maintenance. ([Smith, RSECon 26 talk notes](https://zenodo.org/records/22672891))

</details>

<details markdown="1">
<summary><h3>Operational suggestions</h3></summary>

* Keep your context, instructions and skills in plain files in the project, not only in one tool's memory, so you know where they are and can control them if you change tool. *[Bounded autonomy and control · Equity and access]* ([Ten Rules, rule 5](https://github.com/poldracklab/10sr_ai_assisted_coding/blob/f1832c85d9b67e7943799c4a95315472f5e006e1/paper/rules/context/rule5.md); [RSQKit, G3](https://everse.software/RSQKit/how_do_you_use_AI_to_develop_quality_research_software); [Microsoft, DV1, Table II(a)](https://arxiv.org/abs/2611.28996v1))
* Avoid lock-in with one provider, and advocate for common, accessible infrastructure. *[Equity and access · Bounded autonomy and control]*
* Look for what is fit for the task, and invest time and effort in sustainable solutions rather than defaulting to commercial frontier models. *[Equity and access · Sustainability]* ([SSI stack, section 2](https://www.software.ac.uk/guide/responsible-stack-edi-green-computing-and-ai)). A related suggestion to match the model to the task also fulfills other principles. *[Proportionality · Equity and access]* ([SSI stack, sections 1 and 3](https://www.software.ac.uk/guide/responsible-stack-edi-green-computing-and-ai))
* Ask which paid or shared compute a tool may use, and set limits on cost and time for agents. *[Bounded autonomy and control · Equity and access]* ([RSQKit, Q8](https://everse.software/RSQKit/managed_or_cloud_coding_agents); [RSQKit, CC5](https://everse.software/RSQKit/cross_cutting_practices); [RSQKit, CC7](https://everse.software/RSQKit/cross_cutting_practices))
* Before you build a shared workflow on a paid tool, check who in your team can afford it, so that the workflow doesn't leave colleagues out. *[Equity and access]* ([Edinburgh vision statement, description](https://zenodo.org/records/20321134))
* Going above and beyond: you can measure and use what you have saved (time/resources) to help improve commnunity services you rely on, accessibility tools, training and inclusion. *[Equity and access]* ([SSI stack, section 2](https://www.software.ac.uk/guide/responsible-stack-edi-green-computing-and-ai)), ([Smith, RSECon 26 talk notes](https://zenodo.org/records/22672891))




</details>
