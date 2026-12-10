# Adapter TDR no. 01 - No conversion between synchronous and asynchronous interfaces

### Decision Title:
No conversion between synchronous and asynchronous interfaces

### Date:
2026-12-10, 10:57 CET (09:57 UTC)

### Decision ID:
ADAPTER-TDR-2026-12-1

### Status:

OPEN. The Working Group is happy with the direction recorded here, but the decision is not fully closed. The question of whether an Adapter may hold the state of an asynchronous operation is still to be settled.

### Decision Statement:

A GovStack Adapter does not convert between synchronous and asynchronous interfaces, in either direction. It does not turn a synchronous operation of the Target Specification into an asynchronous exchange with the Adapted Product, and it does not put a synchronous contract in front of a Native API that delivers its result later. Work that needs such a conversion belongs to the Workflow Building Block, or to a native implementation by the vendor.

This specification is guidance for a GovStack-style Adapter. It does not try to describe every adapter that will be built. Many teams will build adapters of their own that go well beyond it, including ones that queue, poll or convert between interaction styles. The specification does not stop them. It states what a component must do, and must not do, to be assessed as a GovStack Adapter.

### Participants:

- Kristo
- Nico
- Ali González-García
- Yuliia Kravchenko
- David Higgins
- Taylor Downs
- Farai

### Responsible Owner(s):

To be confirmed.

### Supporting References:

- [GovStack Architecture 1.0.0, chapter 6.1, *Adaptors*](https://specs.govstack.global/architecture)
- EXP-6, EXP-8 in [`requirements/contract-exposure.md`](../requirements/contract-exposure.md)
- ERR-5 in [`requirements/error-translation.md`](../requirements/error-translation.md)
- [`requirements/response-composition.md`](../requirements/response-composition.md)
- [`requirements/event-bridging.md`](../requirements/event-bridging.md)
- [`resources/implementation-guide.md`](../resources/implementation-guide.md), *Is an Adapter the right tool?*
- [`resources/open-questions.md`](../resources/open-questions.md), *Asynchronous Target Specification operations*

### Voting Outcome (if applicable):

No vote was held. All participants listed above were present, and agreed on the direction. The decision has not been formally closed.

## 1. Decision Drivers

- Every class of adaptor in GovStack Architecture 1.0.0 is synchronous. The Architecture already sends asynchronous and long-running transactions to the Workflow Building Block.
- Converting between interaction styles means holding the state of a request after the exchange ends: a queue, a job record, a callback registration or a polling loop. That is the start of a process engine, and it blurs the line between an Adapter and Workflow that EXP-6 and EXP-8 draw.
- The draft was silent on one common case: an Adapted Product whose Native API accepts a job and delivers the result later, behind a Target Specification operation that is synchronous. Reviewers asked whether the Adapter handles it.
- State held by the Adapter is also a data protection concern. Kristo noted that an Adapter which keeps the state of a request becomes one more place where personal data is stored, and so one more place to cover under GDPR. MAP-11 already limits what an Adapter keeps after the exchange to the state its Mapping Specification declares.
- In practice, people will build adapters that do far more than this specification describes. The specification needs to say plainly that it is guidance for one well-bounded kind of adapter, and not a claim about all of them.

## 2. Considered options

| Option | Outcome | Reason |
| --- | --- | --- |
| The Adapter converts between synchronous and asynchronous interfaces (queues requests, polls or waits for callbacks, completes later) | Rejected | Needs state held across exchanges, retry and time-out handling. This is the work of the Workflow Building Block. |
| The Adapter stays synchronous and does no conversion; conversion goes to Workflow or to a native implementation | **Preferred direction** | Keeps the Adapter small, testable and consistent with Architecture 1.0.0, and adds no new store of personal data. |

## 3. Decision outcome

The outcomes below record the agreed direction. They are not final until this record is closed.

| Case | Outcome |
| --- | --- |
| Target Specification operation is synchronous, Native API is synchronous | In scope. The Adapter answers in the same exchange (EXP-6). |
| Target Specification operation is synchronous, Native API delivers its result later | **Not handled by an Adapter.** Use the Workflow Building Block, ask the vendor for a native implementation, or declare the operation `NOT_SUPPORTED`. |
| Target Specification operation is asynchronous, Native API is synchronous | **Not handled by an Adapter.** The Adapter does not invent an asynchronous exchange on top of a synchronous product. |
| Target Specification defines an asynchronous pattern for the operation | Unchanged. EXP-6 already allows the Adapter to follow the pattern the Target Specification defines. Whether the Adapter may hold the state of that operation itself is still an open question and is not settled here. Any state the Adapter holds would be a further store of personal data to cover under GDPR (Kristo). |
| Adapters that go beyond this specification | Outside the specification. They may be built and may be useful, but the parts that convert between interaction styles are not assessed as a GovStack Adapter. |

Event Bridging is not affected. Publishing the Target Specification's events from the Adapted Product's notifications, or by polling, is change notification. It is not the conversion of a request and response operation.

### Action items

| Task | Owners | Status |
| --- | --- | --- |
| Add the case of a Native API that delivers its result later to the documentation of EXP-6, and to the classification table in `resources/implementation-guide.md` | To be assigned | Pending |
| Resolve the open question *Asynchronous Target Specification operations* in `resources/open-questions.md` | To be assigned | Pending |
| Reference this decision record in `CHANGELOG.md` for version 0.1-draft | To be assigned | Pending |
| Close this decision record once the question of state is settled | To be assigned | Pending |
