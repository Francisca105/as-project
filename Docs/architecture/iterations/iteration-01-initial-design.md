# Iteration [Number] - [Descriptive Name]

## General Information
- **Date:** [DD/MM/YYYY]
- **Architect(s):** [Name(s)]
- **System Elements:** [Element(s) being refined]

---

## Step 1: Review Inputs

### Purpose of the Design Round
[Describe the objective of this specific iteration]

### Primary Functional Requirements
| ID | Description | Priority |

|----|-----------|------------|

| RF-01 | | High/Medium/Low |

| RF-02 | | |

### Quality Assurance (QA) Attribute Scenarios
| ID | Attribute | Scenario | Priority |

|----|----------|---------|------------|

| QA-01 | Performance | | High/Medium/Low |

| QA-02 | Security | | |

### Constraints
- [ ] **CON-01:** [Constraint description]
- [ ] **CON-02:** [Constraint description]

### Concerns
- [ ] **CRN-01:** [Concern description]
- [ ] **CRN-02:** [Concern description]

---

## Step 2: Establish Iteration Objective

### Iteration Objective
[Clear description of what is intended to be achieved in this iteration]

### Elements Selected for Refinement
- **Element:** [Element name]

- **Reason:** [Why this element was selected - risk, uncertainty, business benefit]

- **Current State:** [Description of the element's current state]

---

## Step 3: Choose System Elements to Refine

### Elements to Decompose/Refine
| Element | Justification | Expected Complexity |

|----------|---------------|----------------------|

| [Name] | [Why refine this element] | High/Medium/Low |

---

## Step 4: Choosing Design Concepts

### Alternatives Considered

#### Alternative 1: [Alternative Name]
- **Description:**

- **Pros:**

-
- **Cons:**

-
- **Drivers Met:** [IDs]

#### Alternative 2: [Alternative Name]
- **Description:**

- **Pros:**

-
- **Cons:**

-
- **Drivers Met:** [IDs]

### Final Decision
**Selected Alternative:** [Name]

**Justification:** [Detailed explanation of the choice]

### Design Concepts Applied

#### Architectural Patterns
- [ ] **[Pattern Name]** - [Justification for use]

#### Attribute Tactics Quality
- [ ] **[Tactic Name]** for [Attribute] - [How it will be applied]

#### Frameworks and Technologies
- [ ] **[Name]** - [Purpose and justification]

#### Reference/Deployment Decisions
- [ ] **[Decision]** - [Impact and justification]

---

## Step 5: Instantiate Elements and Allocate Responsibilities

### Instantiated Elements

#### Element: [Element Name]
- **Type:** [Module/Component/Service/Layer]
- **Responsibilities:**

1. [Responsibility 1]

2. [Responsibility 2]
- **Functional Requirements Met:** [IDs]
- **Quality Attributes Met:** [IDs]
- **Constraints Considered:** [IDs]

#### Element: [Element Name]
- **Type:**

- **Responsibilities:**

1.
- **Functional Requirements Met:**

- **Quality Attributes Met:**

- **Constraints Considered:**

---

## Step 6: Define Interfaces

### Interface: [Interface Name]

#### Provided Interface
```
[Method/Endpoint Signature]
- Input:
- Output:
- Behavior:
- QA Attributes: [Ex: Response time < 200ms]
```

#### Required Interface
```
[Required Dependencies]
- Required Interface:

- Purpose:

```

#### Quality Properties
- **Performance:**

- **Availability:**

- **Security:**

---

## Step 7: Sketching Views and Recording Decisions

### Architecture Diagrams

#### Module View
```
[Insert diagram or link to image]
```
**Description:** [Explain what the diagram represents]

#### Component and Connector (C&C) View
```
[Insert diagram or link to image]
```
**Description:** [Explain what the diagram represents]

#### Allocation View
```
[Insert diagram or link to image]
```
**Description:** [Explain what the diagram represents]

### Design Decisions

| ID | Decision | Alternatives Considered | Justification | Impact |

|----|---------|---------------------------|---------------|---------|

| DD-01 | | | | |

| DD-02 | | | | |

### Backlog of Pending Decisions
- [ ] **DP-01:** [Description of the pending decision]

- **Reason for postponement:**

- **Impact if not resolved:**

---

## Step 8: Analysis of the Current Design

### Driver Analysis

| Driver ID | Type | Status | Analysis |

|-----------|------|--------|---------|

| RF-01 | Functional | ✅ Fully Addressed / 🔄 Partially Addressed / ⏳ Not Addressed | [Explanation] |

| QA-01 | Quality | | |

### Identified Risks

| ID | Risk Description | Probability | Impact | Mitigation Strategy |

|----|-------------------|---------------|---------|------------------------|

| R-01 | | High/Medium/Low | High/Medium/Low | |

### Technical Decisions Requiring Validation
- [ ] **V-01:** [Decision requiring prototyping or further analysis]

- **Validation Method:**

- **Success Criteria:**

### Introduced Technical Debt
- [ ] **DT-01:** [Description of the debt]
