---
# GENERATED from the authors' drafts (20-automate-instead-of-regenerating-code.md).
# Please don't edit by hand: send changes to the authors of this page.
theme: "environment"
theme_title: "Environmental sustainability"
area: "proportionate-use"
area_title: "Use AI in proportion to your needs"
order: 20
---

## Consider using LLMs to help build automation, such as scripts and workflows, rather than asking them to generate similar code on the fly each time.

*Principles: Sustainability · Verifiability and independent acceptance · Proportionality*

### Examples of aims for this guideline

* Use LLMs in a more sustainable way.
* Use LLMs in a way that is easier to verify.

<details markdown="1">
<summary><h3>Explanation and reasoning</h3></summary>

* An LLM is a probabilistic tool and can give different answers to the same request. Code generated afresh each time is a new thing to check each time. ([RSQKit, G2](https://everse.software/RSQKit/how_do_you_use_AI_to_develop_quality_research_software))
* Tests and specifications are what you keep when code may be rewritten or regenerated. The aim is to reproduce the behaviour that matters, not the same lines. ([RSQKit, CC2](https://everse.software/RSQKit/cross_cutting_practices))
* Conventional automation such as CI, scripts and scheduled jobs comes first. Agents earn their place on problems these don't already solve, and automation that creates activity without useful outcomes is better simplified. ([RSQKit, U8](https://everse.software/RSQKit/ai_usecases_across_the_spectrum))
* Training and running LLMs uses a lot of energy, so work that a checked script can do once and repeat need not call the model again each time. ([SSI, section 1](https://www.software.ac.uk/guide/responsible-use-ai-research-software))
* Reproducibility is one of the four priorities RSQKit says to focus on when time is short. ([RSQKit, G1](https://everse.software/RSQKit/ai))

</details>

<details markdown="1">
<summary><h3>Operational suggestions</h3></summary>

* Ask the LLM to write a script, workflow or skill for a task you repeat, then run that, rather than asking it to produce the result or similar code on the fly each time. *[Sustainability · Verifiability and independent acceptance]* ([RSQKit, U8](https://everse.software/RSQKit/ai_usecases_across_the_spectrum); [Microsoft, DV1, Table II(a)](https://arxiv.org/abs/2611.28996v1))
* Start with conventional automation, such as scripts, CI and scheduled jobs, and keep agents for problems these don't already solve. *[Proportionality · Sustainability]* ([RSQKit, U8](https://everse.software/RSQKit/ai_usecases_across_the_spectrum))
* Make the commands understandable and runnable without AI. *[Verifiability and independent acceptance · Sustainability]* ([RSQKit, U8](https://everse.software/RSQKit/ai_usecases_across_the_spectrum))
* Review and test the generated automation once, with tests that describe the behaviour you need, and keep using that checked version. *[Verifiability and independent acceptance]* ([RSQKit, CC2](https://everse.software/RSQKit/cross_cutting_practices); [RSQKit, G3](https://everse.software/RSQKit/how_do_you_use_AI_to_develop_quality_research_software))
* If you do have to regenerate code, check it against the same tests, so that you reproduce the behaviour and not the lines. *[Verifiability and independent acceptance]* ([RSQKit, CC2](https://everse.software/RSQKit/cross_cutting_practices))

</details>
