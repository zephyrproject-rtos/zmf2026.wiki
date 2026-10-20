
# Zephyr Functional Safety Workshop — Session Summary

**Date:** October 20, 2026  
**Main topics:** Functional safety scope, requirements traceability, verification, coding guidelines, and long-term API stability.

## 1. Executive Summary

The session focused on defining a practical, incremental approach to making Zephyr suitable for functional safety certification without fundamentally changing its development model or attempting to certify the entire project.

There was broad agreement that **Zephyr should begin with a minimal, commercially useful safety scope**, primarily centered on the kernel, while leaving hardware-specific components, drivers, and system integration responsibilities to downstream users and silicon vendors.

The discussion also highlighted significant progress in requirements traceability, test coverage analysis, and SPDX-based visualization. Participants explored how to maintain traceability as the code evolves, improve compliance with coding guidelines, and provide greater API stability for long-lived products.

A recurring principle was to **minimize certification complexity, reuse existing infrastructure, avoid unnecessary restrictions, and expand the certified scope incrementally**.

## 2. Functional Safety Scope

### Minimal Initial Certification Scope

Participants agreed on the importance of establishing a small, manageable certification baseline rather than attempting to certify Zephyr's extensive range of architectures, drivers, and subsystems.

The proposed starting point is:

- Single-core, uniprocessor configuration.
- Supervisor-mode kernel execution.
- No userspace or application isolation requirements initially.
- A minimal but useful set of kernel services and APIs.
- Limited configuration variability where it reduces certification complexity.
- Hardware-specific drivers and integrations outside the project's certification responsibility.

The initial certification should provide a reusable foundation that integrators can extend for their products.

### Feature-Based Scope Definition

A significant discussion concerned how Zephyr's configuration system affects certification boundaries.

Participants emphasized that **disabling a Kconfig option does not necessarily remove all associated code or dependencies**.

For example, disabling SMP may still leave SMP-related implementation code scattered throughout the kernel. This creates additional verification and coverage obligations.

The preferred approach is to define the safety scope at the feature level rather than exclusively through Kconfig symbols.

Each feature should be evaluated based on its dependencies, isolation, implementation complexity, verification cost, and value to users.

Different scheduling algorithms were cited as an example where restricting the initial scope to the basic scheduler might be reasonable because the implementations are relatively well isolated.

More complex features, such as SMP and userspace, require additional evaluation before exclusion or inclusion.

### Certification Versus Integration Responsibilities

The project should focus on providing a certified kernel foundation and supporting evidence rather than certifying every possible system configuration.

Silicon vendors and integrators would remain responsible for validating their hardware-specific implementations, drivers, and complete systems.

This creates opportunities for an ecosystem of independently certified components whose safety evidence can be combined.

**Architecture-specific implementation code remained a point of discussion.** The proposed certification approach excludes hardware and architecture-specific validation from the project's certification boundary, but the kernel's dependence on architecture code, including interrupt handling and context switching, requires clear interfaces, assumptions of use, and reusable verification evidence.

## 3. Requirements Management and Traceability

### Current Progress

Zephyr's requirements management infrastructure has made substantial progress.

The session reported approximately **500–700 requirements**, depending on whether work in progress is included, with an estimated 80–90% of the current requirements effort completed.

Requirements are maintained in a dedicated repository integrated with the Zephyr manifest and documentation infrastructure.

Each requirement has a unique identifier and can be linked to implementation code and tests through Doxygen.

The resulting traceability chain is:

```text
               Requirements
              (Unique IDs)
                   |
          +--------+--------+
          |                 |
     Implemented by     Verified by
          |                 |
      Code / APIs        Test Cases
          |                 |
          +--------+--------+
                   |
          Per-Test Coverage
          and Execution Data
                   |
          Verification Evidence
```

### True Traceability Through Coverage

A major development is the ability to correlate individual test cases with the actual code they execute.

Rather than relying solely on manually declared links between requirements and tests, the system uses per-test coverage information to determine whether a test exercises code associated with a requirement.

The current prototype uses basic coverage information and Twister execution results.

More sophisticated measures, including MC/DC coverage, were discussed as possible future enhancements.

**An important observation was that traceability is not merely certification overhead.** It provides quality-control benefits by exposing untested functionality, missing requirements, redundant tests, and inconsistencies between specifications and implementations.

### SPDX Visualization

A prototype SPDX-based visualization was demonstrated.

It provides graphical navigation of requirements, tests, implementation relationships, and supporting evidence, including heat maps highlighting gaps in verification.

Participants discussed improving the visualization by incorporating actual build configurations and separating requirements, tests, and evidence into clearer categories.

The underlying principle is to maintain **one authoritative source of information**, regardless of how the information is presented.

## 4. Maintaining Traceability Over Time

A prototype was presented for detecting stale traceability relationships as Zephyr evolves.

The approach models requirements, tests, and implementations as a typed graph containing relationships such as *refines*, *verifies*, and *implements*.

Content fingerprints or hashes can detect when either end of a relationship changes.

When a change is detected, the relationship would be marked outdated and require review or reaffirmation by an authorized person.

The proposed workflow includes recording who reviewed the relationship and when.

The prototype uses Git, Python, and serialized JSON-linked data rather than introducing a dedicated database.

### Main Considerations

The discussion emphasized that detecting a change is not equivalent to determining whether a relationship remains valid.

Human judgment remains essential, particularly when implementation changes preserve the same externally observable behavior.

