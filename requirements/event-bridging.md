---
title: Event Bridging
description: |
  Subscribers receive the events the Target Specification defines when the product changes, even though
  the product does not emit them itself.
realises: [fulfilment]
conformance: EXTENSION
extension: events
requirements:
  # EVT-1 (working label; the number is issued on acceptance)
  - id:
    status: DRAFT
    level: REQUIRED
    observability: OBSERVABLE
    interaction: EVENT
    contract: The events defined in the Target Specification
    statement: "The Adapter publishes each event the Target Specification defines for a declared operation when the corresponding change occurs in the Adapted Product."
    documentation: |
      Includes changes made directly in the Adapted Product, not only those made through the Adapter.
    api_operation_id:
    test:
  # EVT-2 (working label; the number is issued on acceptance)
  - id:
    status: DRAFT
    level: REQUIRED
    observability: OBSERVABLE
    interaction: EVENT
    contract: The events defined in the Target Specification
    statement: "The Adapter publishes each event in the payload format the Target Specification defines, translated with the mappings it uses for responses."
    api_operation_id:
    test:
  # EVT-3 (working label; the number is issued on acceptance)
  - id:
    status: DRAFT
    level: REQUIRED
    observability: OBSERVABLE
    interaction: CONSUMED_API
    statement: "The Adapter detects changes in the Adapted Product through a notification mechanism the Adapted Product offers, or by polling at an interval stated in the Adapter Descriptor."
    documentation: |
      Notification mechanisms include webhooks, message queues and change feeds. The Adapter Descriptor
      states the mechanism used and, for polling, the interval, so that subscribers know the greatest delay
      to expect.
    api_operation_id: getAdapterDescriptor
    test:
  # EVT-4 (working label; the number is issued on acceptance)
  - id:
    status: DRAFT
    level: REQUIRED
    observability: OBSERVABLE
    interaction: EVENT
    statement: "The Adapter publishes at least once each change that occurred while it was unavailable, when it becomes available again."
    documentation: |
      Constraint: limited to changes the Adapted Product still reports when the Adapter resumes, for example
      within the retention of its change feed. The Adapter Descriptor states that limit.
    api_operation_id:
    test:
  # EVT-5 (working label; the number is issued on acceptance)
  - id:
    status: DRAFT
    level: REQUIRED
    observability: OBSERVABLE
    interaction: EVENT
    statement: "The Adapter gives each event an identifier that stays the same when the event is published again, so that a subscriber can discard duplicates."
    documentation: |
      REQUIRED because EVT-4 makes publication at-least-once: duplicates will occur, and subscribers need a
      way to recognise them.
    api_operation_id:
    test:
---

# Description

Many Target Specifications define events: a file was created, a payment settled, a record changed. Few existing products emit them in the Target Specification's form, and some emit none at all. Event Bridging lets the Adapter fill that gap, so that a subscriber written against the Target Specification works with an adapted product as with a native one.

This extension departs from GovStack Architecture 1.0.0, which said that adaptors "should not be used for outbound requests". The departure is narrow: the events published are those the Target Specification itself defines, to subscribers the Target Specification describes, so the Adapter is still only standing in for the Target Specification's interface. It does not call other Building Blocks on the Adapted Product's behalf. Whether this is the right line is listed in `resources/open-questions.md`.

# Workflow

```mermaid
sequenceDiagram
  participant P as Adapted Product
  participant A as Adapter
  participant S as Subscriber
  alt product offers notifications
    P->>A: native notification (webhook, message)
  else product offers none
    A->>P: poll for changes since last checkpoint
    P-->>A: changed records
  end
  A->>A: translate to Target Specification event (EVT-2)
  A->>S: publish event, with stable event identifier (EVT-1, EVT-5)
```
