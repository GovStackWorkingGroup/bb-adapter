---
title: Error Translation
description: |
  When the product refuses a request or fails, the Consumer receives the error the Target Specification
  defines, and nothing about the product's internals.
realises: [fulfilment, protection]
conformance: CORE
requirements:
  # ERR-1 (working label; the number is issued on acceptance)
  - id:
    status: DRAFT
    level: REQUIRED
    observability: OBSERVABLE
    interaction: SERVICE_API
    contract: The Target Specification's error model; IETF RFC 9457 where the Target Specification defines none
    statement: "The Adapter returns every error in the error format the Target Specification defines."
    documentation: |
      Condition: where the Target Specification defines no error format, the Adapter uses Problem Details
      (IETF RFC 9457).
      A native error body is never passed through unchanged.
    api_operation_id:
    test:
  # ERR-2 (working label; the number is issued on acceptance)
  - id:
    status: DRAFT
    level: REQUIRED
    observability: OBSERVABLE
    interaction: SERVICE_API
    statement: "The Adapter answers each error condition of the Native API with the status code the Target Specification assigns to that condition."
    documentation: |
      For example, a native "record does not exist" becomes the Target Specification's 404 response, and a
      native duplicate-key error becomes its 409 response. The pairs are listed in the Mapping Specification
      (MGT-1).
    api_operation_id:
    test:
  # ERR-3 (working label; the number is issued on acceptance)
  - id:
    status: DRAFT
    level: REQUIRED
    observability: OBSERVABLE
    interaction: SERVICE_API
    statement: "The Adapter answers with a status code of the 5xx class when the Adapted Product fails, cannot be reached or does not answer within the configured timeout."
    documentation: |
      A failure of the Adapted Product is never reported as a success, or as an error of the Consumer's request.
      Constraint: 502 Bad Gateway when the Adapted Product answers with an error the Adapter cannot map,
      503 Service Unavailable when it cannot be reached, 504 Gateway Timeout when it does not answer in time,
      unless the Target Specification assigns others.
    api_operation_id:
    test:
  # ERR-4 (working label; the number is issued on acceptance)
  - id:
    status: DRAFT
    level: REQUIRED
    observability: OBSERVABLE
    interaction: SERVICE_API
    statement: "The Adapter leaves stack traces, native error bodies, internal addresses and native credentials out of every response to a Consumer."
    documentation: |
      The correlation identifier (TRC-1) lets an operator find the native detail in the Adapter's logs.
    api_operation_id:
    test:
  # ERR-5 (working label; the number is issued on acceptance)
  - id:
    status: DRAFT
    level: REQUIRED
    observability: OBSERVABLE
    interaction: CONSUMED_API
    statement: "The Adapter repeats a failed native call only when the call is idempotent."
    documentation: |
      Repeating a state-changing call that is not idempotent can create duplicate records in the Adapted
      Product. Retry, rollback and compensation of such calls belong to the Workflow Building Block.
      Condition: a call is idempotent when the Native API documents it as such, or when it carries an
      idempotency key the Native API honours.
    api_operation_id:
    test:
  # ERR-6 (working label; the number is issued on acceptance)
  - id:
    status: DRAFT
    level: RECOMMENDED
    observability: OBSERVABLE
    interaction: SERVICE_API
    statement: "The Adapter includes the correlation identifier of the request in every error response."
    api_operation_id:
    test:
---

# Description

An Adapter that translates successful responses well but passes native errors through is only half an Adapter: the Consumer is coupled to the Adapted Product again the first time something goes wrong. Error Translation finishes the job.

ERR-3 separates failures of the Adapted Product from mistakes of the Consumer, so that a Consumer, or the Workflow Building Block acting for it, can decide whether to retry. ERR-5 keeps the Adapter itself from retrying in ways that would corrupt data.
