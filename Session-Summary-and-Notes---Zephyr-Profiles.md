# Zephyr TSC Face-to-Face — Scalability, Footprint, Performance, and System Profiles

## Executive Summary

The session focused on **how Zephyr can continue evolving to support more complex embedded systems while preserving its lightweight, deterministic, and resource-efficient characteristics**.

The discussion highlighted the challenges of balancing footprint, performance, configurability, security, safety, and growing system capabilities without introducing excessive complexity or compromising existing use cases.

There was broad agreement on the need to establish **well-defined system profiles, measurable performance and footprint baselines, and systematic regression testing**. These would help guide both project development and application developers without imposing rigid configuration requirements.

The session also explored the boundaries of Zephyr's scope, including POSIX compatibility, process abstractions, dynamic device support, and the distinction between core functionality and optional ecosystem components.

No formal specification was finalized. The next step is to develop an RFC based on the discussion.

## 1. Defining Zephyr's Scope and Design Principles

A central question was how Zephyr should evolve beyond its original focus on small IoT devices.

Key points:

- Zephyr must continue supporting resource-constrained systems, including devices with very limited RAM and flash.
- Supporting larger processors, richer applications, and more advanced system capabilities should not compromise smaller configurations.
- The project should not define itself exclusively around MCUs, since modern MCUs vary significantly in their capabilities.
- Small footprint remains a fundamental Zephyr characteristic, but should not become an artificial constraint preventing other legitimate embedded use cases.
- New features should be evaluated according to their relevance to Zephyr's mission, their architectural impact, and their ongoing maintenance cost.

**Emerging principle:** Zephyr should scale from minimal deeply embedded systems to more capable embedded platforms, while ensuring that richer functionality does not impose unnecessary costs on smaller systems.

The distinction between what belongs in the Zephyr core, what should be an optional subsystem, and what belongs in the broader ecosystem needs to be better defined.

## 2. Balancing Footprint, Performance, and Other Requirements

The discussion initially identified three competing optimization dimensions:

- **Footprint:** RAM and flash consumption.
- **Execution time and latency:** Performance, responsiveness, and real-time behavior.
- **Concurrency:** The ability to support concurrent activities and increasingly complex execution models.

Additional considerations included power consumption, determinism, safety, security, fault handling, and runtime validation.

Participants noted that optimizing one dimension can negatively affect another. For example, reducing memory consumption can increase execution time, while introducing richer concurrency mechanisms can increase system complexity and footprint.

There was agreement that optimization should not focus exclusively on minimizing footprint.

Saving a few bytes at the expense of substantial performance degradation or algorithmic complexity may not be justified.

The project needs clearer guidance about acceptable trade-offs, particularly when changes affect system-wide behavior.

## 3. Introduction of Zephyr System Profiles

One of the main proposals was to introduce **system profiles** describing the expected characteristics and optimization priorities of different classes of Zephyr applications.

Potential profiles discussed included:

| Profile | Main characteristics |
|---|---|
| Minimal / Deeply Embedded | Small footprint, static configuration, minimal runtime overhead, native APIs |
| Embedded Production | More complete embedded functionality, including networking, file systems, and additional runtime services |
| Rich Embedded | More sophisticated applications, memory protection, potentially POSIX compatibility and richer system abstractions |
| Security Hardened | Strong validation, isolation, restricted access, and security-oriented configuration |
| Safety | Deterministic execution, stronger fault detection, predictable behavior, and controlled use of dynamic functionality |

These were presented as illustrative examples, not a finalized list.

### Profiles should provide guidance, not enforce configurations

An important distinction emerged between profiles and configuration presets.

The preferred direction was that profiles should:

- Define recommended configurations and engineering practices.
- Identify options that conflict with a selected optimization objective.
- Provide documentation and configuration analysis.
- Allow applications to deviate from recommendations when justified.
- Avoid forcing specific Kconfig settings or changing build defaults automatically.

For example, an application targeting a minimal-footprint profile could receive warnings about features that significantly increase memory consumption, without being prevented from enabling them.

**The consensus leaned toward advisory profiles and analysis tools rather than mandatory configuration sets or snippets.**

## 4. Extending the Hardening Tool into a General Profile Analyzer

The existing hardening tool, including work already undertaken by Benjamin, was identified as a promising starting point.

The concept is to extend the tool beyond security hardening to support different profile objectives.

Potential capabilities include:

