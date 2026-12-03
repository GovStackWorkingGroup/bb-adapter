---
title: Data Translation
description: |
  Data passes between the GovStack contract and the product's own structures, codes, identifiers and
  pages without being lost, altered or invented.
realises: [fidelity, fulfilment]
conformance: CORE
requirements:
  # MAP-1 (working label; the number is issued on acceptance)
  - id:
    status: DRAFT
    level: REQUIRED
    observability: OBSERVABLE
    interaction: SERVICE_API
    statement: "The Adapter accepts each request body that validates against the schema the Target Specification defines for the operation, and translates it into the form the Native API expects."
    documentation: |
      The schema comes from the Target Specification's API description.
      Class 2 of GovStack Architecture 1.0.0 (payload mapping). The translation may change the data format,
      for example from JSON to XML or to HL7 v2 segments, as well as the structure.
    api_operation_id:
    test:
  # MAP-2 (working label; the number is issued on acceptance)
  - id:
    status: DRAFT
    level: REQUIRED
    observability: OBSERVABLE
    interaction: SERVICE_API
    statement: "The Adapter returns response bodies that validate against the schema the Target Specification defines for the operation and status code."
    documentation: The schema comes from the Target Specification's API description.
    api_operation_id:
    test:
  # MAP-3 (working label; the number is issued on acceptance)
  - id:
    status: DRAFT
    level: REQUIRED
    observability: OBSERVABLE
    interaction: SERVICE_API
    statement: "The Adapter rejects a request body that does not validate against the Target Specification's schema with the validation error the Target Specification defines, without making a native call."
    documentation: |
      Invalid input is stopped at the Adapter, so that the Adapted Product never receives data the Target
      Specification forbids, and the Consumer receives the Target Specification's error rather than the
      product's.
    api_operation_id:
    test:
  # MAP-4 (working label; the number is issued on acceptance)
  - id:
    status: DRAFT
    level: REQUIRED
    observability: OBSERVABLE
    interaction: SERVICE_API
    statement: "The Adapter returns, for each field it maps, the value that was written through it, when the record is read back through it."
    documentation: |
      Round-trip fidelity. A value written through a create or update operation and read back through a read
      operation is equal to the value written.
      Condition: applies to fields the Mapping Specification marks as mapped in both directions.
      Constraint: equality is judged in the Target Specification's terms; a date written as
      "2026-01-05T10:00:00+01:00" and returned as "2026-01-05T09:00:00Z" is equal.
    api_operation_id:
    test:
  # MAP-5 (working label; the number is issued on acceptance)
  - id:
    status: DRAFT
    level: REQUIRED
    observability: AUDITABLE
    interaction: INTERNAL
    statement: "The Adapter returns a value for a Target Specification field only when it derives that value from data held by the Adapted Product or from a constant documented in the Mapping Specification."
    documentation: |
      An Adapter does not invent data to make a response validate. A field the Adapted Product cannot supply is
      left out where the Target Specification allows it, and is otherwise declared as a gap of the operation
      (DSC-3).
      Evidence: the Mapping Specification (MGT-1), which gives the source of every field the Adapter returns.
    api_operation_id:
    test:
  # MAP-6 (working label; the number is issued on acceptance)
  - id:
    status: DRAFT
    level: REQUIRED
    observability: OBSERVABLE
    interaction: SERVICE_API
    statement: "The Adapter translates coded values between the code lists of the Target Specification and those of the Adapted Product using the code maps of its Mapping Specification."
    documentation: |
      Code lists include enumerations, value sets, status values, and types of identifier.
    api_operation_id:
    test:
  # MAP-7 (working label; the number is issued on acceptance)
  - id:
    status: DRAFT
    level: RECOMMENDED
    observability: OBSERVABLE
    interaction: SERVICE_API
    statement: "The Adapter treats a coded value from the Adapted Product that has no entry in its code map as an error, and does not pass it to the Consumer unmapped."
    documentation: |
      Condition: when the Target Specification allows an "other" or "unknown" code, the Adapter may return
      that code instead. It logs the event (TRC-3) with the code list, the field path and the correlation
      identifier, but not the unmapped value itself, which is payload data under TRC-4.
    api_operation_id:
    test:
  # MAP-8 (working label; the number is issued on acceptance)
  - id:
    status: DRAFT
    level: REQUIRED
    observability: OBSERVABLE
    interaction: SERVICE_API
    statement: "The Adapter gives each resource the identifier format the Target Specification defines, and resolves a given identifier to the same record of the Adapted Product on every request."
    documentation: |
      Constraint: an identifier returned by the Adapter does not change when the record is updated.
      Where the Adapter keeps a table that pairs GovStack identifiers with native identifiers, that table is
      state the Adapter holds, and is declared under MAP-11.
    api_operation_id:
    test:
  # MAP-9 (working label; the number is issued on acceptance)
  - id:
    status: DRAFT
    level: REQUIRED
    observability: OBSERVABLE
    interaction: SERVICE_API
    statement: "The Adapter returns collections in the pagination scheme of the Target Specification, whatever pagination the Native API uses."
    documentation: |
      Constraint: no item of the native collection is skipped or repeated when a Consumer follows every page
      the Adapter returns, provided the collection does not change in between.
    api_operation_id:
    test:
  # MAP-10 (working label; the number is issued on acceptance)
  - id:
    status: DRAFT
    level: RECOMMENDED
    observability: OBSERVABLE
    interaction: SERVICE_API
    contract: https://www.rfc-editor.org/rfc/rfc3339
    statement: "The Adapter converts dates and times into the format the Target Specification defines, keeping the time zone and the precision the Adapted Product holds."
    documentation: |
      Constraint: a native date and time without a time zone is interpreted in the time zone the Mapping
      Specification states for the Adapted Product.
    api_operation_id:
    test:
  # MAP-11 (working label; the number is issued on acceptance)
  - id:
    status: DRAFT
    level: RECOMMENDED
    observability: AUDITABLE
    interaction: INTERNAL
    statement: "The Adapter keeps no request or response payload after the exchange completes, other than the state its Mapping Specification declares."
    documentation: |
      An Adapter is stateless by default. Some Adapters need state, such as a table of identifiers (MAP-8) or a
      short-lived cache to answer a composed request; the Mapping Specification then states what is kept, why,
      for how long and how it is protected.
      Evidence: the Mapping Specification, and the Adapter's deployment configuration showing its data stores.
    api_operation_id:
    test:
---

# Description

Data Translation is the core work of an Adapter: the gap between the Target Specification's data model and the Adapted Product's (A = GS − X in the terms of the 2023 *Adaptor Concept*).

The requirements fall into three groups:

- **Shape** (MAP-1, MAP-2, MAP-3, MAP-9): what goes in and comes out matches the Target Specification's schemas and pagination.
- **Fidelity** (MAP-4, MAP-5, MAP-8, MAP-10): values survive the round trip, identifiers are stable, and nothing is invented.
- **Meaning** (MAP-6, MAP-7): codes are translated through declared code maps rather than passed through.

MAP-5 deserves attention from buyers. The easiest way to make an Adapter pass schema validation is to fill required fields with plausible defaults. In government data that is a data quality failure, and MAP-5 forbids it. A gap is declared instead, and the buyer decides whether it matters.

MAP-11 answers the concern raised in the 2023 review of the *Adaptor Concept*: some mappings, for example from a flat API to a nested one, cannot be done without state. State is allowed, but it is declared.

# Data structures

The mapping of each operation is described in the Mapping Specification (*Mapping Management*). A minimal entry for one field looks like this:

| Target field | Direction | Native source or target | Rule | Code map |
|---|---|---|---|---|
| `person.sex` | both | `PID-8` | code map | `sex` |
| `person.birthDate` | both | `PID-7` | `YYYYMMDD` to RFC 3339 date | |
| `person.id` | read | `PID-3.1` where `PID-3.5 = "MR"` | identifier | |
| `meta.source` | read | constant `"registry-v2"` | constant (MAP-5) | |
