---
# GENERATED from the authors' drafts (05-keep-non-ai-skills-sharp.md).
# Please don't edit by hand: send changes to the authors of this page.
theme: "quality-trust"
theme_title: "Quality and trust"
area: "check-and-trust"
area_title: "Stay able to check and trust your code and results"
order: 5
---

## Consider setting time aside to keep your non-AI skills sharp: they are what you judge AI output with.

*Principles: Capability preservation · Verifiability and independent acceptance · Human accountability*

### Examples of aims for this guideline

* Be able to check the quality of code written with AI.
* Be able to trust the results that code produces.

<details markdown="1">
<summary><h3>Explanation and reasoning</h3></summary>

* Using AI well depends on judging what it produces, and that judgement does not appear on its own as AI use grows. Without it, plausible but incomplete or wrong answers are harder to spot. ([RSQKit, U9](https://everse.software/RSQKit/ai_usecases_across_the_spectrum))
* Automated tests may not catch everything. Passing a generated test suite is not evidence that the science is right, and designing good checks takes expertise. ([RSQKit, U4](https://everse.software/RSQKit/ai_usecases_across_the_spectrum); [RSQKit, U9](https://everse.software/RSQKit/ai_usecases_across_the_spectrum))
* A person who only reviews, and no longer creates or investigates, can build false familiarity quickly. ([RSQKit, G3](https://everse.software/RSQKit/how_do_you_use_AI_to_develop_quality_research_software))
* Without fluency in the basics, AI use drifts towards accepting code you cannot evaluate, debug or maintain. Heavy reliance can also get in the way of learning to code and to troubleshoot. ([Ten Rules, rule 2](https://github.com/poldracklab/10sr_ai_assisted_coding/blob/f1832c85d9b67e7943799c4a95315472f5e006e1/paper/rules/prep/rule2.md); [SSI, section 2](https://www.software.ac.uk/guide/responsible-use-ai-research-software))
* If you yourself are unable to code a simple version of an automated task, the fully automated system is unlikely to be trustworthy. ([RSQKit, U9](https://everse.software/RSQKit/ai_usecases_across_the_spectrum))

</details>

<details markdown="1">
<summary><h3>Operational suggestions</h3></summary>

* Allocate time to hone your non-AI skills, so that you can apply critical thinking and judge outputs from experience, beyond what automated tests catch. *[Capability preservation · Verifiability and independent acceptance]* ([RSQKit, U9](https://everse.software/RSQKit/ai_usecases_across_the_spectrum); [SSI, section 2](https://www.software.ac.uk/guide/responsible-use-ai-research-software))
* Build fluency in at least one programming language and the basic concepts before relying on AI. Keep the decomposition, abstractions and architecture decisions wherever domain expertise or method is involved. *[Capability preservation · Human accountability]* ([Ten Rules, rule 2](https://github.com/poldracklab/10sr_ai_assisted_coding/blob/f1832c85d9b67e7943799c4a95315472f5e006e1/paper/rules/prep/rule2.md))
* See AI as an assistant to help your work along, rather than take control of your work. *[Capability preservation]*
* Use AI as a teacher: Ask it to suggest different methods to solve a problem, to critique your code, or to explain a behaviour or function with examples. *[Capability preservation]*
* Use AI to learn, not to replace learning: ask it to explain each line of code, and write your own learning notes. Aim to have conversations to improve your understanding. *[Capability preservation]* ([Microsoft, MW3, Table II(b)](https://arxiv.org/abs/2611.28996v1); [RSQKit, Q1](https://everse.software/RSQKit/conversational_interaction))
* Now and then, do the manual equivalent of a task you normally do with AI: write the code yourself, trace it, work out the tests, form a hypothesis, make the change and evaluate it. *[Capability preservation]* ([RSQKit, U9](https://everse.software/RSQKit/ai_usecases_across_the_spectrum))
* Treat an AI answer as a hypothesis to check. Ask it what could be wrong, what it is assuming, what you should verify and what evidence would confirm the answer, then check against documentation, tests or examples. *[Verifiability and independent acceptance]* ([RSQKit, Q1](https://everse.software/RSQKit/conversational_interaction))
* Before you accept a change, check that you can say what changed, why, and how it was checked. If you can't, you have lost control of the change. *[Human accountability · Verifiability and independent acceptance]* ([RSQKit, Q5](https://everse.software/RSQKit/editor_integrated_local_assistant); [RSQKit, Q7](https://everse.software/RSQKit/constrained_local_tool_using_agents))
* Keep generated artefacts small enough for you to understand. If you can't understand the code, documentation or output, you can't rely on it. *[Verifiability and independent acceptance · Human accountability]* ([RSQKit, G3](https://everse.software/RSQKit/how_do_you_use_AI_to_develop_quality_research_software); [Microsoft, CC5, Table II(b)](https://arxiv.org/abs/2611.28996v1))
* Keep mentoring and learning with people: Maintain face-to-face time and whiteboard sessions with newcomers, and bring AI in afterwards for implementation and checking. *[Capability preservation]* ([Microsoft, MW7, Table II(b)](https://arxiv.org/abs/2611.28996v1))

</details>