- Analyzing application configurations against a selected profile.
- Identifying Kconfig options with significant footprint, performance, security, or safety implications.
- Producing recommendations explaining configuration trade-offs.
- Generating documentation from profile definitions.
- Supporting configuration checks as part of the build or CI process.

The analysis should eventually extend beyond Kconfig to include build-system choices and other relevant configuration mechanisms.

A possible workflow would allow developers to specify a desired profile through a build option and receive a report identifying potentially conflicting configuration choices.

The tool would provide recommendations rather than fail builds for noncompliance.

## 5. Performance, Footprint, and Regression Testing

A major concern was the lack of systematic mechanisms to detect regressions in resource usage and runtime behavior.

Several dimensions were identified as requiring continuous monitoring.

### Footprint

- Track RAM and flash consumption across releases and commits.
- Include kernel components, drivers, networking, Bluetooth, logging, and other subsystems.
- Detect changes that unexpectedly increase the footprint of existing functionality.
- Attribute significant increases to specific features or commits.
- Avoid treating every small increase as a regression.

A subsystem increasing its footprint by several kilobytes can make it unusable on existing products, even when the kernel itself has not changed.

### Performance and determinism

Participants emphasized that performance regressions can be more serious than small footprint increases.

Regression tracking should include:

- Interrupt latency.
- Scheduling and context-switching behavior.
- Kernel operation execution time.
- Subsystem-level performance.
- Timing variability and deterministic behavior.

A significant timing change can affect real-time applications even if the system remains functionally correct.

### Power consumption

Power regressions were also identified as important, although more difficult to detect automatically.

Power testing will likely require dedicated hardware setups and specialized measurement infrastructure.

### Build time

Build performance was raised as an additional project-wide metric.

Some basic configurations reportedly take several minutes to build due to dependencies introduced by vendor-specific components.

The project should investigate and track build-time regressions, especially given their impact on CI scalability.

### Testing principles

There was broad agreement that measurements should:

- Use stable and reproducible baselines.
- Cover more than just the kernel.
- Focus on meaningful changes and trends rather than insignificant fluctuations.
- Distinguish intentional feature additions from unintended regressions.
- Establish documented expectations and acceptable thresholds.

Existing CI infrastructure may already collect some useful data, but it needs to be identified, analyzed, and made actionable.

## 6. Reference Applications for Realistic Benchmarking

The limitations of existing samples were discussed extensively.

Many Zephyr samples demonstrate individual APIs or features, but do not represent realistic embedded applications.

As a result, measuring their footprint or performance provides limited insight into the actual cost of building a product using Zephyr.

A proposal emerged to introduce **a small collection of realistic reference applications**.

Examples included:

- A sensor device collecting measurements and transmitting them over Bluetooth.
- A representative connected embedded application.
- An embedded controller or other industry-relevant application.

These applications should:

- Implement meaningful end-to-end functionality.
- Prefer native Zephyr APIs where appropriate.
- Be portable across relevant platforms.
- Serve as stable baselines for performance and footprint measurements.
- Document their functionality and resource assumptions.
- Allow vendors to evaluate them on their own hardware.

The discussion emphasized measuring changes in resource consumption over time rather than focusing exclusively on whether a particular application fits into a specific device.

Reference applications would complement existing samples rather than replace them.

## 7. Managing Complexity and Optional Capabilities

A recurring concern was that extensive configurability can itself become a significant maintenance burden.

Examples included conditional fields in kernel structures, configurable thread names, error checking, and subsystem-specific features.

Each new configuration option introduces potential code paths and combinations requiring testing.

However, participants also recognized that configurability is essential for supporting widely varying hardware and application requirements.

The desired approach is to ensure that optional features remain properly isolated without introducing unnecessary complexity into existing code.

### POSIX and Linux compatibility

POSIX was used as an example of a capability whose scope and integration boundaries need to be carefully managed.

Key observations:

- POSIX compatibility can be valuable for applications requiring portability.
- POSIX should remain optional and should not drive the design of Zephyr's native kernel interfaces.
- Minimal applications should not acquire unnecessary POSIX dependencies.
- POSIX implementation overhead should be accepted where it results from providing compatibility.
- Linux compatibility should not become an implicit project objective.

There was specific concern that even minimal applications appear to pull in POSIX headers, suggesting dependencies that should be investigated.

Linux-style interfaces such as `/proc` and `/sys` were discussed as examples of capabilities better suited to optional layers or external components unless compelling, general-purpose embedded use cases justify their inclusion.

