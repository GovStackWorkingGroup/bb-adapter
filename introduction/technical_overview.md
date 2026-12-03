---
title: Technical Overview
---

# Technical Overview

## Market assessment

This draft started from GovStack's own earlier work: chapter 6.1, *Adaptors*, of the GovStack Architecture 1.0.0, and the wiki page *Adaptor Concept* (2023). These define an adaptor as a candidate-specific bridge between the API a Building Block specification defines and the API a product actually offers (A = GS − X), name three synchronous classes of adaptor (URL rewriting, payload mapping, and one-to-many calls with response composition), and place asynchronous and multi-step work in the Workflow Building Block.

It then looked at the four kinds of software that are used to build adapters in practice:

| Kind of software | How it adapts an interface | What it contributed |
|---|---|---|
| Custom code | A small service written for one product, often generated from the two API descriptions | Shows the minimum an adapter is; any requirement here must be cheap to meet in a few hundred lines |
| API gateways with transformation | Route rewriting and request and response templates configured on a gateway | Class 1 and simple Class 2 at low cost; weak on code maps, composition and testing of mappings |
| Integration platforms | Declarative or scripted mappings run by a platform, with credential stores, logging and connectors to common products | Class 2 and 3, event detection by webhook or polling, multi-tenant credentials, run history |
| Orchestration languages and service buses | Mapping and routing expressed in a dedicated language or framework | Class 3 and beyond, overlapping with the Workflow Building Block |

It also examined the conventions an adapter must honour in a GovStack architecture: the OpenAPI descriptions and error model of Building Block specifications, the GovStack API design guidance, the Information Mediator's model of services and clients, and the cross-functional requirements on security, logging and correlation.

What every kind has in common became the core: an adapter exposes another interface's operations (Contract Exposure), translates data in both directions (Data Translation), and has to say something when the product fails (Error Translation). Three things the earlier GovStack material did not address, but that decide whether an adapter can be trusted, were added to the core: an adapter must not become a way around access control (Access Mediation), it must say what it does and does not fulfil (Adapter Description), and it must be possible to see and check what it did (Traceability, Mapping Management). The differences that matter between the kinds of software became extensions: only some products need several calls per operation, only some Target Specifications define events, and only some deployments put several tenants behind one adapter.

Two things some of the surveyed software does were left out, and are owned elsewhere: multi-step and asynchronous processes, which belong to the Workflow Building Block as Architecture 1.0.0 already decided, and calls from an existing application out to other Building Blocks, which are integration in the other direction. The scope names their owners.

## Functionalities

| Functionality | Realises | Conformance | Description | Requirements |
|---|---|---|---|---|
| Contract Exposure | Contract Fulfilment, Product Replaceability | Core | Consumers call the Adapted Product through the operations, paths and versions of the Target Specification, and never need to know the product's own interface | `requirements/contract-exposure.md` |
| Data Translation | Faithful Translation, Contract Fulfilment | Core | Data passes between the GovStack contract and the product's own structures, codes, identifiers and pages without being lost, altered or invented | `requirements/data-translation.md` |
| Error Translation | Contract Fulfilment, Access Protection | Core | When the product refuses a request or fails, the Consumer receives the error the Target Specification defines, and nothing about the product's internals | `requirements/error-translation.md` |
| Access Mediation | Access Protection | Core | The Adapter checks who is calling before it calls the product, and the credentials it holds for the product give it only what it needs and never leave it | `requirements/access-mediation.md` |
| Adapter Description | Transparent Coverage, Product Replaceability | Core | Consumers, buyers and assessors read from the Adapter which Target Specification and product it binds, and which operations it supports in full, in part or not at all | `requirements/adapter-description.md` |
| Traceability | Traceability | Core | Operators follow each request through the Adapter to the product calls it caused, and see how the Adapter is performing, without personal data spilling into logs | `requirements/traceability.md` |
| Mapping Management | Transparent Coverage, Faithful Translation, Product Replaceability | Core | The mappings an Adapter applies are written down, versioned and tested, so that they can be reviewed, repaired and handed to another team | `requirements/mapping-management.md` |
| Response Composition | Contract Fulfilment | Response Composition extension | A Target Specification operation that the product can only answer through several calls is fulfilled in one synchronous exchange, with one composed response | `requirements/response-composition.md` |
| Event Bridging | Contract Fulfilment | Event Bridging extension | Subscribers receive the events the Target Specification defines when the product changes, even though the product does not emit them itself | `requirements/event-bridging.md` |
| Tenant Routing | Access Protection, Contract Fulfilment | Tenant Routing extension | One Adapter serves several tenants of a product, each reached with its own credentials and none able to reach another's data | `requirements/tenant-routing.md` |

