---
title: Adapter Description
description: |
  Consumers, buyers and assessors read from the Adapter which Target Specification and product it binds,
  and which operations it supports in full, in part or not at all.
realises: [transparency, replaceability]
conformance: CORE
requirements:
  # DSC-1 (working label; the number is issued on acceptance)
  - id:
    status: DRAFT
    level: REQUIRED
    observability: OBSERVABLE
    interaction: SERVICE_API
    statement: "The Adapter publishes an Adapter Descriptor that names its Target Specification with its version, and its Adapted Product with the versions the Adapter has been tested against."
    api_operation_id: getAdapterDescriptor
    test:
  # DSC-2 (working label; the number is issued on acceptance)
  - id:
    status: DRAFT
    level: REQUIRED
    observability: OBSERVABLE
    interaction: SERVICE_API
    statement: "The Adapter Descriptor lists every operation of the Target Specification, each marked as supported, partially supported or not supported."
    documentation: |
      Every operation is listed, not only the supported ones, so that the gaps are as visible as the coverage.
    api_operation_id: getAdapterDescriptor
    test:
  # DSC-3 (working label; the number is issued on acceptance)
  - id:
    status: DRAFT
    level: REQUIRED
    observability: OBSERVABLE
    interaction: SERVICE_API
    statement: "The Adapter Descriptor lists, for each partially supported operation, the fields, parameters or behaviours of the operation that the Adapter does not provide."
    api_operation_id: getAdapterDescriptor
    test:
  # DSC-4 (working label; the number is issued on acceptance)
  - id:
    status: DRAFT
    level: REQUIRED
    observability: OBSERVABLE
    interaction: SERVICE_API
    statement: "The Adapter Descriptor lists the extensions of this specification that the Adapter claims."
    api_operation_id: getAdapterDescriptor
    test:
  # DSC-5 (working label; the number is issued on acceptance)
  - id:
    status: DRAFT
    level: RECOMMENDED
    observability: OBSERVABLE
    interaction: SERVICE_API
    statement: "The Adapter Descriptor names the version of the Mapping Specification the Adapter is running, and where that Mapping Specification can be read."
    api_operation_id: getAdapterDescriptor
    test:
---

# Description

The Adapter Descriptor is the Adapter's conformance declaration in machine-readable form. It answers the question every buyer asks of an adapted product, "which parts of the specification does this actually do?", in a form a Consumer, a test harness and a catalogue such as GovMarket can all read.

Partial support is allowed, because real products rarely line up with a specification field for field. What is not allowed is silent partial support. A Consumer reading the descriptor knows what to expect before it calls, and an assessor knows which of the Target Specification's tests apply (EXP-1).

# Data structures

The Adapter Descriptor is defined in `resources/api.yml` (schema `AdapterDescriptor`). In summary:

| Field | Content |
|---|---|
| `targetSpecification` | URN and version of the Target Specification, and the version of its API description |
| `adaptedProduct` | Name of the Adapted Product, and the versions the Adapter has been tested against |
| `mappingSpecification` | Version of the Mapping Specification, and its location |
| `extensions` | Extensions of this specification the Adapter claims: `composition`, `events`, `multi-tenancy` |
| `operations` | For each operation of the Target Specification: its `operationId`, its support status (`SUPPORTED`, `PARTIAL`, `NOT_SUPPORTED`) and, when partial, its gaps |
| `events` | With the Event Bridging extension: the events published, how changes are detected, and the maximum delay |