### Process and application abstractions

The recent process-abstraction discussions were also referenced.

Several companies have expressed interest in higher-level application or process grouping capabilities.

The session distinguished between:

- Lightweight abstractions built using existing Zephyr concepts such as memory domains, userspace, and loadable extensions.
- Full POSIX/Linux process semantics, which would require substantially more architectural changes.

There was support for examining the former without assuming that Linux-style processes are the appropriate solution.

### Dynamic device support

Dynamic device creation and discovery were considered legitimate capabilities for some embedded systems.

Current Zephyr device definitions are largely build-time and static.

Potential extensions could allow dynamic allocation and registration of device objects while preserving existing static configurations.

Participants distinguished dynamic device registration from dynamic loading of executable driver code.

The topic requires a concrete proposal driven by real use cases.

## 8. Error Checking, Assertions, and Build Configurations

The discussion also touched on the extensive use of assertions throughout Zephyr.

Concerns included:

- Assertions being used for ordinary parameter validation.
- Production builds losing important runtime checks when assertions are disabled.
- Inconsistent expectations about fault handling and recoverability.
- The tension between minimizing overhead and meeting safety or security requirements.

There was recognition that assertions are useful for detecting conditions that should never occur, but should not automatically replace appropriate runtime error handling.

The need for clearer guidelines on assertions and error validation was acknowledged.

Separately, build types such as debug and release were discussed. Some participants advocated for more consistent developer-facing build configurations.

However, there was caution about implementing build types through Kconfig rather than using the existing CMake infrastructure.

Both topics require separate consideration.

## 9. Key Outcomes

The following summarizes the main areas of alignment. These are **discussion outcomes rather than formally approved decisions**.

| Area | Emerging direction |
|---|---|
| Zephyr scope | Support increasingly capable embedded systems while preserving resource-constrained use cases |
| Profiles | Establish a small set of documented system profiles |
| Profile enforcement | Prefer advisory analysis over mandatory configuration |
| Tooling | Explore generalizing the existing hardening tool |
| Footprint | Track reproducible RAM/flash measurements across the kernel and subsystems |
| Performance | Introduce more systematic regression tracking, including real-time behavior |
| Power | Develop dedicated measurement strategies |
| Reference applications | Introduce realistic, portable application benchmarks |
| POSIX | Keep optional and isolated from native core functionality |
| Advanced capabilities | Evaluate architectural cost, use cases, and ecosystem placement |
| CI | Extend visibility into footprint, performance, and build times |

## 10. Proposed Next Steps and Action Items

| Priority | Action | Notes |
|---|---|---|
| High | Draft an RFC for Zephyr system profiles | Define purpose, scope, initial profiles, and expected behavior |
| High | Review and extend the hardening tool | Reuse Benjamin's existing work to support broader profile analysis |
| High | Identify existing CI measurement data | Determine what is already collected and how it can be analyzed |
| High | Establish footprint and performance baselines | Include kernel and representative subsystem configurations |
| High | Define representative reference applications | Select a small number of realistic use cases with stable functionality |
| Medium | Introduce automated regression reporting | Track trends, explain changes, and identify significant regressions |
| Medium | Define principles for adding advanced system capabilities | Establish criteria for core, optional subsystem, and external ecosystem functionality |
| Medium | Investigate build-time regressions | Identify unexpected dependencies and expensive vendor configurations |
| Medium | Document profile-related configuration trade-offs | Provide recommendations and explain consequences |
| Medium | Establish guidelines for assertions and runtime checking | Clarify expected behavior in development, production, safety, and security contexts |

Silvio was invited to help coordinate the initiative, but no firm ownership was established in the transcript. The group agreed that an RFC and continued discussion would be the appropriate next steps.

## Overall Conclusion

The discussion reinforced the need for Zephyr to evolve without losing the characteristics that distinguish it as an embedded RTOS.

**The objective is not to prevent growth or impose artificial limitations, but to make the cost of that growth visible, measurable, and manageable.**

System profiles, advisory configuration tooling, representative reference applications, and continuous regression measurements provide a practical foundation for achieving this.

Rather than defining a single optimal Zephyr configuration, the project should help developers understand the trade-offs associated with different requirements while ensuring that new capabilities do not unnecessarily penalize existing systems.

The immediate priority is to translate these principles into a concrete RFC, establish measurable baselines, and begin implementing the supporting tooling and CI infrastructure.
