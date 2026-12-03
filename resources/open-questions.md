---
title: Open questions
---

# Open questions

## Does the Building Block format fit?

This draft tests whether the adapter concept can be cast into the functionality and requirement structure of the Specification Framework. It mostly can. The points where it strains are:

- [ ] **The Service API belongs to another specification.** The framework assumes a `SERVICE_API` requirement names an operation in this specification's `resources/api.yml` (Requirements, *Interaction types*, rule 2). Most of the Adapter's service interface is the Target Specification's API, so its `SERVICE_API` requirements name a `contract` instead and leave `api_operation_id` empty. Should the framework allow a specification whose interface is parameterised by another specification?
- [ ] **Composite conformance.** An adapted solution is assessed twice: against the Target Specification (EXP-1) and against this specification. How should GovMarket show this? Proposal: "Product X conforms to DMS 1.0 core through Adapter Y (conforms to Adapter 0.1 core, Event Bridging)."
- [ ] **Is it a Building Block?** The Adapter delivers no business capability of its own; it stands in for another Building Block. Alternatives: a Guide with a normative annex; a cross-cutting specification like the cross-functional requirements; a section of the GovStack Architecture. The functionality and requirement structure worked well enough that this draft keeps it. The name is the open question, not the structure.
- [ ] **Capabilities.** The framework's capabilities are outcomes for beneficiaries of a domain. Here they are outcomes for a government's integration landscape. Is that acceptable?

## Scope

- [ ] **Outbound integration.** Architecture 1.0.0 said adaptors "should not be used for outbound requests" and sent that to the Workflow Building Block. In practice much country integration is outbound or batch (an existing system pushing data to a GovStack Building Block, or a nightly sync). Should a sibling specification, or an extension of this one, cover "consumer-side" adapters?
- [ ] **Event Bridging and the outbound rule.** Event Bridging publishes events, which is outbound traffic. This draft argues that publishing the Target Specification's own events is still standing in for the Target Specification. Does the Architecture team agree?
- [ ] **Asynchronous Target Specification operations.** EXP-6 allows an asynchronous pattern when the Target Specification defines one. Should an Adapter then be allowed to hold the state of that operation itself, or must it delegate to Workflow?
- [ ] **Sector standards as the target.** Architecture 1.0.0 mentions mapping to sector standards such as FHIR. Can a Target Specification be an external standard rather than a GovStack specification, or only a GovStack specification that itself adopts the standard?
- [ ] **Databases without an API.** The 2023 concept page noted that wrapping a database in an API needs a separate solution. Is that in scope for an Adapter whose Native API is SQL, or for another specification?
- [ ] **Information Mediator.** Should registering the adapted solution as a service on the Information Mediator be a requirement, an extension, or left to the deployment?

## Requirements

- [ ] **MAP-5 level.** Forbidding invented values is REQUIRED in this draft. Is that too strict for code lists with mandatory "unknown" values?
- [ ] **EXP-8** (formerly CMP-3, moved into the core). At most one state-changing call per request, unless atomic. Is this the right line between an Adapter and Workflow?
- [ ] **MGT-1 format.** Should the Mapping Specification have a machine-readable schema, so that GovMarket or a test harness can read it? A shared format would also make Adapters portable between platforms.
- [ ] **Descriptor location.** `/adapter/v1/descriptor` or a well-known URI (`/.well-known/govstack-adapter`)? Should native implementations publish the same descriptor, so that every implementation declares its coverage the same way?
- [ ] **Mutability.** Which requirements should be `IMMUTABLE`? Candidates: EXP-1, MAP-5, SEC-1, EXP-8.
- [ ] **Overlap with the cross-functional requirements.** TRC-1, TRC-3, TRC-5 and SEC-6 extend CFR requirements. They should cite the CFR requirement numbers once those are confirmed.
