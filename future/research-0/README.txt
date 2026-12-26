Main IR — Foundational Architecture Research
Research Dossier · Milestone 0

Status: Planned
Phase: Architectural Research
Purpose: Establish the foundations and requirements for a language-independent Main IR.

1. Vision

The objective is to design a formally grounded, language-independent Intermediate Representation (IR) that serves as the shared computational foundation for multiple general-purpose programming languages.

The Main IR is not intended to be a programming language itself.

Instead, it provides the underlying semantic and computational infrastructure upon which different programming languages can be built.

Languages should be able to retain their individual philosophies, syntax, programming paradigms and tradeoffs between programmer freedom and compiler guarantees while sharing a common foundation.

The Main IR should support:

Multiple programming languages.
Different programming paradigms.
Different memory management strategies.
Different levels of static guarantees.
Shared optimization and compiler infrastructure.
Formal verification and semantic reasoning.
Cross-language interoperability.
Multiple execution backends.

The ultimate objective is to enable the creation of new programming languages without requiring an entirely new compiler infrastructure for each language.

2. Fundamental Design Philosophy
2.1 Language independence

The Main IR must not be designed around the requirements of one particular programming language.

Rust, C, C++, Java, Swift, Go, Haskell and future languages should be considered potential consumers of the infrastructure.

Their semantics must be representable without forcing them into one programming paradigm.

2.2 Graduated guarantees

The Main IR must accommodate different levels of compiler guarantees.

A language may prioritize programmer freedom and minimal restrictions, while another may prioritize memory safety, strong typing and formal verification.

The architecture must support both.

Guarantees should be:

Independently expressible.
Composable.
Inferable where possible.
Verifiable where required.
Clearly distinguished by their epistemic status.

The system must distinguish between declared, assumed, inferred, checked and formally proven properties.

2.3 Semantic preservation

Different languages may have fundamentally different semantics.

The Main IR must represent these differences explicitly rather than silently normalizing them into incompatible common operations.

Frontend lowering must preserve the observable behavior and guarantees of the source language.

2.4 Formal foundations

The semantics of the Main IR must be mathematically defined.

We should be able to reason about:

Program execution.
Type correctness.
Memory safety.
Ownership.
Effect behavior.
Compiler transformations.
Backend correctness.
2.5 Extensibility

The architecture must support new languages, computational features and verification capabilities without requiring fundamental redesign.

3. Research Objectives

The comparative study has nine primary objectives.

Understand existing compiler architectures.
Investigate different approaches to typed intermediate representations.
Examine ownership, memory and resource semantics.
Understand how effects and concurrency are represented.
Study formal verification architectures.
Investigate multi-language interoperability.
Identify successful and unsuccessful architectural decisions.
Derive requirements for the Main IR.
Identify unresolved theoretical questions requiring further research.
4. Projects Under Investigation

The research will examine four primary projects.

4.1 Blood

Repository: https://github.com/anomalyco/blood

Primary research focus: Practical programming experience and compiler guarantees.

Investigate:

Compiler architecture.
Blood Intermediate Representation (BIR).
Type checking.
Ownership checking.
Ownership inference without explicit lifetime annotations.
Typed effects.
Value semantics.
Structured concurrency.
Model checking.
Incremental compilation and query infrastructure.

Central research question:

How can a programming language provide strong compiler guarantees without imposing excessive work on the programmer?

4.2 Rattle / AnTT

Repository: https://github.com/anthropics/rattle

Primary research focus: Formal semantics and verification.

Investigate:

Rattle's MIR.
AnTT's type theory.
Dependent types.
Contracts.
Logical expressions.
Proof obligations.
Operational semantics.
Verified compiler transformations.
Backend correctness.

Central research question:

How can a typed intermediate representation have mathematically defined semantics and support rigorous verification?

4.3 MLIR

Repository: https://github.com/llvm/llvm-project/tree/main/mlir

Documentation: https://mlir.llvm.org/

Primary research focus: Multi-level IR architecture and extensibility.

Investigate:

Dialects.
Operations.
Types and attributes.
Regions and blocks.
Interfaces.
Verification infrastructure.
Transformation passes.
Lowering between abstraction levels.
Cross-domain compiler infrastructure.

Central research question:

How can a shared IR infrastructure accommodate multiple languages and computational abstractions without becoming a lowest-common-denominator representation?

4.4 LLVM

Repository: https://github.com/llvm/llvm-project

Primary research focus: Low-level computational representation and optimization.

Investigate:

LLVM IR.
SSA.
Memory model.
Undefined behavior.
Type representation.
Optimization passes.
Target independence.
Backend architecture.
Code generation.
IR verification.

Central research question:

Which computational primitives and semantic concepts belong in a common low-level representation?

