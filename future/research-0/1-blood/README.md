Step 1 — Blood Repository Reconnaissance

Project: Main IR
Research phase: Foundational Architecture Research
Target: Blood Programming Language
Status: Not started

1. Objective

Develop a comprehensive understanding of Blood's compiler architecture before investigating its individual design decisions.

The goal is to identify the major compiler components, their responsibilities, their dependencies, and how source programs are transformed into executable programs.

We are particularly interested in the relationship between:

The frontend.
Type checking.
Ownership analysis.
Effect checking.
Intermediate representations.
Verification.
Optimization.
Code generation.

We are not designing our own IR yet. We are investigating an existing implementation to understand its architectural decisions.

2. Repository

Primary repository:

https://github.com/anomalyco/blood

Start by examining the repository's root directory and project documentation.

Do not immediately dive into individual implementation details.

First establish an architectural overview.

3. Tasks
Task 1 — Repository Structure

Examine the repository's directory structure.

Identify:

Compiler-related directories.
Frontend implementation.
Type checker.
Ownership checker.
Intermediate representations.
Verification infrastructure.
Optimization infrastructure.
Backend and code generation.
Runtime components.
Testing infrastructure.
Documentation.

For every relevant directory, record its apparent responsibility and important source files.

Deliverable: Repository Structure Overview.

Task 2 — Compiler Pipeline

Determine the actual compilation pipeline.

Investigate:

Source file processing.
Parsing.
Name resolution.
Type checking.
Ownership analysis.
Effect checking.
IR generation.
IR transformations.
Optimization.
Code generation.

Determine the actual ordering and dependencies rather than assuming this sequence is correct.

Questions:

Which stages are mandatory?
Which stages are optional?
Which analyses depend on previous analyses?
Where does semantic information get introduced?
Where is information discarded?
Can compiler stages be executed incrementally?

Deliverable: Compiler Pipeline Diagram and Explanation.

Task 3 — Intermediate Representations

Identify all intermediate representations used by Blood.

Investigate:

Their names and responsibilities.
Their data structures.
Their abstraction levels.
Their relationship to one another.
Their type systems.
Their control-flow representations.
Their memory representations.

Determine whether BIR is the primary representation or one stage in a larger hierarchy.

Questions:

Why does Blood need its particular IR architecture?
What information does each IR preserve?
What information is lost during lowering?
Which IR stages are suitable for optimization?
Which stages are suitable for verification?

Deliverable: IR Architecture Overview.

Task 4 — Component Relationships

Investigate how the major compiler subsystems communicate.

In particular, examine:

Type checker ↔ IR.
Ownership checker ↔ IR.
Effect checker ↔ IR.
Verification ↔ IR.
Optimization ↔ IR.
Backend ↔ IR.

Determine whether these components operate directly on shared representations or exchange separate intermediate data.

Deliverable: Compiler Component Dependency Diagram.

Task 5 — Design Decisions

Identify the major architectural decisions visible in the implementation.

For each decision, document:

Field	Description
Decision	What was implemented?
Motivation	What problem does it solve?
Mechanism	How does it work?
Benefits	What advantages does it provide?
Limitations	What tradeoffs does it introduce?
Main IR relevance	Could this influence our architecture?

Do not make adoption recommendations yet. Those belong in the comparative synthesis.

Deliverable: Initial Design Decision Register.

4. Research Method

Use the following source priority:

Actual implementation.
Official technical documentation.
Design documents and specifications.
Tests demonstrating behavior.
Repository discussions and issue history.

Distinguish between:

Implemented functionality.
Partially implemented functionality.
Planned functionality.
Experimental functionality.

Do not treat documentation claims as proof that a feature is fully implemented.

When documenting implementation details, include links to the relevant source files and, where possible, specific symbols or line ranges.

5. Questions We Must Answer

At the end of this step, we should be able to answer:

What are Blood's major compiler components?
What is its actual compilation pipeline?
What role does BIR play?
How does Blood represent typed computations?
Where and how does ownership analysis happen?
How are effects represented and checked?
How does verification interact with the compiler?
How does the compiler preserve semantic information?
Which architectural choices are particularly interesting?
What aspects would be difficult to generalize to a multi-language Main IR?
6. Expected Output

Create the following research document:

research/blood/01-repository-reconnaissance.md

Recommended structure:

text
# Blood Repository Reconnaissance

## 1. Executive Summary
## 2. Repository Structure
## 3. Compiler Architecture
## 4. Compilation Pipeline
## 5. Intermediate Representations
## 6. Component Relationships
## 7. Major Architectural Decisions
## 8. Implemented vs Planned Features
## 9. Relevant Source Code References
## 10. Open Questions
7. Completion Criteria

This task is complete when:

The repository structure is understood.
The compiler pipeline has been reconstructed.
The role of each major compiler component is documented.
The IR architecture is understood at a high level.
Important implementation details are backed by source references.
Uncertainties and open questions are recorded.
8. Important Constraints

Do not:

Design the Main IR.
Copy Blood's architecture directly.
Make premature decisions about type theory.
Assume Blood's design is universally applicable.
Start implementing compiler infrastructure.

The purpose of this step is understanding, not designing.

Next step: 02-bir-deep-dive.md — Detailed investigation of Blood's intermediate representation, its type system, operations, control flow and semantic information.
