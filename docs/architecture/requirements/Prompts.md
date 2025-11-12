1- Prompt 1:
- Act as Senior Software Architect, preparing for the initial project phase @DesignGoogleDrive. I need you to complete Step 1: Review the Architectural Design Document (ADD) Inputs. Based on your knowledge of cloud storage and large-scale collaboration platforms, and considering that the goal of this step is to identify the architectural drivers, identify and list the following items:
Primary Functional Requirements (The main operations the user must perform): ArchitecturalDrivers.md
Primary Quality Attributes (QA)/Non-Functional Requirements and relevant Scenarios: QualityAttributeScenarios.md
Key Constraints: Constraints.md
Initial Concerns: Concerns.md
Please present the items in separate files.

2- Prompt 2:
- Please review the ArchitecturalDrivers.md document and ensure that the requirements are consistent and that you understand the priorities. Ask clarification questions, if needed.

3- Prompt 3:
- DDD Consider the @ArchitecturalDrivers.md and create a domain model for the system using DDD. Create this domain model in a DomainModel.md document. Represent the domain model using a class diagram using mermaid format. Include a table that describes each element of the domain model and their type (Aggregate Root, Entity, Value Object). Use stereotypes in the class diagram to assign the type of element to the classes.

4- Prompt 4:
- Consider the requirement priorities in @ArchitecturalDrivers.md and the domain model @DomainModel.md. Create an iteration plan for the design of the system, according to the @AttributeDrivenDesign.md process. Describe, for each iteration, what the main goal will be. The first iteration should be focused on initially structuring the system. The following iterations should be focused on addressing high priority drivers. Be sure to address requirements that directly support the business in early iterations. Present the iteration plan as a table with iteration number, goal and list of drivers to be addressed. Output the iteration plan to an IterationPlan.md file.
