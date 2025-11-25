# Project Statement: Architecting a Distributed Storage System (Google Drive)

## 0\. Student, Tool & Consent Identification

**Instructions:** Before starting, please fill in the table below.

1.  **Team:** Fill in your names and numbers.
2.  **Tool:** Choose **one** of the allowed LLMs.
3.  **Consent:** Read the **"Declaration of Consent"** at the bottom of this document. Type **"YES"** if you agree to participate in the research, or **"NO"** if you do not. Your choice has **no impact** on your grade.

| Field | Details |
| :--- | :--- |
| **Student 1 Name** | `[REPLACE WITH NAME]` |
| **Student 1 Number** | `[REPLACE WITH NUMBER]` |
| **Student 2 Name** | `[REPLACE WITH NAME]` |
| **Student 2 Number** | `[REPLACE WITH NUMBER]` |
| **Selected LLM** | `[CHOOSE ONE: Gemini / Claude / ChatGPT / DeepSeek]` |
| **LLM Version** | `[REPLACE WITH VERSION, e.g., 1.5 Pro, 3.5 Sonnet, 4o, V3]` |
| **Consent for Data Usage** | `[YES / NO]` |

-----

## 1\. Project Overview

**Objective:**
In this project, you will design the software architecture for a large-scale file storage and synchronization service similar to **Google Drive**. You will apply the **Attribute-Driven Design (ADD)** methodology to systematically transform requirements into a documented architecture.

**The Team Structure:**
You will work in **pairs**. However, your team has a third member: a **Large Language Model (LLM)** acting as your "Assistant Architect." You will be provided with a specific set of **Prompts** and **Templates**.

**The Workflow (LLM vs. Expert):**
Your role (as the Lead Architects) is to orchestrate the design process. For every step, there is a two-stage process:

1.  **Drafting (`LLM-` files):** You feed the prompt and context to the LLM. The output is saved as an `LLM-` file.
2.  **Refining (`Expert-` files):** You review the LLM's output for errors, hallucinations, or suboptimal decisions. You edit and refine the content to create the definitive version, saved as an `Expert-` file. **The `Expert-` files are the mandatory inputs for subsequent steps.**

-----

## 2\. Case Study Context

You are designing a system based on **Chapter 15: Design Google Drive** of the provided *System Design Interview* materials (`CaseStudyDescription.md`).

-----

## 3\. Methodology & Workflow

You will follow the ADD 3.0 lifecycle. You must execute the prompts in the order listed below.

**General Instructions:**

  * **The Prompt:** Copy the text from the provided `XX-Prompt...` file.
  * **The Context:** When a prompt asks for `@Expert...` files, you must provide the content of *your refined* `Expert-` files from the previous step, **not** the raw `LLM-` files.
  * **The Template:** Paste the content of the specified `@Template...` file so the LLM knows exactly how to format the output.
  * **The Persona:** Initialize the chat with `01-SoftwareArchitectPersona.md`.

### Phase 1: Architectural Drivers (Inputs)

*Goal: Establish the "Backlog" of requirements. Save specific files into the `Requirements/` subdirectories.*

1.  **Features:**
      * **Prompt:** `02-PromptFeatures.md` + `TemplateFeatures.md`.
      * **Save:** `Requirements/Features/LLMFeatures.md`.
      * **Action:** Review and refine based on Chapter 15.
      * **Save:** `Requirements/Features/ExpertFeatures.md`.

2.  **User Stories:**
      * **Prompt:** `03-PromptUsersStories.md` + Context: `ExpertFeatures.md` + `TemplateUserStories.md`.
      * **Save:** `Requirements/UserStories/LLMUserStories.md`.
      * **Action:** Review and refine.
      * **Save:** `Requirements/UserStories/ExpertUserStories.md`.

3.  **System Context:**
      * **Prompt:** `04-PromptSystemContext.md` + Context: `ExpertUserStories.md` + `TemplateSystemContext.md`.
      * **Save:** `Requirements/SystemContext/LLMSystemContext.md`.
      * **Action:** Validate the actors and diagram.
      * **Save:** `Requirements/SystemContext/ExpertSystemContext.md`.

4.  **Quality Attributes (QAs):**
      * **Prompt:** `05-PromptQualityAttributes.md` + `TemplateQualityAttributes.md`.
      * **Save:** `Requirements/QualityAttributes/LLMQualityAttributes.md`.
      * **Action:** Review and refine.
      * **Save:** `Requirements/QualityAttributes/ExpertQualityAttributes.md`.

5.  **QA Scenarios:**
      * **Prompt:** `06-PromptScenarios.md` + `TemplateQuality''quality''Scenarios.md`.
      * **Note:** You must run this for each relevant quality (e.g., Availability, Performance, Security).
      * **Save:** `Requirements/Scenarios/LLMQuality[Attribute]Scenarios.md`.
      * **Action:** Ensure scenarios are concrete.
      * **Save:** `Requirements/Scenarios/ExpertQuality[Attribute]Scenarios.md`.

6.  **Constraints:**
      * **Prompt:** `07-PromptConstraints.md` + `TemplateConstraints.md`.
      * **Save:** `Requirements/Constraints/LLMConstraints.md`.
      * **Action:** Review and refine.
      * **Save:** `Requirements/Constraints/ExpertConstraints.md`.

7.  **Prioritization:**
      * **Prompt:** `08-PromptPriorities.md` + Context: All `Expert-` files + `TemplatePriorities.md`.
      * **Save:** `Requirements/LLMPriorities.md`.
      * **Action:** Adjust priorities based on business goals.
      * **Save:** `Requirements/ExpertPriorities.md`.

### Phase 2: Planning & Setup

