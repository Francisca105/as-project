@ Priorities Prompt

```
Act as Senior Solutions Architect. Your task is to generate a project priority file @CaseStudyDescription.md based on the requirements @ExpertFunctionalRequirements.md, the user stories @ExpertUserStories.md, and the scenarios @ExpertQualityAttributeScenarios.md.

Prioritize all requirements (FR, US, QAS) using the following rules:

Priority Scale: Use a simple scale of P1 (Required), P2 (Recommended), and P3 (Desirable).

Rules:

Any requirement related to core functionality, such as login (FR1), is P1.

All security scenarios (QAS2) are P1.

Performance scenarios (QAS1) are P2, unless they apply to a P1 function, in which case they are also P1.

Administrative features (FR3) are P2.

Usability scenarios (QAS3) are P3 unless they prevent a P1 function.

Generate a Markdown table @LLMPriorities.md according to the template @TemplatePriorities.md
```