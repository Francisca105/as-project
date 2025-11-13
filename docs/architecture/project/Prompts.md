LLM
Give-me list of:

Functionalities
Qualities

Students
ExpertFunctionalitiesL
ExpertQualities

LLM
User's Stories
Expert User's Stories - ExpertUserHistories.md

LLM
For X in ExpertQualities.md
Given ExpertUserHistories.md and DesignGoogleDrive.md and AttributeDrivenDesign.md and Quality X generate LLMQualityXScenarios
Expert write ExpertQualityXScenarios.md 

Given ExpertUserHistories.md and DesignGoogleDrive.md and AttributeDrivenDesign.md and ExpertQualityXScenarios.md generate LLMConcerns.md
Expert write ExpertConcern.md

Given ExpertUserHistories.md and DesignGoogleDrive.md and AttributeDrivenDesign.md and ExpertQualityXScenarios.md and ExpertConcerns.md generate LLMConstraints.md
Expert write ExpertConstraints.md

Given ExpertUserHistories.md and DesignGoogleDrive.md and AttributeDrivenDesign.md and QualityXScenarios.md and ExpertConcerns.md  ExpertConstraints.md generate LLMInteractionPlan.md
Expert write ExpertInteractionPlan.md

---

1- Prompt Quality Attributes

```
Act as a Senior Software Architect, preparing for the initial project phase @DesignGoogleDrive. I need you to complete Step 1: Review the Architectural Design Document (ADD) Inputs. 

Based on your knowledge of cloud storage and large-scale collaboration platforms, and considering that the goal of this step is to identify the architectural drivers, identify and list only the Primary Quality Attributes (QA)/Non-Functional Requirement.

Please present the result in a file named LLMQualityAttributes.md.
```

2- Prompt Users Stories
```
Act as a Senior Software Architect, preparing for the initial project phase @DesignGoogleDrive. I need you to complete Step 1: Review the Architectural Design Document (ADD) Inputs. 

Based on your knowledge of cloud storage and large-scale collaboration platforms, and considering that the goal of this step is to identify the architectural drivers, identify and list only the Users Stories.

Please present the result in a file named LLMUserHistories.md.
```

3- Prompt Functional Requirements

```
Act as a Senior Software Architect, preparing for the initial project phase @DesignGoogleDrive. I need you to complete Step 1: Review the Architectural Design Document (ADD) Inputs. 

Based on your knowledge of cloud storage and large-scale collaboration platforms, and considering that the goal of this step is to identify the architectural drivers, identify and list only the Primary Functional Requirements.

Please present the result in a file named LLMArchitecturalDrivers.md.
```

4- Prompt Scenarios
```
Act as a Senior Software Architect, preparing for the initial project phase @DesignGoogleDrive. I need you to complete Step 1: Review the Architectural Design Document (ADD) Inputs. 

Based on your knowledge of cloud storage and large-scale collaboration platforms, and considering that the goal of this step is to identify the architectural drivers, identify and list only the Primary Functional Requirements.

Please present the result in a file named LLMArchitecturalDrivers.md.
```

5- Prompt Scenarios
```
Act as a Senior Software Architect, preparing for the initial phase of the @DesignGoogleDrive project.

For Quality X in ExpertQualityAttributes.md and given ExpertUserHistories.md, AttributeDrivenDesign.md and Quality X, identify and list only the scenarios for this quality.

Present the result in a single file called LLMQualityXScenarios.md.
```

1- Prompt 1:
```
Act as Senior Software Architect, preparing for the initial project phase @DesignGoogleDrive. I need you to complete Step 1: Review the Architectural Design Document (ADD) Inputs. Based on your knowledge of cloud storage and large-scale collaboration platforms, and considering that the goal of this step is to identify the architectural drivers, identify and list the following items:
Primary Functional Requirements (The main operations the user must perform): ArchitecturalDrivers.md
Primary Quality Attributes (QA)/Non-Functional Requirements and relevant Scenarios: QualityAttributeScenarios.md
Key Constraints: Constraints.md
Initial Concerns: Concerns.md
Please present the items in separate files.
```

2- Prompt 2:
```
Please review the ArchitecturalDrivers.md document and ensure that the requirements are consistent and that you understand the priorities. Ask clarification questions, if needed.
```

3- Prompt 3:
```
DDD Consider the @ArchitecturalDrivers.md and create a domain model for the system using DDD. Create this domain model in a DomainModel.md document. Represent the domain model using a class diagram using mermaid format. Include a table that describes each element of the domain model and their type (Aggregate Root, Entity, Value Object). Use stereotypes in the class diagram to assign the type of element to the classes.
```

4- Prompt 4:
```
Consider the requirement priorities in @ArchitecturalDrivers.md and the domain model @DomainModel.md. Create an iteration plan for the design of the system, according to the @AttributeDrivenDesign.md process. Describe, for each iteration, what the main goal will be. The first iteration should be focused on initially structuring the system. The following iterations should be focused on addressing high priority drivers. Be sure to address requirements that directly support the business in early iterations. Present the iteration plan as a table with iteration number, goal and list of drivers to be addressed. Output the iteration plan to an IterationPlan.md file.
```

5- Prompt 5:
```
Create an skeleton of the architecture document in Architecture.md, the
structure of the document is as follows and inside there are instructions of what
you should include for this initial version:

1.- Introduction
Create a description of the document

2.- Context diagram
Include the context diagram from the @ArchitecturalDrivers.md document. Include a
paragraph at the beginning that describes what this diagram shows.

3.- Architectural drivers
Include a summary of the drivers described in @ArchitecturalDrivers.md, including
their priorities. You should separate user stories, quality attribute scenarios,
concerns and constraints in separate tables.

4.- Domain model
Include the domain model you created in @DomainModel.md

5.- Container diagram
This section contains the main container diagram, according to the C4 approach.
Containers include high-level applications or data stores that run within your
system, including frontends, databases, message queues, web applications
microservices. Create an empty diagram, include a paragraph at the beginning that
describes what this diagram is.

This section should also include a table with the name of the container and its
responsibilities.

6.- Component diagrams
Only include a paragraph that explains that for each container from the previous
section that we will develop, we will include a subsection with a component diagram
that will detail the internal design of the container. Each component diagram should
have an associated table with the name of the components and their responsibilities.

Don't include anything else in the document right now.

7.- Sequence diagrams
For each use case or quality attribute scenario we will create a sequence diagram.
Create a subsection for each of the use case and quality attribute scenario drivers
that are mentioned in the @IterationPlan.md.

Include empty sequence diagrams for the moment being.

8.- Interfaces
This section will include details about contracts, leave empty for the moment being.

9.- Design decisions
This section describes the relevant design decisions that resulted in this design.

The section should only include an empty table with the columns driver, decision,
rationale and discarded alternative.
```

6- Prompt 6
```
Lets proceed with the design using ADD as described in @AttributeDrivenDesign.md.
Consider the @IterationPlan.md, the @DomainModel.md and the requirements
@ArchitecturalDrivers.md considered to be the goal of this iteration.

Create a document in the @Design folder for the iteration named Iteration-01.md.

When the ADD process mentions changes in the iteration document, it is referring to
this file you just created. When it mentions changes in the Architecture document,
it is referring to @Architecture.md

We will go step by step in the ADD process. At the end of each step you will pause
and wait for me to review and confirm we can continue.
```

