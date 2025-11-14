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

Generate a Markdown table @LLMPriorities.md with the following columns:

ID (e.g., FR1, US1, QAS1)
Requirement/Scenario
Priority (P1, P2, P3)
Justification (A brief explanation for the priority assigned based on the rules.)
Why does this work?
It's specific: you're not just asking to "prioritize." You're providing the data, the rules, and the output structure.
It's logical: LLM can easily follow your rules (e.g., "All security scenarios are P1") to provide a consistent result.
```