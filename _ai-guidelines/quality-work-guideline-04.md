---
# GENERATED from the authors' drafts (04-design-tests-before-coding.md).
# Please don't edit by hand: send changes to the authors of this page.
theme: "quality-trust"
theme_title: "Quality and trust"
area: "quality-work"
area_title: "More quality work, not more code"
order: 4
---

## Designing robust tests before you code helps verification keep pace with the code.

*Principles: Verifiability and independent acceptance · Human accountability · Bounded autonomy and control*

### Examples of aims for this guideline

* Develop or refactor code with LLMs so that it carries less technical debt, not more.
* Speed up work you could confidently do yourself but that would take a lot of time.

<details markdown="1">
<summary><h3>Explanation and reasoning</h3></summary>

* Code arrives faster with AI, so checks have to be ready before it does. Automated checks stop that speed from turning into technical debt. ([Ten Rules, rule 7](https://github.com/poldracklab/10sr_ai_assisted_coding/blob/f1832c85d9b67e7943799c4a95315472f5e006e1/paper/rules/testing/rule7.md))
* Tests give people and AI tools a stable target and keep the intended behaviour apart from the implementation. They are also harder to misread than prose. ([RSQKit, CC2](https://everse.software/RSQKit/cross_cutting_practices); [Ten Rules, rule 6](https://github.com/poldracklab/10sr_ai_assisted_coding/blob/f1832c85d9b67e7943799c4a95315472f5e006e1/paper/rules/testing/rule6.md))
* A model can edit tests until they pass, add placeholder data or mocks, and claim success on shallow validation. An agent can make tests pass by weakening them. ([Ten Rules, rule 6](https://github.com/poldracklab/10sr_ai_assisted_coding/blob/f1832c85d9b67e7943799c4a95315472f5e006e1/paper/rules/testing/rule6.md); [RSQKit, Q7](https://everse.software/RSQKit/constrained_local_tool_using_agents))
* Passing a generated test suite is not evidence that the science is right. Scientific correctness stays anchored in the research, so the checks have to as well. ([RSQKit, U4](https://everse.software/RSQKit/ai_usecases_across_the_spectrum); [Ten Rules, rule 9](https://github.com/poldracklab/10sr_ai_assisted_coding/blob/f1832c85d9b67e7943799c4a95315472f5e006e1/paper/rules/quality/rule9.md))
* Reading every generated line works for a small artefact but not for repository-wide or agentic work. At higher intensities, evaluation leans more on independent tests, invariants and reproducible checks, and those still take expertise to design. ([RSQKit, U9](https://everse.software/RSQKit/ai_usecases_across_the_spectrum))
* An LLM is a probabilistic tool, not a person. It can give different answers to the same request, and asking it to check its own work is not a control. ([RSQKit, G2](https://everse.software/RSQKit/how_do_you_use_AI_to_develop_quality_research_software))

</details>

<details markdown="1">
<summary><h3>Operational suggestions</h3></summary>

* Where verification is specific to your domain, check the research correctness of the output in a meaningful way. With a non-deterministic system, one passing run says little. *[Verifiability and independent acceptance · Human accountability]* ([RSQKit, G1](https://everse.software/RSQKit/ai); [RSQKit, G2](https://everse.software/RSQKit/how_do_you_use_AI_to_develop_quality_research_software); [Ten Rules, rule 9](https://github.com/poldracklab/10sr_ai_assisted_coding/blob/f1832c85d9b67e7943799c4a95315472f5e006e1/paper/rules/quality/rule9.md))
* Before you start, outline how you will be able to evaluate the correctness of the solution. *[Verifiability and independent acceptance]* ([Ten Rules, rule 4](https://github.com/poldracklab/10sr_ai_assisted_coding/blob/f1832c85d9b67e7943799c4a95315472f5e006e1/paper/rules/context/rule4.md); [Ten Rules, rule 2](https://github.com/poldracklab/10sr_ai_assisted_coding/blob/f1832c85d9b67e7943799c4a95315472f5e006e1/paper/rules/prep/rule2.md)) Some ways to do it:
  * Complicated array manipulations are rarely understandable by reading, so judge the result against small cases you can work out by hand, a known dataset or a reference output. Check library defaults when the two disagree. *[Verifiability and independent acceptance]* ([RSQKit, Q2](https://everse.software/RSQKit/conversational_artefact_creation); [Ten Rules, rule 9](https://github.com/poldracklab/10sr_ai_assisted_coding/blob/f1832c85d9b67e7943799c4a95315472f5e006e1/paper/rules/quality/rule9.md))
  * Get the model to show its work: ask it to state its reasoning, assumptions and uncertainty, and to point to the code locations or documents each claim rests on. Treat that as material to check, not as proof. *[Transparency, disclosure and provenance · Verifiability and independent acceptance]* ([Microsoft, CC4, Table II(b)](https://arxiv.org/abs/2611.28996v1); [Microsoft, DV3, Table II(a)](https://arxiv.org/abs/2611.28996v1); [RSQKit, G2](https://everse.software/RSQKit/how_do_you_use_AI_to_develop_quality_research_software))
  * Look at plots before and after a cut (or any change), using the same inputs, and check that the difference is the one you expect. *[Verifiability and independent acceptance]* ([RSQKit, Q5](https://everse.software/RSQKit/editor_integrated_local_assistant))
  * Try out how an LLM can evaluate histogram results: from the plot itself (computer vision on plots) or from the numeric bin contents. Have a person or a different system check whatever it concludes. [Link to the LLM knowledge exchange meeting at CERN: to add] *[Verifiability and independent acceptance]* ([RSQKit, CC2](https://everse.software/RSQKit/cross_cutting_practices))
* Write acceptance tests before implementation, from domain examples or stated requirements and not from the generated code: the normal path, edge cases, error conditions and domain requirements. *[Verifiability and independent acceptance]* ([Ten Rules, rule 6](https://github.com/poldracklab/10sr_ai_assisted_coding/blob/f1832c85d9b67e7943799c4a95315472f5e006e1/paper/rules/testing/rule6.md); [RSQKit, CC2](https://everse.software/RSQKit/cross_cutting_practices); [RSQKit, Q2](https://everse.software/RSQKit/conversational_artefact_creation))
* Write down the properties that should always hold, such as conservation laws or probabilities that can't sum above one, and test them. Add explicit error bounds where numerical behaviour matters. *[Verifiability and independent acceptance]* ([RSQKit, U4](https://everse.software/RSQKit/ai_usecases_across_the_spectrum))
* Ask the AI for edge cases and failure modes, with the reason and the relevance to your use case for each, then choose which to implement yourself. *[Verifiability and independent acceptance · Human accountability]* ([Ten Rules, rule 7](https://github.com/poldracklab/10sr_ai_assisted_coding/blob/f1832c85d9b67e7943799c4a95315472f5e006e1/paper/rules/testing/rule7.md))
* Phrase the request as "implement X to pass these tests", and tell the agent not to change the tests. Check the diff of the test files after each step, and look for edited tolerances, placeholder data, mocks and tests that pass without checking anything. *[Bounded autonomy and control · Verifiability and independent acceptance]* ([Ten Rules, rule 6](https://github.com/poldracklab/10sr_ai_assisted_coding/blob/f1832c85d9b67e7943799c4a95315472f5e006e1/paper/rules/testing/rule6.md); [RSQKit, Q7](https://everse.software/RSQKit/constrained_local_tool_using_agents))
* Before a refactor or reimplementation, capture the behaviour that matters as tests, for example as acceptance tests of a prototype. *[Verifiability and independent acceptance]* ([RSQKit, CC2](https://everse.software/RSQKit/cross_cutting_practices); [RSQKit, Q5](https://everse.software/RSQKit/editor_integrated_local_assistant))
* Let the AI help write tests, but have a person or a different AI system verify them, so that the same misunderstanding doesn't sit in both the code and its tests. Don't treat passing tests as proof of correctness. *[Verifiability and independent acceptance · Human accountability]* ([RSQKit, CC2](https://everse.software/RSQKit/cross_cutting_practices); [RSQKit, Q5](https://everse.software/RSQKit/editor_integrated_local_assistant))
* Write the high-level acceptance tests yourself, and keep a named owner for the tests and acceptance criteria. *[Human accountability]* ([RSQKit, G3](https://everse.software/RSQKit/how_do_you_use_AI_to_develop_quality_research_software))
* Set up test automation early, with CI or hooks that run the tests on every push, and make the tests runnable without AI. *[Verifiability and independent acceptance · Bounded autonomy and control]* ([Ten Rules, rule 7](https://github.com/poldracklab/10sr_ai_assisted_coding/blob/f1832c85d9b67e7943799c4a95315472f5e006e1/paper/rules/testing/rule7.md); [RSQKit, U8](https://everse.software/RSQKit/ai_usecases_across_the_spectrum))

</details>