AI-based analysis could assist maintainers in evaluating changes, but deterministic change detection was considered a useful foundation.

The project also needs to define **who is authorized to reaffirm traceability relationships** and how the process integrates with maintainer responsibilities.

The prototype remains experimental, and no specific tool was selected as the definitive solution.

## 5. Configuration and Verification Strategy

Participants debated how much configuration variability should be supported within the certified scope.

One position favored restricting configurations to a small set of validated combinations to manage testing and certification costs.

Another emphasized that overly restrictive configurations could undermine Zephyr's value, particularly for fundamental kernel functionality.

The discussion converged toward evaluating configuration restrictions individually rather than applying blanket limitations.

Important considerations include code isolation, dependencies, required test combinations, and coverage evidence.

The certification baseline should remain expandable as additional functionality is justified and verified.

## 6. Toolchains, Static Analysis, and Code Generation

Participants discussed recent improvements in compiler-based safety analysis, particularly in Clang and GCC.

Potential opportunities include:

- Improved locking analysis.
- Compile-time checking.
- Memory safety annotations.
- Arithmetic overflow detection.
- Expanded static analysis coverage.

Expanding Zephyr's Clang-based builds and static analysis was viewed as beneficial.

There was also discussion of whether compilers and code-generation tools must be formally qualified.

The distinction made was that **tool qualification is not automatically required when adequate downstream verification can establish the correctness of the generated results**.

Nevertheless, code-generation tools need risk assessment, deterministic behavior where required, appropriate testing, and documented verification strategies.

## 7. Coding Guidelines and MISRA

Zephyr previously adopted coding guidelines derived from MISRA rather than committing to full MISRA compliance.

Participants agreed that coding guidelines remain valuable, but that the existing set should be reevaluated.

Some rules are difficult to apply retrospectively without extensive code changes, and mechanically eliminating violations can introduce regressions.

The session reported that the number of static-analysis findings had been reduced from approximately 90,000 to 25,000 through analysis and documented deviations.

### Agreed Direction

The Safety Working Group or Safety Committee should drive a review of the existing guidelines, with maintainers and contributors involved in the process.

The review should consider:

- Updated MISRA guidance and amendments.
- Newer C language standards.
- Practical applicability to Zephyr.
- The specific risks addressed by each rule.
- Feasibility of automated enforcement.
- Existing deviations and their justification.

The project should establish an incremental compliance strategy, prioritizing rules that can be reliably checked through tooling and CI.

Existing violations should be handled pragmatically through documented deviations or carefully reviewed changes.

The objective is to **prevent new violations and progressively reduce existing ones without introducing regressions**.

## 8. Long-Term API Stability and LTS

The final discussion addressed the challenges faced by developers of long-lived embedded products.

Such products frequently remain in service for many years and may need security fixes, hardware updates, and maintenance without substantial application changes.

Zephyr's existing API deprecation policy was considered insufficiently aligned with these requirements.

### Proposed LTS-Aligned Deprecation Model

A proposal was introduced to align API compatibility and removal with LTS release boundaries.

Under the proposal:

- Stable APIs deprecated during a release series would remain available through the next LTS release.
- Developers would have a predictable migration period.
- Deprecated APIs could be removed after the LTS boundary.
- Stable API compatibility would be maintained within a defined major version series.
- Incompatible API removals would be concentrated at predictable release transitions.

The proposal would allow product developers to adopt an intermediate release and subsequently move to the next LTS without having APIs disappear unexpectedly.

Participants generally responded positively, while recognizing that the details require further discussion, particularly the distinction between stable and experimental APIs.

**No final change to Zephyr's release or deprecation policy was adopted during the session.**

## 9. Decisions and Action Items

| Area | Outcome or Next Step | Status |
|---|---|---|
| Initial safety scope | Start with a minimal single-core, supervisor-mode kernel configuration | Broad agreement |
| Scope definition | Prepare an RFC defining supported and excluded features | Action agreed |
| Configuration | Evaluate feature dependencies and verification costs rather than rely only on Kconfig settings | Agreed direction |
| Maintainer involvement | Obtain relevant maintainer input and approval for functional safety requirements | Agreed direction |
| Hardware and drivers | Define assumptions of use, integration contracts, and reusable verification evidence | Further specification needed |
| Traceability | Continue integrating requirements, implementation links, test coverage, and execution evidence | Ongoing |
| Traceability freshness | Explore automated drift detection and review workflows | Prototype stage |
| Coding guidelines | Audit the existing MISRA-derived guidelines with community participation | Action agreed |
| CI compliance | Introduce incremental automated checks and prevent new violations | Agreed direction |
| Tool validation | Document risk-based approaches to testing and qualification | Deferred discussion |
| LTS API stability | Develop a proposal for LTS-aligned deprecation and semantic versioning | Further discussion needed |

## 10. Overall Conclusions

The workshop established a clearer direction for Zephyr's functional safety efforts.

The strongest areas of agreement were the need for a constrained initial certification scope, reusable integration evidence, better traceability, practical coding guidelines, and incremental implementation.

An important outcome was recognizing that **functional safety improvements can also improve the general quality and maintainability of Zephyr**, independently of certification.

The most immediate priority is to turn the scope discussion into a concrete RFC, bringing together safety specialists, kernel developers, architecture maintainers, and integrators to define an achievable baseline.

The central message of the session was:

**Start small, establish credible evidence, preserve Zephyr's flexibility where practical, and expand the safety scope based on demonstrated value, risk, and verification capability.**
