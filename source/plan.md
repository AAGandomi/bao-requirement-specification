
# Safety Plan: Requirement Specification
 
To assess the complexity of the Bao Hypervisor, an initial requirement
specification has been derived and refined from the existing implementation.
 
The reference architecture is structured across 4 levels of abstraction.
The current objective is to model Bao over the following architectural levels:
 
```{uml} ./system.arch.puml
```
 
```{glossary}

System-level design
    At this level of abstraction, the system is composed of the Bao Hypervisor,
    the Virtual Machines managed by Bao, and the underlying hardware platform.
    Hardware Assumptions of Use (AoUs) are introduced and analyzed at this level.
    AoUs for Virtual Machines are also derived here.

Subsystem-level design
    The elements at this level decompose the Bao Hypervisor into its main
    functional areas — e.g., CPU management, memory access control, etc.
    Components are represented as logical packages.

Component-level design
    The elements at this level divide Bao's subsystems into hardware-dependent
    (ISA-specific) parts and hardware-agnostic (core) parts. This level is key
    for identifying architectural elements that can be reused across multiple
    hardware platforms.

Module-level design
    Each element at this level corresponds to a C source file implementing one
    or more public functions (i.e., functions declared in a header file).
    This level provides the initial specification baseline.
    An example of the architectural reference can be found at {need}`SWM_CORE_CONSOLE`
 
```

## First Goals

The first goals are planned to reach Maturity Level 1 in the future.
The objectives are the development of a requirement specification and an
architectural design specification for Bao's core modules.

Each module requirement shall follow this template:

```{code-block}

    ```{module-requirement} <REQUIREMENT SUMMARY>
    :id: REQ_MOD_<XXX>
    :status: Draft
    :release: <RELEASE GIT TAG>
    :derives: <LIST OF COMPONENT-LEVEL REQUIREMENTS>

    Requirement description text.

```

Where `<REQUIREMENT SUMMARY>` is a concise title for the requirement.

The `:id:` field is the unique identifier for the SW module requirement
(prefix `REQ_MOD_`). The suffix may be freely chosen. For example,
`REQ_MOD_CORE_CPU_01` is a suitable identifier for the first requirement
of the module derived from `src/core/cpu.c`.
ID uniqueness across all specification entries is enforced via Sphinx-needs.

`:status:` shall be set to `Draft` when the requirement is first committed
to the specification. The review process is to be defined. `CODEOWNERS` shall
be used to designate who is responsible for reviewing specific requirements.

`<LIST OF COMPONENT-LEVEL REQUIREMENTS>` may be left empty until
component-level requirements are available. Once upstream component-level
requirements exist, populating this field shall be enforced.

`:release:` shall reference a release object. The release management process
is currently under evaluation.

An initial checklist for requirement review is provided below:

| Entry | Criteria | Outcome |
|-------|----------|---------|
| REQ_MOD_CL_01 | The contributors are clearly defined | Example: Contributors are Mrs. X and Mr. Y |
| REQ_MOD_CL_02 | The reviewers are clearly defined | Example: Reviewers are Mrs. X and Mr. Y |
| REQ_MOD_CL_03 | The requirement is allocated to an architectural element | Example: Allocated to module Z |
| REQ_MOD_CL_04 | The submitted requirements are testable | Yes / No / Unclear |
| REQ_MOD_CL_05 | The submitted requirements are consistent with upstream requirements | Yes / No / Unclear |
| REQ_MOD_CL_06 | The commits under review are clearly identified | Example: Commits listed in PR #... |

In the future, this checklist shall incorporate all criteria required for
item quality, accountability, and traceability in accordance with any
applicable security and safety standards.

## Requirement Status Lifecycle

Requirements in `Draft` status may be merged into the main branch without
awaiting formal review. This is intentional: blocking merges on formal review
would create long-lived pull requests and impede contribution. Merging a
`Draft` requirement signals that it is sufficiently mature for integration,
but does not imply formal acceptance.

Once a pull request containing a set of requirements is ready to be merged
following an initial informal review, the reviewer shall set the status to
`Ready` in a final commit before merging. The `Ready` status indicates that
the requirements may proceed to formal review.

Following formal review, a requirement may transition to either `Agreed` or
`Rejected`:

- **`Agreed`** requirements are consistent and coherent with the rest of the
  Work Products and are ready for implementation.

- **`Rejected`** requirements are accompanied by a Rejection Rationale
  explaining the reasoning. A rejected requirement may either be revised
  (returning to `Draft`) in accordance with the Rejection Rationale, or
  permanently `Discarded` (with a separate rationale). Discarded requirements
  are retained to preserve traceability of the specification history; their
  IDs remain reserved and shall not be reused.

```{uml} ./req.lifecycle.puml
```

> **Note:** The current module definitions are placeholders and will be
> superseded by the architectural design.

To allocate a requirement to an architectural element, the `satisfies` field
shall be set. The following is a complete example illustrating formal review
and rejection:

```{code-block}

    ```{module} core/console
    :id: core/console
    :impl: src/core/console.c
    :statics: ND
    :doxygen: ND
    :status: Draft
    :satisfies: REQ_MOD_CORE_CONSOLE_01

    Brief description of the module.

    ```{uml}

        ... PlantUML component diagram showing interfaces
        ... towards the rest of the modules ...

    ```


    ```

    ```{module-requirement} <REQUIREMENT SUMMARY>
    :id: REQ_MOD_CORE_CONSOLE_01
    :status: Rejected
    :release: R2_0_0
    :derives: NA
    :rationale: RATIONALE_01

    Requirement description text.

    ```

    ```{rationale} Rejection Rationale
    :id: RATIONALE_01
    :kind: rejection
    :from: FORMAL_REVIEW_2026_03_24

    Rationale text.

    ```

    ```{formal-review}
    :id: FORMAL_REVIEW_2026_03_24
    :architecture: id-architectural-set
    :requirements: id-requirement-set
    :checklists: id-applicable-checklists
    :guidelines: id-review-process-guidelines

    Outcome of the review.

    ```

    ```{module-behaviour}
    :involves: core/console

    Brief description of the behaviour.

    ```{uml}
        ... PlantUML dynamic diagram (sequence or activity) ...
    ```


```

The relationships between the items in the example above are illustrated below:


```{uml} module.req.example.puml
```