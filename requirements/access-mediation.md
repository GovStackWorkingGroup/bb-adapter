---
title: Access Mediation
description: |
  The Adapter checks who is calling before it calls the product, and the credentials it holds for the
  product give it only what it needs and never leave it.
realises: [protection]
conformance: CORE
requirements:
  # SEC-1 (working label; the number is issued on acceptance)
  - id:
    status: DRAFT
    level: REQUIRED
    observability: OBSERVABLE
    interaction: SERVICE_API
    contract: govstack:spec:cfr
    statement: "The Adapter refuses a request that does not carry valid credentials of the kind the Target Specification requires, without making a native call."
    documentation: |
      The Target Specification's security schemes define the credentials.
      The Adapter holds credentials that let it act on the Adapted Product. Without this requirement it would
      be a way around the product's access control.
    api_operation_id:
    test:
  # SEC-2 (working label; the number is issued on acceptance)
  - id:
    status: DRAFT
    level: REQUIRED
    observability: OBSERVABLE
    interaction: SERVICE_API
    statement: "The Adapter refuses a request whose credentials lack a scope the Target Specification requires for the operation, without making a native call."
    documentation: The Target Specification's security schemes define the scopes.
    api_operation_id:
    test:
  # SEC-3 (working label; the number is issued on acceptance)
  - id:
    status: DRAFT
    level: REQUIRED
    observability: AUDITABLE
    interaction: CONSUMED_API
    statement: "The Adapter calls the Adapted Product under an account whose permissions are limited to what the declared operations need."
    documentation: |
      Evidence: the permissions of the native account or accounts the Adapter uses, set against the native
      calls listed in the Mapping Specification.
    api_operation_id:
    test:
  # SEC-4 (working label; the number is issued on acceptance)
  - id:
    status: DRAFT
    level: REQUIRED
    observability: AUDITABLE
    interaction: INTERNAL
    statement: "The Adapter reads the credentials it uses for the Native API from a secret store or runtime configuration that is kept apart from its Mapping Specification and mapping code."
    documentation: |
      Mappings are meant to be shared, reviewed and versioned (Mapping Management). Credentials are not.
      Evidence: the Adapter's configuration and the location of its native credentials.
    api_operation_id:
    test:
  # SEC-5 (working label; the number is issued on acceptance)
  - id:
    status: DRAFT
    level: RECOMMENDED
    observability: OBSERVABLE
    interaction: CONSUMED_API
    statement: "The Adapter passes the identity of the user a Consumer acts for to the Adapted Product, so that the Adapted Product's own access rules apply to that user."
    documentation: |
      Condition: applies when the request identifies a user and the Native API accepts a user identity, for
      example through token exchange or an on-behalf-of header.
      Where the Native API does not, the Adapter acts under its own account (SEC-3), and the Mapping
      Specification says so.
    api_operation_id:
    test:
  # SEC-6 (working label; the number is issued on acceptance)
  - id:
    status: DRAFT
    level: RECOMMENDED
    observability: AUDITABLE
    interaction: CONSUMED_API
    statement: "The Adapter encrypts its traffic to the Adapted Product whenever the two do not run on the same host."
    documentation: |
      Extends the transport security requirements of govstack:spec:cfr to the Adapter's outbound side, which
      a deployment may otherwise treat as internal.
      Evidence: the Adapter's configuration of its connection to the Native API.
    api_operation_id:
    test:
---

# Description

An Adapter sits on a trust boundary. On one side, Consumers authenticate in the way the Target Specification requires. On the other, the Adapter authenticates to the Adapted Product with credentials of its own. Access Mediation makes sure the boundary holds in both directions: nobody reaches the product through the Adapter who could not reach it through the Target Specification (SEC-1, SEC-2), and the Adapter's own access to the product is no larger than it needs and is kept secret (SEC-3, SEC-4).

Authentication of end users and the issuance of tokens are not the Adapter's concern; they belong to the Identity Building Block and the cross-functional requirements. The Adapter only checks what it receives.
