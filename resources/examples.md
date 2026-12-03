---
title: Examples
---

# Examples

These examples are informative and illustrative. The first two come from the GovStack wiki page *Adaptor Concept* (2023), restated in the terms of this specification.

## Register a patient in a legacy HL7 v2 registry (core)

A mobile application registers patients through a GovStack-defined JSON API. The existing patient registry accepts only HL7 v2.5 messages. The government wants to replace the registry later without changing the application.

| Step | What happens | Requirements |
|---|---|---|
| 1 | The application sends `POST /api/v1/register` with a JSON body, as the Target Specification defines | EXP-2 |
| 2 | The Adapter checks the application's token and scope | SEC-1, SEC-2 |
| 3 | The Adapter validates the body against the Target Specification's schema; an invalid body is rejected without reaching the registry | MAP-3 |
| 4 | The Adapter maps the body to a `PID` segment: names, birth date (`YYYYMMDD`), sex through the `sex` code map | MAP-1, MAP-6, MAP-10 |
| 5 | The Adapter sends the message to the registry's internal endpoint, whose address the application never sees | EXP-3, EXP-5 |
| 6 | The registry answers with a `PID` segment carrying the new medical record number | |
| 7 | The Adapter maps it to the Target Specification's response, `{ "patientID": "..." }`, with the identifier format the Target Specification defines | MAP-2, MAP-8 |
| 8 | If the registry rejects the message as a duplicate, the Adapter returns the Target Specification's 409 error, without the HL7 error text | ERR-1, ERR-2, ERR-4 |

The Adapter Descriptor marks `registerPatient` as `SUPPORTED`. If the registry cannot store an email address that the Target Specification allows, the operation is `PARTIAL`, with `/email` listed as a gap.

## Patient with appointments through two REST calls (Response Composition)

The Target Specification lets a Consumer read a patient together with their appointments in one request. The Adapted Product offers `GET /patient/{id}` and `GET /appointments?patient={id}` separately.

The Adapter claims the Response Composition extension. It makes both calls, composes one response (CMP-1), and returns an error if either call fails (CMP-2). Creating a patient together with a first appointment would need two native writes. Unless the product offers a transaction endpoint, CMP-3 does not allow this, and the Target Specification operation is either declared `NOT_SUPPORTED` or handed to the Workflow Building Block.

## Document store behind the Document Management API (core and Event Bridging)

The Document Management Building Block draft (`govstack:spec:bb:dms`, v0.6) defines four permissions, `READ`, `WRITE`, `DELETE` and `SHARE`, and its open questions ask whether products that grant roles instead can be reached "by adapters". In the terms of this specification:

- The mapping from the DMS permissions to the product's roles is a code map (MAP-6). Where a product role grants more than the DMS permission asked for, the Mapping Specification says so, and the operation is `PARTIAL` with the gap described (DSC-3).
- The DMS events (`file.created`, `file.deleted`, ...) are published by the Adapter from the product's own notifications or by polling, under the Event Bridging extension (EVT-1 to EVT-3), with the polling interval stated in the Adapter Descriptor.
- The product's WebDAV interface may serve as the Native API. Offering WebDAV to Consumers directly is a separate DMS requirement (INT-5), not the Adapter's.
