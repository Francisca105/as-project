***

# Project Statement: Architecting a Distributed Storage System (Google Drive)

## 1. Project Overview
**Objective:**
In this project, you will design the software architecture for a large-scale file storage and synchronization service similar to **Google Drive**. You will apply the **Attribute-Driven Design (ADD)** methodology to systematically transform requirements into a documented architecture.

**The Twist:**
You will not be working alone. You will utilize a **Large Language Model (LLM)** to act as your "Assistant Architect." You will be provided with a specific set of **Prompts** and **Templates**. Your role is to orchestrate the design process, feed the correct context to the LLM, enforce the use of specific templates for output, and crucially, **review and refine** the results.

**Role:**
* **You (The Student):** Lead Solution Architect. You make the final decisions, validate tradeoffs, and ensure the design meets the business goals.
* **The LLM:** Junior Architect/Scribe. It generates drafts, lists requirements, and creates diagrams based on your instructions and constraints.

---

## 2. Case Study Context
You are designing a system with the following core characteristics (based on Chapter 15 of *System Design Interview*):
* **Scale:** 10 Million Daily Active Users (DAU), 50M signed-up users.
* **Core Features:** Upload/Download, File Sync (cross-device), File Revisions, Sharing, Notifications.
* **Constraints:** 10GB max file size, strong encryption required, ACID compliance for metadata.
* **Key Quality Attributes:** Reliability (No data loss), High Availability, Scalability, and Performance (Fast sync).

---

## 3. Methodology & Workflow

You will follow the ADD 3.0 lifecycle. You must execute the prompts in the order listed below.

**How to use the files:**
1.  **The Prompt (`XX-Prompt...`):** Copy this text into the LLM chat.
2.  **The Context (`@Expert...`):** Replace these placeholders with the *actual content* you generated in previous steps.
3.  **The Template (`@Template...`):** Paste the content of the specified template file into the chat so the LLM knows exactly how to format the output.

### Phase 1: Architectural Drivers (Inputs)
*Goal: Establish the "Backlog" of requirements using specific templates.*

1.  **Features:**
    * **Action:** Run `02-PromptFeatures.md`.
    * **Template:** Provide `TemplateFeatures.md`.
    * **Output:** Save result as `LLMFeatures.md`.

2.  **User Stories:**
    * **Action:** Run `03-PromptUsersStories.md`.
    * **Context:** Use `LLMFeatures.md`.
    * **Template:** Provide `TemplateUserStories.md`.
    * **Output:** Save result as `LLMUserStories.md`.

3.  **System Context:**
    * **Action:** Run `04-PromptSystemContext.md`.
    * **Template:** Provide `TemplateSystemContext.md` (ensure Mermaid diagram syntax is used).
    * **Output:** Save result as `LLMSystemContext.md`.

4.  **Quality Attributes (QAs):**
    * **Action:** Run `05-PromptQualityAttributes.md`.
    * **Template:** Provide `TemplateQualityAttributes.md`.
    * **Output:** Save result as `LLMQualityAttributes.md`.

5.  **QA Scenarios:**
    * **Action:** Run `06-PromptScenarios.md`.
    * **Template:** Provide `TemplateQuality''quality''Scenarios.md`.
    * **Output:** Save result as `LLMQuality[Attribute]Scenarios.md` (e.g., `LLMQualityAvailabilityScenarios.md`).

6.  **Constraints:**
    * **Action:** Run `07-PromptConstraints.md`.
    * **Template:** Provide `TemplateConstraints.md`.
    * **Output:** Save result as `LLMConstraints.md`.

7.  **Prioritization:**
    * **Action:** Run `08-PromptPriorities.md`.
    * **Template:** Provide `TemplatePriorities.md`.
    * **Output:** Save result as `LLMPriorities.md`.

### Phase 2: Planning & Setup
*Goal: Define the roadmap and the document skeleton.*

1.  **Iteration Plan:**
    * **Action:** Run `09-PromptIterationPlan.md`.
    * **Template:** Provide `TemplateIterationPlan.md`.
    * **Output:** Save result as `LLMIterationPlan.md`.

2.  **Architecture Skeleton:**
    * **Action:** Run `10-PromptArchitecture.md`.
    * **Template:** Provide `TemplateArchitecture.md`.
    * **Output:** Save result as `LLMArchitecture-0.md` (This is your empty starting document).

### Phase 3: Execution (The Design Cycles)
*Goal: Run the ADD Loop. You must perform **3 Design Iterations**.*

For each iteration **N** (starting at 1):
1.  **Action:** Run `11-PromptIteractions.md`.
2.  **Context:** Provide the outputs from Phase 1 and the current `LLMArchitecture-(N-1).md`.
3.  **Process Template:** Provide `TemplateIteration.md` to guide the step-by-step reasoning of the iteration.
4.  **Result Template:** Provide `TemplateArchitecture.md` so the LLM knows how to update the main document.
5.  **Review & Save:**
    * Save the step-by-step reasoning as `LLMIteration-N.md`.
    * Save the updated architecture document as `LLMArchitecture-N.md`.

---

## 4. Deliverables

You must submit a repository or folder containing the following Markdown files, formatted exactly according to the templates provided:

**1. Driver Artifacts:**
* `LLMFeatures.md`
* `LLMUserStories.md`
* `LLMSystemContext.md`
* `LLMQualityAttributes.md`
* `LLMQuality[Attribute]Scenarios.md`
* `LLMConstraints.md`
* `LLMPriorities.md`

**2. Planning & Design Artifacts:**
* `LLMIterationPlan.md`
* `LLMIteration-1.md`, `LLMIteration-2.md`, `LLMIteration-3.md` (The reasoning logs).
* `LLMArchitecture-Final.md` (The final state of the architecture after 3 iterations).

**3. The Design Log (PDF):**
* A brief report (1-2 pages) summarizing your experience.
* **Crucial Requirement:** Identify one specific instance where the LLM proposed a design decision (e.g., a database choice, a sync strategy, or a diagram structure) that was **incorrect or suboptimal** for Google Drive's constraints. Explain how you corrected the LLM to align with the Case Study.

---

## 5. Evaluation Criteria

| Criteria | Description | Weight |
| :--- | :--- | :--- |
| **Template Compliance** | Did the student strictly follow the provided Markdown templates for all deliverables? | 15% |
| **Consistency** | Do the Drivers (Stories/Scenarios) align with the Google Drive Case Study? | 15% |
| **ADD Process** | Did the team follow the iterative steps (Inputs $\to$ Plan $\to$ Design)? | 20% |
| **Technical Soundness** | Are the architectural patterns chosen (e.g., Block Servers, Delta Sync, Encryption) appropriate? | 30% |
| **Critical Thinking** | Evidence (in the Design Log) that the student actively managed/corrected the LLM. | 20% |

---

**Good luck, Architects!**
