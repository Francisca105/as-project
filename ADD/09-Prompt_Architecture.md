# Architecture Prompt

```
Create an skeleton of the @LLMArchitecture.md according to the template @TemplateArchitecture.md. The structure of the document is as follows and inside there are instructions of what you should include for this initial version:

1.- Introduction
Create a description of the document

2.- Context diagram
Include the context diagram from the @ExpertArchitecturalDrivers.md document. Include a paragraph at the beginning that describes what this diagram shows.

3.- Architectural drivers
Include a summary of the drivers described in @ExpertFunctionalRequirements.md, including their priorities. You should separate user stories, quality attribute scenarios, concerns and constraints in separate tables.

4.- Domain model
Include the domain model you created in @ExpertDomainModel.md

5.- Container diagram
This section contains the main container diagram, according to the C4 approach. Containers include high-level applications or data stores that run within your system, including frontends, databases, message queues, web applications microservices. Create an empty diagram, include a paragraph at the beginning that describes what this diagram is. This section should also include a table with the name of the container and its responsibilities.

6.- Component diagrams
Only include a paragraph that explains that for each container from the previous section that we will develop, we will include a subsection with a component diagram that will detail the internal design of the container. Each component diagram should have an associated table with the name of the components and their responsibilities. Don't include anything else in the document right now.

7.- Sequence diagrams
For each use case or quality attribute scenario we will create a sequence diagram. Create a subsection for each of the use case and quality attribute scenario drivers that are mentioned in the @ExpertIterationPlan.md. Include empty sequence diagrams for the moment being.

8.- Interfaces
This section will include details about contracts, leave empty for the moment being.

9.- Design decisions
This section describes the relevant design decisions that resulted in this design.

The section should only include an empty table with the columns driver, decision, rationale and discarded alternative.
```