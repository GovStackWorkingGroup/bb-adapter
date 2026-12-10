---
title: Scope
---

# Scope

## Subject and applicability

This document specifies the Adapter Building Block, a software component that exposes the API of a GovStack Target Specification in front of an existing software product, the Adapted Product, and translates between the two so that the Adapted Product can be used as an implementation of the Target Specification.

Its boundary includes everything that sits between the Consumer and the native interface of the Adapted Product: the runtime that receives requests, the mappings and code maps it applies, its configuration, and the Adapter Descriptor it publishes. It does not matter whether this is custom code written for one product or an off-the-shelf integration platform configured for one product: the configured whole is the Adapter. The boundary excludes the Adapted Product itself, the Consumers that call the Adapter, and the Information Mediator that may carry requests between them.

An Adapter is always specific to one Adapted Product and one Target Specification. The same platform or code base may serve many Adapters, but there is no universal Adapter: each binding of a platform to a product and a Target Specification is assessed on its own.

Conformance has two parts:

- **The adapted solution**, the Adapter deployed in front of the Adapted Product, is assessed against the Target Specification, through the Target Specification's own tests, for every operation the Adapter declares. This document does not restate those requirements. It requires that they are met (*Contract Exposure*).
- **The Adapter** is assessed against this document, as a black box through its interfaces wherever possible. The mapping documentation, the handling of native credentials and the absence of changes to the Adapted Product cannot be fully observed from outside, and the requirements that cover them are verified by audit.

It is applicable to any software solution claiming conformance to `govstack:spec:bb:adapter`.

This document is guidance for a GovStack-style Adapter. It does not describe every adapter that may be built. Teams will build adapters that go beyond it, for example ones that queue requests or convert between synchronous and asynchronous interfaces, and this document does not forbid them. It states what a component does, and does not do, to be assessed as a GovStack Adapter. Whatever goes beyond it is outside that assessment.

A conformant software solution meets the core of this document. It may also claim one or more of these extensions, and meets every requirement of each extension it claims:

- Response Composition: fulfilling one operation of the Target Specification through several synchronous calls to the native interface, composed into one response.
- Event Bridging: publishing the events the Target Specification defines when the corresponding change happens in the Adapted Product.
- Tenant Routing: serving several tenants of one Adapted Product through one Adapter, each with its own credentials.

## Relationships

This document extends `govstack:spec:cfr`. A conformant software solution meets the requirements of both.

The Adapter Building Block performs no role in a Domain Reference Architecture of its own. In every deployment it performs, together with its Adapted Product, the role of its Target Specification.

## Covered

**Core**

- **Contract Exposure**: exposing the operations of the Target Specification at the paths it defines, routing them to the native interface, and answering undeclared operations (Class 1 of Architecture 1.0.0)
- **Data Translation**: translating request and response bodies, codes, identifiers, dates and pages between the Target Specification and the native interface, without loss (Class 2 of Architecture 1.0.0)
- **Error Translation**: returning the errors of the Target Specification for every native failure, without leaking native detail
- **Access Mediation**: checking Consumer credentials and scopes before any native call, and protecting the credentials the Adapter uses for the native interface
- **Adapter Description**: declaring the Target Specification, the Adapted Product, and the operations the Adapter supports, supports in part or does not support
- **Traceability**: correlating each request with the native calls it caused, in logs and metrics that keep personal data out
- **Mapping Management**: documenting, versioning and testing the mappings the Adapter applies

**Response Composition extension**

- **Response Composition**: fulfilling one operation through several synchronous native calls and composing one response (Class 3 of Architecture 1.0.0)

**Event Bridging extension**

- **Event Bridging**: detecting changes in the Adapted Product and publishing the events of the Target Specification

**Tenant Routing extension**

- **Tenant Routing**: routing each request to the right tenant of the Adapted Product with that tenant's credentials

## Not covered

| Excluded | Owned by |
|---|---|
| What each operation of the Target Specification does, and its tests | The Target Specification |
| Behaviour, data and internal access rules of the Adapted Product | The Adapted Product's vendor or operator |
| Asynchronous and long-running transactions; multi-step processes with retry, rollback or compensation | `govstack:spec:bb:workflow` |
| Calls an existing application makes to other Building Blocks (outbound integration) | `govstack:spec:bb:workflow` |
| Transport of requests between organisations and their mutual authentication | `govstack:spec:bb:information-mediator` |
| Authentication of end users, issuance of tokens | `govstack:spec:bb:identity` and `govstack:spec:cfr` |
| Exposing a database that has no API as a GovStack interface | Open; see `resources/open-questions.md` |
| Service discovery of Adapters and Building Blocks | Open; see `resources/open-questions.md` |
| Hosting, backup, scaling and availability of the Adapter | `govstack:spec:cfr` and the deployment |
| The choice between an Adapter and a native implementation | The adopting government, with the guidance in `resources/implementation-guide.md` |

## Ownership

Owned by the GovStack Architecture team until a Working Group is formed (to be confirmed). Change requests are raised as issues in the specification's repository.
