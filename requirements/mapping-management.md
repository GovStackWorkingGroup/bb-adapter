---
title: Mapping Management
description: |
  The mappings an Adapter applies are written down, versioned and tested, so that they can be reviewed,
  repaired and handed to another team.
realises: [transparency, fidelity, replaceability]
conformance: CORE
requirements:
  # MGT-1 (working label; the number is issued on acceptance)
  - id:
    status: DRAFT
    level: REQUIRED
    observability: AUDITABLE
    interaction: FILE
    statement: "The Adapter is delivered with a Mapping Specification that states, for each declared operation, the native calls the Adapter makes and the mapping of each field, code and error."
    documentation: |
      The Mapping Specification is the reference against which MAP-5, ERR-2, SEC-3 and EXP-5 are audited.
      Its minimum content is described below under *Data structures*. It may be written by hand, or generated
      from the Adapter's mapping artefacts, provided it is readable by a person who does not know the platform
      the Adapter runs on.
      Evidence: the Mapping Specification, and its version as named in the Adapter Descriptor (DSC-5).
    api_operation_id:
    test:
  # MGT-2 (working label; the number is issued on acceptance)
  - id:
    status: DRAFT
    level: RECOMMENDED
    observability: AUDITABLE
    interaction: INTERNAL
    statement: "The Adapter holds its mapping logic in version-controlled, human-readable artefacts that are kept apart from the runtime that executes them."
    documentation: |
      The artefacts may be source code, declarative mapping files, templates or scripts. A government can then
      review a change to a mapping before it is deployed, and move the mappings to another team or platform.
      Evidence: the repository holding the artefacts, and its history.
    api_operation_id:
    test:
  # MGT-3 (working label; the number is issued on acceptance)
  - id:
    status: DRAFT
    level: RECOMMENDED
    observability: AUDITABLE
    interaction: INTERNAL
    statement: "The Adapter is delivered with automated tests that exercise each mapping of each declared operation against recorded or simulated responses of the Native API."
    documentation: |
      These tests are the Adapter's own, and complement the Target Specification's tests (EXP-1), which need a
      running Adapted Product.
      Evidence: the test suite and the results of its last run.
    api_operation_id:
    test:
  # MGT-4 (working label; the number is issued on acceptance)
  - id:
    status: DRAFT
    level: RECOMMENDED
    observability: OBSERVABLE
    interaction: CONSUMED_API
    statement: "The Adapter runs against a simulator of the Native API that is delivered with it."
    documentation: |
      A simulator lets the Target Specification's tests (EXP-1) run in a GovStack test harness or sandbox
      without access to a licensed or production instance of the Adapted Product.
    api_operation_id:
    test:
---

# Description

An Adapter is a piece of integration logic that will outlive the people who wrote it. Mapping Management makes sure it can be read, checked and maintained by someone else.

The Mapping Specification (MGT-1) is the one artefact every conformant Adapter has, however it is built. For custom code, it documents what the code does. For a configured platform, it is often generated from the configuration. In both cases it is what a buyer reviews, what an auditor checks MAP-5 and SEC-3 against, and what the next team starts from.

MGT-2 and MGT-3 are RECOMMENDED rather than REQUIRED so that a small, hand-written Adapter remains cheap to build. They become more important as the number of declared operations grows.

# Data structures

A Mapping Specification contains at least:

| Section | Content |
|---|---|
| Binding | The Target Specification (URN, version), the Adapted Product (name, tested versions), the Native API (kind, documentation reference) |
| Operations | For each operation of the Target Specification: its support status as in the Adapter Descriptor, and for each declared operation, the native calls made, in order, with their endpoints |
| Field mappings | For each declared operation, a table of target fields, direction, native source or target, and transformation rule, as in *Data Translation* |
| Code maps | Each code map, as a two-column table of Target Specification code and native code |
| Error mappings | Each native error condition and the Target Specification status and error it becomes |
| State | What state the Adapter keeps, if any (MAP-11), why, for how long, and how it is protected |
| Gaps | Each gap declared in the Adapter Descriptor (DSC-3), with the reason |
| Native access | The native account or accounts used, and their permissions (SEC-3) |