*Goal: Define the roadmap and initial structure.*

1.  **Design Plan (Roadmap):**
      * **Prompt:** `09-PromptDesignPlan.md` + Context: All `Expert-` requirements + `TemplateDesignPlan.md`.
      * **Save:** `Architecture/LLMDesignPlan.md`.
      * **Action:** Review and refine the roadmap (Round goals).
      * **Save:** `Architecture/ExpertDesignPlan.md`.

2.  **Architecture Skeleton:**
      * **Prompt:** `10-PromptArchitecture.md` + `TemplateArchitecture.md`.
      * **Save:** `Architecture/Design/LLMArchitecture-0.md`.
      * **Action:** Ensure the structure is correct.
      * **Save:** `Architecture/Design/ExpertArchitecture-0.md`.

### Phase 3: Execution (The Design Rounds)

*Goal: Run the ADD Loop for the number N of Rounds defined in the Design Plan.*

**For Round N (1 to N):**

1.  **Prompt:** `11-PromptRound.md`.
2.  **Context:** Provide `Expert-` requirements, `ExpertDesignPlan.md`, and the current `ExpertArchitecture-(N-1).md`.
3.  **Templates:** Provide `TemplateRound.md` and `TemplateArchitecture.md`.
4.  **Output Handling:**
      * **Log:** Save the LLM reasoning (ADD Steps 1-7) as `Architecture/Rounds/LLMRound-N.md`.
      * **Design:** Save the updated doc as `Architecture/Design/LLMArchitecture-N.md`.
5.  **Refinement (Crucial Step):**
      * Review the design decisions. Correct any technical flaws (e.g., incorrect sync logic, missing encryption).
      * Save the refined log as `Architecture/Rounds/ExpertRound-N.md`.
      * Save the refined design as `Architecture/Design/ExpertArchitecture-N.md`.

-----

## 4\. Deliverables & Repository Structure

You must submit a GitHub repository containing **both** the raw LLM outputs and your refined Expert versions, organized strictly as follows. **Ensure the root `README.md` of your repository contains the "Student, Tool & Consent Identification" table.**

```text
AttributeDrivenDesign/
└── GoogleDrive/
    ├── README.md (Must include Student Identification Table)
    ├── Architecture/
    │   ├── ExpertDesignPlan.md
    │   ├── LLMDesignPlan.md
    │   ├── Design/
    │   │   ├── ExpertArchitecture-0.md
    │   │   ├── ... (Expert versions)
    │   │   ├── ExpertArchitecture-n.md (Final)
    │   │   ├── LLMArchitecture-0.md
    │   │   ├── ... (LLM versions)
    │   │   └── LLMArchitecture-n.md
    │   └── Rounds/
    │       ├── ExpertRound-1.md
    │       ├── ... (Expert versions)
    │       ├── ExpertRound-n.md
    │       ├── LLMRound-1.md
    │       ├── ... (LLM versions)
    │       └── LLMRound-n.md
    └── Requirements/
    │   ├── ExpertPriorities.md
    │   ├── LLMPriorities.md
    │   ├── Constraints/
    │   │   ├── ExpertConstraints.md
    │   │   └── LLMConstraints.md
    │   ├── Features/
    │   │   ├── ExpertFeatures.md
    │   │   └── LLMFeatures.md
    │   ├── QualityAttributes/
    │   │   ├── ExpertQualityAttributes.md
    │   │   └── LLMQualityAttributes.md
    │   ├── Scenarios/
    │   │   ├── ExpertQualityAvailabilityScenarios.md
    │   │   ├── LLMQualityAvailabilityScenarios.md
    │   │   └── ... (Other attributes)
    │   ├── SystemContext/
    │   │   ├── ExpertSystemContext.md
    │   │   └── LLMSystemContext.md
    │   ├── UserStories/
    │   │   ├── ExpertUserStories.md
    │   │   └── LLMUserStories.md
    │   └── CaseStudyDescription.md (Provided file)
````

-----

## 5\. Evaluation Criteria

| Criteria | Description | Weight |
| :--- | :--- | :--- |
| **Repository Structure** | Does the submission strictly follow the folder hierarchy and naming conventions (`LLM` vs `Expert`)? | 15% |
| **Refinement Quality** | The difference between `LLM` and `Expert` files. Did the students catch hallucinations? Is the `Expert` version significantly more accurate to the case study? | 30% |
| **Technical Soundness** | Does the final `ExpertArchitecture` address the complexity of Chapter 15? | 25% |
| **ADD Compliance** | Did the students follow the ADD 3.0 inputs/outputs flow correctly? | 15% |
| **Template Compliance** | Are all Markdown files formatted according to the provided templates? | 15% |

-----

## Appendix: Declaration of Consent for Data Use in Research

**Project Title:** Architecting a Distributed Storage System (Google Drive) with LLM Assistance
**Research Purpose:** To analyze the effectiveness of Large Language Models (LLMs) in supporting software architecture and the Attribute-Driven Design (ADD) process.

By typing **"YES"** in the **Student & Tool Identification** table at the beginning of this document, you grant permission for the data generated during this course project to be collected and used for academic research purposes.

**Conditions:**

1.  **Data Scope:** Data collected includes prompt history, architecture documents, decision logs, and refined artifacts generated during this project.
2.  **Anonymity:** All data will be strictly anonymized. Names, student numbers, and any other personal identifiers will be removed or hashed before the data is analyzed.
3.  **Voluntary Participation:** Participation in this data collection is voluntary. Choosing "NO" will **not** affect your grade, evaluation, or standing in the course in any way.
4.  **Usage:** The aggregated or anonymized results may be published in research papers, conference proceedings, or educational journals.

<!-- end list -->