The capabilities divide as follows. **Contract Fulfilment** rests on Contract Exposure and Data Translation; the extensions widen it to products that need composition, to Target Specifications with events, and to multi-tenant products. **Faithful Translation** is Data Translation, made checkable by Mapping Management. **Access Protection** is Access Mediation, with Error Translation keeping native detail out of responses and Tenant Routing keeping tenants apart. **Transparent Coverage** is Adapter Description, backed by the Mapping Specification of Mapping Management. **Traceability** is Traceability. **Product Replaceability** is not a functionality of its own: it is the result of the others, because a Consumer that sees only the Target Specification, and a declared coverage, can be moved to another Adapter or a native implementation unchanged.

### Core and extensions

The core is what makes a software solution an Adapter: it exposes the Target Specification's operations in front of a product, translates in both directions, fails in the Target Specification's terms, does not weaken access control, and declares and documents what it does. An Adapter that meets only the core covers Classes 1 and 2 of Architecture 1.0.0, which is enough for any product whose interface offers one call per operation. That is a useful Adapter on its own.

| Extension | Adds | Functionalities | Role served | Requires |
|---|---|---|---|---|
| Response Composition | Fulfilling an operation through several synchronous native calls, composed into one response (Class 3) | Response Composition | | |
| Event Bridging | Publishing the Target Specification's events on behalf of a product that does not emit them | Event Bridging | | |
| Tenant Routing | Several tenants of one product behind one Adapter, each with its own credentials | Tenant Routing | | |

Each is an extension because conformant Adapters legitimately lack it. A product whose API maps one call to one operation needs no composition. A Target Specification that defines no events gives Event Bridging nothing to do. A single-tenant deployment has nothing to route. An Adapter for a modern product with a rich API usually claims only the core; an Adapter for a legacy product claims Response Composition; an Adapter offered as a shared service to several ministries claims Tenant Routing.

```mermaid
flowchart LR
  Consumer(["Consumer"])
  Operator(["Operator"])
  Assessor(["Buyer or assessor"])
  Subscriber[["Event subscriber"]]
  Product[["Adapted Product"]]

  subgraph BB["Adapter Building Block"]
    direction TB
    subgraph Core["Core"]
      Expose["Contract Exposure"]
      Access["Access Mediation"]
      Translate["Data Translation"]
      Errors["Error Translation"]
      Describe["Adapter Description"]
      Trace["Traceability"]
      Mapping["Mapping Management"]
    end
    subgraph ExtC["Response Composition extension"]
      Compose["Response Composition"]
    end
    subgraph ExtE["Event Bridging extension"]
      Events["Event Bridging"]
    end
    subgraph ExtT["Tenant Routing extension"]
      Tenants["Tenant Routing"]
    end
    Expose --> Access
    Access --> Translate
    Translate --> Errors
    Translate --> Compose
    Access --> Tenants
    Mapping -. "defines" .-> Translate
    Mapping -. "defines" .-> Events
  end

  Consumer -- "Target Specification API" --> Expose
  Consumer -- "descriptor" --> Describe
  Assessor -- "descriptor, Mapping Specification" --> Describe
  Operator -- "logs, metrics, health" --> Trace
  Translate -- "native calls" --> Product
  Compose -- "native calls" --> Product
  Product -- "changes" --> Events
  Events -- "Target Specification events" --> Subscriber
```

*Figure 2: functionality map of the Adapter Building Block, with its core and three extensions.*

## Actors

| Actor | Kind | Boundary | Reaches the Building Block through | Specified where |
|---|---|---|---|---|
| Consumer | System: a service application, another Building Block or the Workflow Building Block | Outside | Contract Exposure, Adapter Description | The Target Specification defines what the Consumer may call |
| Adapted Product | System | Outside | Data Translation, Response Composition, Event Bridging | Its vendor's documentation of the Native API |
| Event subscriber | System | Outside | Event Bridging (Event Bridging extension) | The Target Specification |
| Operator | Person or monitoring system | Outside | Traceability | `govstack:spec:cfr` for the inherited parts |
| Buyer or assessor | Person | Outside | Adapter Description, Mapping Management | Not specified: a person is not assessed |

## Interfaces

| Interface | Counterpart | Direction | Functionality | Type | Contract defined in |
|---|---|---|---|---|---|
| Target Specification API | Consumer | Inbound | Contract Exposure, Data Translation, Error Translation, Access Mediation | Service API | The Target Specification's API description |
| Adapter Descriptor and health | Consumer, operator, assessor | Inbound | Adapter Description, Traceability | Service API | This specification, `resources/api.yml` |
| Native API | Adapted Product | Outbound | Data Translation, Response Composition, Event Bridging, Tenant Routing | Consumed API | The Adapted Product's documentation |
| Target Specification events | Event subscriber | Outbound | Event Bridging | Event | The Target Specification |
| Mapping Specification | Buyer, assessor, maintainer | Delivered with the Adapter | Mapping Management | File | This specification, *Mapping Management* |
