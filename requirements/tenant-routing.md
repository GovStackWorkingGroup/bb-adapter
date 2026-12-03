---
title: Tenant Routing
description: |
  One Adapter serves several tenants of a product, each reached with its own credentials and none able
  to reach another's data.
realises: [protection, fulfilment]
conformance: EXTENSION
extension: multi-tenancy
requirements:
  # TEN-1 (working label; the number is issued on acceptance)
  - id:
    status: DRAFT
    level: REQUIRED
    observability: OBSERVABLE
    interaction: SERVICE_API
    statement: "The Adapter routes each request to the tenant of the Adapted Product that the request identifies, by the means its Mapping Specification states."
    documentation: |
      Means of identifying a tenant include a claim in the Consumer's credentials, a header, a path segment, or
      the Information Mediator client that sent the request.
    api_operation_id:
    test:
  # TEN-2 (working label; the number is issued on acceptance)
  - id:
    status: DRAFT
    level: REQUIRED
    observability: AUDITABLE
    interaction: CONSUMED_API
    statement: "The Adapter calls each tenant of the Adapted Product with credentials that belong to that tenant only."
    documentation: |
      Evidence: the Adapter's configuration of native credentials per tenant.
    api_operation_id:
    test:
  # TEN-3 (working label; the number is issued on acceptance)
  - id:
    status: DRAFT
    level: REQUIRED
    observability: OBSERVABLE
    interaction: SERVICE_API
    statement: "The Adapter refuses a request whose tenant it cannot determine, without making a native call."
    documentation: |
      There is no default tenant. A request that does not identify a tenant does not reach any.
    api_operation_id:
    test:
  # TEN-4 (working label; the number is issued on acceptance)
  - id:
    status: DRAFT
    level: RECOMMENDED
    observability: OBSERVABLE
    interaction: INTERNAL
    statement: "The Adapter records the tenant in each log entry and metric it produces."
    api_operation_id:
    test:
---

# Description

A product deployed as a shared service often serves several organisations, each with its own space and its own credentials. The 2023 *Adaptor Concept* noted that an Adapter in front of such a product must pass on whatever the product needs to reach the right tenant with the right credentials. Tenant Routing makes that a set of checkable requirements, the most important being that a request never reaches the wrong tenant (TEN-1, TEN-3) and that one tenant's credentials are never used for another (TEN-2).