5. Comparative Research Framework

Every project must be investigated using the same analytical framework.

Research area	Questions
Architecture	How is the compiler structured?
Type system	What types and relationships can be expressed?
Computation	How are expressions and execution represented?
Control flow	How are branches, loops and functions modeled?
Memory	How are locations, references and aliasing represented?
Ownership	How are resources and lifetimes managed?
Effects	How are observable side effects represented?
Concurrency	How are parallelism and synchronization modeled?
Guarantees	What can the compiler establish?
Verification	How are correctness properties checked or proven?
Optimization	Which transformations are supported?
Extensibility	How can additional languages use the infrastructure?
Interoperability	How are different language semantics reconciled?
Debugging	Which source-level properties survive lowering?
Implementation	What are the major abstractions and dependencies?

For every relevant design decision, document:

What the project implements.
The problem it attempts to solve.
The theoretical foundations.
The advantages.
The disadvantages.
Alternative approaches.
Potential relevance to Main IR.
Remaining uncertainties.
6. Research Execution Order

The research should follow this sequence.

Phase A — Blood

Study its compiler architecture and BIR.

Priority topics:

Overall architecture.
BIR representation.
Type checking.
Ownership analysis.
Effect system.
Verification.
Incremental compilation.

Deliverable: Blood Architecture Analysis.

Phase B — Rattle / AnTT

Study its intermediate representation and formal foundations.

Priority topics:

MIR representation.
Type theory.
Logical language.
Contracts.
Proof obligations.
Operational semantics.
Verified compilation.

Deliverable: Rattle and AnTT Architecture Analysis.

Phase C — MLIR

Study multi-level representations and extensibility.

Priority topics:

Dialect architecture.
Type and operation systems.
Regions and blocks.
Verification.
Lowering.
Transformation infrastructure.

Deliverable: MLIR Architecture Analysis.

Phase D — LLVM

Study low-level representation and optimization.

Priority topics:

SSA.
Instruction semantics.
Memory model.
Undefined behavior.
Optimization.
Backend lowering.

Deliverable: LLVM Architecture Analysis.

Phase E — Comparative Synthesis

Compare the four projects and derive architectural requirements.

Deliverable: Main IR Requirements Specification.

7. Expected Deliverables

The complete research dossier should contain:

Blood Architecture Analysis.
Rattle / AnTT Architecture Analysis.
MLIR Architecture Analysis.
LLVM Architecture Analysis.
Comparative Feature Matrix.
Type System Research.
Memory and Ownership Research.
Effect and Concurrency Research.
Formal Verification Research.
Multi-language Interoperability Research.
Architectural Opportunities and Limitations.
Main IR Requirements Specification.
Open Research Questions.
8. Evaluation Criteria

The research milestone is complete when we can answer the following questions with technical justification.

Language independence
What must be shared between languages?
Which semantics must remain language-specific?
How can incompatible language semantics coexist?
Computational representation
What is the fundamental computational model?
Which operations belong in the common core?
Should the IR have multiple abstraction levels?
Type theory
What type system is appropriate?
How should dependent types and refinements interact with ordinary programming types?
How should generic programming be represented?
Memory and resources
How should ownership be represented?
Can different memory management models coexist?
How should aliasing and lifetimes be modeled?
Guarantees
How can guarantees be expressed independently?
How can the compiler infer additional guarantees?
How should assumptions and proofs be represented?
Verification
What should be verified?
Which proof obligations can be generated automatically?
How can transformations preserve correctness?
Interoperability
How can independently designed languages interact?
How should contracts and effects cross language boundaries?
9. Research Principles

The following rules apply throughout the investigation.

Do not copy architectural decisions without understanding their motivations.
Do not prematurely select an implementation language.
Do not assume LLVM's architecture is the natural endpoint.
Do not assume Rust's ownership model should be mandatory.
Do not assume every language should use the same type system.
Do not conflate source-language guarantees with IR guarantees.
Distinguish theoretical capabilities from implemented features.
Verify claims against source code, specifications and documentation.
Record unresolved questions instead of prematurely resolving them.
Prefer explicit tradeoff analysis over subjective design preferences.
10. Definition of Success

The research should culminate in an independently justified architectural vision.

We should understand:

What the Main IR represents.
What its semantic foundations are.
What belongs in its core.
What belongs in optional extensions.
How languages target it.
How guarantees are expressed and established.
How optimization and verification interact.
How the architecture can evolve.

Only after these questions are sufficiently understood should we begin designing the formal Main IR specification.

Project principle

The Main IR is a shared computational foundation, not a universal programming language.

Its purpose is to allow different programming languages to share compiler infrastructure, optimization and verification while retaining their individual semantics, programming philosophies and desired levels of guarantees.

End of Milestone 0 research target.
