---
theme: "skills-careers"
theme_title: "Skills and careers"
area: "recognition"
area_title: "Stay recognised and employable, AI or not"
order: 17
---

## Consider sharing and explaining how your results were obtained and checked.

*Principles: Transparency, disclosure and provenance · Human accountability · Verifiability and independent acceptance · Equity and access*

### Examples of aims for this guideline

* Stay recognised and employable regardless of how much you use AI coding tools.
* Increase understanding of how results are obtained, as there are several ways to do so using AI assistance.

<details markdown="1">
<summary><h3>Explanation and reasoning</h3></summary>

* The person responsible for a research output has to be able to explain how a generated artefact was checked. ([RSQKit, CC3](https://everse.software/RSQKit/cross_cutting_practices))
* Human authors need to answer for the quality, correctness and provenance of their code and results, beyond "the AI wrote this". ([SSI, conclusions](https://www.software.ac.uk/guide/responsible-use-ai-research-software); [Ten Rules, discussion](https://arxiv.org/html/2510.22254v2#S3.SS0.SSS0.Px1))
* Reviewers and editors may find AI-generated code hard to assess, so a clear explanation matters. ([SSI, section 1](https://www.software.ac.uk/guide/responsible-use-ai-research-software))
* Norms for documenting AI use are still forming. They are expected to cover naming the systems used, describing the prompting approach and documenting validation. ([Ten Rules, discussion](https://arxiv.org/html/2510.22254v2#S3.SS0.SSS0.Px3))
* Black-box AI makes transparency and reproducibility hard. AI usage standards and explainable-AI techniques can help others validate and reuse the work. ([SSI, section 2](https://www.software.ac.uk/guide/responsible-use-ai-research-software))
* When time is short, reproducibility and transparency should be as important as obtaining results. ([RSQKit, G1](https://everse.software/RSQKit/ai))

</details>

<details markdown="1">
<summary><h3>Operational suggestions</h3></summary>

* Say in the methods of a paper which AI systems and tools were used, how they were prompted and how you validated the output. *[Transparency, disclosure and provenance]* ([RSE-AI statement, Sustainability and transparency matter more than ever](https://github.com/Academic-Data-Science-Alliance/rse-ai-position-statement/blob/main/RSE-AI-Final_Statement.md); [Ten Rules, discussion](https://arxiv.org/html/2510.22254v2#S3.SS0.SSS0.Px3))
* Disclose LLM use in the README and at the top of the relevant modules. For a journal submission, describe in the cover letter and the relevant sections how generative AI was used and what human review took place. *[Transparency, disclosure and provenance · Human accountability]* ([SSI, conclusions](https://www.software.ac.uk/guide/responsible-use-ai-research-software))
* Follow the guidance on AI and authorship from publishers and editors (COPE and WAME) that the SSI guide points to. *[Transparency, disclosure and provenance]* ([SSI, section 2](https://www.software.ac.uk/guide/responsible-use-ai-research-software))
* Practise explaining what changed, why, and how it was checked, to a colleague and to a reviewer who has never seen the code. *[Human accountability · Verifiability and independent acceptance]* ([RSQKit, Q5](https://everse.software/RSQKit/editor_integrated_local_assistant); [RSQKit, CC3](https://everse.software/RSQKit/cross_cutting_practices))
* Describe the evidence behind your results, such as independent tests, invariants, reference outputs and domain review, and not only that the tests pass. *[Verifiability and independent acceptance]* ([RSQKit, U4](https://everse.software/RSQKit/ai_usecases_across_the_spectrum); [RSQKit, CC2](https://everse.software/RSQKit/cross_cutting_practices))
* Keep a record as you go of where AI assistance affected analysis code, dependencies, reproducibility or published outputs, so there is something to explain later. *[Transparency, disclosure and provenance]* ([RSQKit, Q3](https://everse.software/RSQKit/conversational_creation_with_zip_files_etc); [RSQKit, CC6](https://everse.software/RSQKit/cross_cutting_practices))
* Publish the scripts and evaluation data you build in a FAIR repository, so that others can reuse them. *[Transparency, disclosure and provenance · Equity and access]* ([SSI stack, section 3](https://www.software.ac.uk/guide/responsible-stack-edi-green-computing-and-ai))
* Put code and project artefacts through peer review. *[Verifiability and independent acceptance · Transparency, disclosure and provenance]* ([RSE-AI statement, Sustainability and transparency matter more than ever](https://github.com/Academic-Data-Science-Alliance/rse-ai-position-statement/blob/main/RSE-AI-Final_Statement.md))

</details>
