---
title: Response Composition
description: |
  A Target Specification operation that the product can only answer through several calls is fulfilled
  in one synchronous exchange, with one composed response.
realises: [fulfilment]
conformance: EXTENSION
extension: composition
requirements:
  # CMP-1 (working label; the number is issued on acceptance)
  - id:
    status: DRAFT
    level: REQUIRED
    observability: OBSERVABLE
    interaction: SERVICE_API
    statement: "The Adapter fulfils a declared operation through more than one native call, and returns a single response that validates against the Target Specification's schema."
    documentation: |
      Class 3 of GovStack Architecture 1.0.0 (synchronous one-to-many calls with response composition).
      The native calls made for each composed operation, and their order, are listed in the Mapping
      Specification (MGT-1).
    api_operation_id:
    test:
  # CMP-2 (working label; the number is issued on acceptance)
  - id:
    status: DRAFT
    level: REQUIRED
    observability: OBSERVABLE
    interaction: SERVICE_API
    statement: "The Adapter returns an error response, and no partially composed response, when a native call needed for a composed operation fails."
    documentation: |
      Condition: when the Target Specification defines a partial response for the operation, the Adapter
      returns that instead.
    api_operation_id:
    test:
---

# Description

Some products spread what the Target Specification treats as one resource over several of their own: a patient and their appointments, a document and its permissions. Response Composition lets an Adapter gather them in one exchange. It is the third class of adaptor in GovStack Architecture 1.0.0, and the 2023 *Adaptor Concept* gives the example of a single GraphQL query answered by two REST calls.

A composed operation may read as often as it needs, but it still writes at most once: the single-write rule (EXP-8) is part of the core and applies to every Adapter. Reads compose safely; writes do not, because a failure halfway leaves the Adapted Product in a state nobody asked for.

# Workflow

```mermaid
sequenceDiagram
  participant C as Consumer
  participant A as Adapter
  participant P as Adapted Product
  C->>A: GET /patients/{id}?include=appointments
  par
    A->>P: GET /patient/{nativeId}
    A->>P: GET /appointments?patient={nativeId}
  end
  P-->>A: patient
  P-->>A: appointments
  A-->>C: one composed response (CMP-1), or an error if either call failed (CMP-2)
```
