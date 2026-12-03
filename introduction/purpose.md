---
title: Purpose
---

# Purpose

## Value

The Adapter Building Block exists so that a government can use the software it already has, or the software product it prefers, in a GovStack architecture, without waiting for the product's vendor to implement a GovStack specification and without rewriting the services that depend on it.

Today most software products that a government runs, such as a health information system, a civil registry or a document store, already do the work a GovStack Building Block describes, but through their own interface: their own paths, data structures, codes, errors and authentication. A service that wants to use them must integrate with each product separately, and when the product is replaced, every integration is rewritten. The Adapter provides **Contract Fulfilment**, **Faithful Translation**, **Access Protection**, **Transparent Coverage** and **Traceability**, so that a product reached through an Adapter behaves, at its interface, like a native implementation of the GovStack specification. Together these give **Product Replaceability**: the services built against the GovStack interface keep working when the product behind it changes.

A common specification matters here for two reasons. The first is **assurance**. An Adapter can be a few hundred lines of code written for one country, or a configuration of an off-the-shelf integration platform. Without an agreed statement of what an Adapter must do, a buyer cannot tell a faithful Adapter from one that silently drops fields, leaks credentials or claims operations it does not fulfil, and an assessor cannot say whether "product X conforms through an Adapter" means anything. The second is **replaceability**. The point of a GovStack interface is that the software behind it can change. That holds only if every Adapter exposes the interface in the same way and declares its gaps in the same way, so that the next Adapter, or a native implementation, can take its place.

Every capability is provided by every conformant Adapter. The Response Composition, Event Bridging and Tenant Routing extensions extend Contract Fulfilment and Access Protection to products whose interface needs several calls per operation, to Target Specifications that define events, and to products that serve several tenants.

## Place in larger systems

The Adapter operates within the GovStack Architecture, and every conformant Adapter meets the GovStack cross-functional requirements.

The Adapter is unlike most Building Blocks: it does not perform a role of its own in a domain. It stands in for another Building Block. For each deployment it is bound to one **Target Specification**, the GovStack specification whose interface it exposes, and to one **Adapted Product**, the existing software product it fronts. Together, the Adapter and the Adapted Product perform the role that the Target Specification describes. The Adapter is what makes that possible; the Adapted Product does the actual work.

It commonly works with:

- the **Information Mediator** Building Block, which carries requests between deployments across organisational boundaries. A Consumer in another organisation reaches the Adapter through the Information Mediator, as it would reach a native implementation;
- the **Workflow** Building Block, which handles what an Adapter does not: asynchronous and long-running transactions, multi-step processes with retry, rollback or compensation, and calls an existing application makes to other Building Blocks;
- the **Identity** Building Block, whose tokens a Consumer presents and which the Adapter checks before calling the Adapted Product.

```mermaid
flowchart LR
  Consumer["Consumer<br/>(service application or Building Block)"]
  IM["Information Mediator BB"]
  subgraph Role["Performs the role of the Target Specification"]
    direction LR
    Adapter["<b>Adapter Building Block</b>"]
    Product["Adapted Product<br/>(existing software)"]
    Adapter -- "native API calls" --> Product
  end
  Workflow["Workflow BB"]
  Consumer -- "Target Specification API" --> Adapter
  Consumer -. "across organisations" .-> IM
  IM -. "Target Specification API" .-> Adapter
  Workflow -- "Target Specification API" --> Adapter
```

*Figure 1: the Adapter and the Adapted Product together perform the role of the Target Specification. A Consumer cannot tell them apart from a native implementation.*
