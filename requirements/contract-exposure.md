---
title: Contract Exposure
description: |
  Consumers call the Adapted Product through the operations, paths and versions of the Target
  Specification, and never need to know the product's own interface.
realises: [fulfilment, replaceability]
conformance: CORE
requirements:
  # EXP-1 (working label; the number is issued on acceptance)
  - id:
    status: DRAFT
    level: REQUIRED
    observability: OBSERVABLE
    interaction: SERVICE_API
    contract: The Target Specification's compliance tests
    statement: "The adapted solution passes the tests of the Target Specification for every declared operation."
    documentation: |
      This is the requirement that ties the Adapter to its Target Specification. The tests are those the
      Target Specification publishes, run against the Adapter deployed in front of a test instance of the
      Adapted Product.
      Condition: an operation marked as partially supported (DSC-3) passes every test that does not depend
      on a gap the Adapter Descriptor declares.
    api_operation_id:
    test:
  # EXP-2 (working label; the number is issued on acceptance)
  - id:
    status: DRAFT
    level: REQUIRED
    observability: OBSERVABLE
    interaction: SERVICE_API
    contract: The Target Specification's API description
    statement: "The Adapter exposes each declared operation at the method, path and media type that the Target Specification's API description defines for that operation."
    documentation: |
      Constraint: the base path may be set by the deployment (for example to put several Adapters behind one
      host); everything after it follows the Target Specification exactly.
    api_operation_id:
    test:
  # EXP-3 (working label; the number is issued on acceptance)
  - id:
    status: DRAFT
    level: REQUIRED
    observability: OBSERVABLE
    interaction: SERVICE_API
    statement: "The Adapter routes each request to a declared operation to the Native API without the Consumer supplying the address, path or protocol of the Native API."
    documentation: |
      Class 1 of GovStack Architecture 1.0.0 (URL rewriting). The address of the Adapted Product is part of the
      Adapter's configuration, never of the request.
    api_operation_id:
    test:
  # EXP-4 (working label; the number is issued on acceptance)
  - id:
    status: DRAFT
    level: REQUIRED
    observability: OBSERVABLE
    interaction: SERVICE_API
    statement: "The Adapter answers a request to an operation of the Target Specification that it does not declare with HTTP status 501 Not Implemented, in the error format of the Target Specification."
    documentation: |
      Condition: when the Target Specification defines a different response for an operation that an
      implementation does not offer, that response is used instead.
      Constraint: the Adapter checks credentials (SEC-1) before it checks whether the operation is declared.
      A request without valid credentials is refused under SEC-1 whatever operation it names, so that
      unauthenticated callers cannot discover which operations the Adapter declares.
      A Consumer can then tell "not offered by this Adapter" apart from "not found" and from a failure.
    api_operation_id:
    test:
  # EXP-5 (working label; the number is issued on acceptance)
  - id:
    status: DRAFT
    level: REQUIRED
    observability: AUDITABLE
    interaction: CONSUMED_API
    contract: The Adapted Product's documentation of its Native API
    statement: "The Adapter reaches the Adapted Product only through interfaces the Adapted Product offers without changes to its source code."
    documentation: |
      Interfaces the Adapted Product offers include its documented APIs, protocol endpoints, messaging
      interfaces and documented file import and export. Enabling or configuring such an interface is allowed.
      A product changed in its source code to implement the Target Specification is a native implementation,
      not an adapted solution.
      Evidence: the list of Native API endpoints the Adapter calls (from the Mapping Specification, MGT-1),
      and the list of configuration changes made to the Adapted Product.
    api_operation_id:
    test:
  # EXP-6 (working label; the number is issued on acceptance)
  - id:
    status: DRAFT
    level: REQUIRED
    observability: OBSERVABLE
    interaction: SERVICE_API
    statement: "The Adapter returns the response to each request in the same HTTP exchange, unless the Target Specification defines an asynchronous pattern for the operation."
    documentation: |
      Every class of adaptor in GovStack Architecture 1.0.0 is synchronous. An Adapter does not queue a request
      and complete it later on its own initiative. Work that needs that belongs to the Workflow Building Block.
    api_operation_id:
    test:
  # EXP-7 (working label; the number is issued on acceptance)
  - id:
    status: DRAFT
    level: RECOMMENDED
    observability: OBSERVABLE
    interaction: SERVICE_API
    statement: "The Adapter serves each major version of the Target Specification it supports under its own base path."
    documentation: |
      Consumers of one major version are then unaffected when the Adapter adds support for another.
    api_operation_id:
    test:
  # EXP-8 (working label; the number is issued on acceptance)
  - id:
    status: DRAFT
    level: REQUIRED
    observability: AUDITABLE
    interaction: CONSUMED_API
    statement: "The Adapter makes at most one state-changing call to the Native API for each request."
    documentation: |
      Condition: several state-changing calls are allowed when the Native API executes them as one atomic
      transaction, such as a batch or transaction endpoint.
      Two independent writes cannot be made safely in one synchronous exchange: if the second fails, the first
      must be compensated. That is the job of the Workflow Building Block. An Adapter may read as often as it
      needs, for example to follow native pages (MAP-9) or to compose a response (Response Composition), and
      write once.
      This requirement is in the core, not in the Response Composition extension, so that it binds Adapters
      that claim only the core.
      Evidence: the native calls listed for each operation in the Mapping Specification (MGT-1).
    api_operation_id:
    test:
---

# Description

Contract Exposure is what a Consumer sees of the Adapter: the Target Specification's API, and nothing else. The Consumer is written against the Target Specification, not against the Adapter, which is what lets the Adapted Product, or the Adapter, be replaced later.

EXP-1 carries the weight of the whole specification. It does not repeat any requirement of the Target Specification. It requires that the Target Specification's own tests pass against the adapted solution, for the operations the Adapter declares. The rest of this document then says how an Adapter must behave to be trusted while doing so.

EXP-5 draws the line between an adapted solution and a native implementation. EXP-6 and EXP-8 draw the line between an Adapter and the Workflow Building Block: an Adapter answers in the same exchange, and writes at most once.

# Workflow

```mermaid
sequenceDiagram
  participant C as Consumer
  participant A as Adapter
  participant P as Adapted Product
  C->>A: Target Specification request (EXP-2)
  A->>A: check credentials (SEC-1)
  alt no valid credentials
    A-->>C: refused (SEC-1)
  else operation not declared
    A-->>C: 501 Not Implemented (EXP-4)
  else declared operation
    A->>A: check scopes (SEC-2)
    A->>A: validate and translate request (Data Translation)
    A->>P: native call at configured address (EXP-3, EXP-5)
    P-->>A: native response
    A->>A: translate response or error
    A-->>C: Target Specification response, same exchange (EXP-6)
  end
```
