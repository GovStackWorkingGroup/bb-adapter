---
title: Traceability
description: |
  Operators follow each request through the Adapter to the product calls it caused, and see how the
  Adapter is performing, without personal data spilling into logs.
realises: [traceability]
conformance: CORE
requirements:
  # TRC-1 (working label; the number is issued on acceptance)
  - id:
    status: DRAFT
    level: REQUIRED
    observability: OBSERVABLE
    interaction: SERVICE_API
    contract: govstack:spec:cfr, correlation of requests; W3C Trace Context
    statement: "The Adapter returns in each response the correlation identifier it received in the request, or one it generated when the request carried none."
    api_operation_id:
    test:
  # TRC-2 (working label; the number is issued on acceptance)
  - id:
    status: DRAFT
    level: RECOMMENDED
    observability: OBSERVABLE
    interaction: CONSUMED_API
    statement: "The Adapter passes the correlation identifier of a request on each native call it makes for that request."
    documentation: |
      Condition: applies when the Native API accepts a correlation or trace identifier.
    api_operation_id:
    test:
  # TRC-3 (working label; the number is issued on acceptance)
  - id:
    status: DRAFT
    level: REQUIRED
    observability: OBSERVABLE
    interaction: INTERNAL
    statement: "The Adapter writes a log entry for each request with its operation, correlation identifier, response status, and the endpoint, status and duration of each native call."
    documentation: |
      Extends the logging requirements of govstack:spec:cfr. An operator can then find, from the correlation
      identifier a Consumer reports, every native call the request caused.
    api_operation_id:
    test:
  # TRC-4 (working label; the number is issued on acceptance)
  - id:
    status: DRAFT
    level: REQUIRED
    observability: OBSERVABLE
    interaction: INTERNAL
    statement: "The Adapter leaves the values of request and response payloads out of its logs, unless an operator enables payload logging for a limited period."
    documentation: |
      Payloads passing through an Adapter commonly contain personal data. They are logged only to diagnose a
      specific fault, and the Adapter records who enabled payload logging and when.
    api_operation_id:
    test:
  # TRC-5 (working label; the number is issued on acceptance)
  - id:
    status: DRAFT
    level: RECOMMENDED
    observability: OBSERVABLE
    interaction: SERVICE_API
    statement: "The Adapter exposes, per operation, the number of requests, the number of errors by status code, the response time, and the number of failed native calls."
    documentation: |
      Exposed in the metrics format that govstack:spec:cfr defines for monitoring.
    api_operation_id:
    test:
  # TRC-6 (working label; the number is issued on acceptance)
  - id:
    status: DRAFT
    level: RECOMMENDED
    observability: OBSERVABLE
    interaction: SERVICE_API
    statement: "The Adapter reports through its health operation whether it can reach the Adapted Product."
    documentation: |
      Lets an operator tell a fault of the Adapter from a fault of the Adapted Product.
    api_operation_id: getAdapterHealth
    test:
---

# Description

When an adapted solution misbehaves, the first question is whether the Adapter or the Adapted Product is at fault. Traceability makes that question answerable from the outside: a correlation identifier links what the Consumer saw to what the Adapter did (TRC-1, TRC-3), and the health operation and metrics say whether the Adapted Product is reachable and how it is responding (TRC-5, TRC-6).

TRC-4 recognises that an Adapter sees every payload in clear. It is a natural place for personal data to leak into logs, and the default is that it does not.
