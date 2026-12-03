---
title: Implementation guide
---

# Implementation guide

This page is informative. It helps a country team, a vendor or an AI coding assistant decide whether an Adapter is the right tool, choose how to build one, and build one that conforms.

## Is an Adapter the right tool?

Start from the Target Specification and the Adapted Product's Native API, and classify each operation of the Target Specification. This is the paper exercise proposed in the 2023 review of the *Adaptor Concept*.

| The operation needs | Class | Covered by |
|---|---|---|
| A different path or host, same data | 1 | Core (*Contract Exposure*) |
| A different data shape, format, codes or errors | 2 | Core (*Data Translation*, *Error Translation*) |
| Several native reads, composed into one response; or one atomic native write | 3 | *Response Composition* extension |
| Several native writes that must all succeed, retry or compensation, or a result that arrives later | | Not an Adapter. Use the Workflow Building Block, or ask the vendor for a native implementation |
| Data the Adapted Product does not hold at all | | Not an Adapter. Declare the operation `NOT_SUPPORTED`, or choose another product |

If most operations land in the last two rows, an Adapter will produce an adapted solution with large declared gaps. That is a finding worth reporting, not a reason to fill the gaps with invented data (MAP-5).

## Ways to build an Adapter

Every approach below can conform. The specification constrains what the Adapter does at its interfaces, not how it is built.

| Approach | Suited to | Watch for |
|---|---|---|
| **Custom code**: a small service, in any language, for one product | Few operations, unusual native protocols (HL7 v2, SOAP, files), teams that want full control | MGT-1 to MGT-3: write the Mapping Specification and tests as you go; they are cheap at the start and expensive later |
| **API gateway with transformations**: route rewriting and request/response templates | Class 1 and simple Class 2, where an organisation already runs a gateway | MAP-6 and MAP-7 (code maps) and ERR-2 are hard to express in templates; MGT-3 tests are often missing |
| **Integration platform**: declarative or scripted mappings, connectors, credential store, run history | Class 2 and 3, Event Bridging by webhook or polling, Tenant Routing, teams maintaining many Adapters | EXP-6: platforms that queue work asynchronously by default must be run in synchronous mode; MGT-2: export mappings to version control |
| **Orchestration language or service bus** | Organisations already standardised on one | The line with Workflow (CMP-3); it is easy to build a process engine where an Adapter was meant |

In every approach, the deployed, configured whole is the Adapter that is assessed. A platform does not conform on its own; an Adapter built on it does.

## A build sequence that works

This sequence suits a person, and suits an AI coding assistant working with a person reviewing each step.

1. **Gather the inputs.** The Target Specification's API description and requirement files; the Native API's documentation, ideally an OpenAPI or WSDL file; a handful of real or realistic native records, with personal data removed.
2. **Classify the operations** with the table above. Decide which operations will be `SUPPORTED`, `PARTIAL` and `NOT_SUPPORTED`.
3. **Write the Mapping Specification first** (MGT-1), using the section list in *Mapping Management*. Field tables, code maps, error mappings, gaps. Have someone who knows the Adapted Product's data review it. Most Adapter defects are mapping defects, and they are cheapest to fix here.
4. **Write the Adapter Descriptor** (DSC-1 to DSC-5) from the Mapping Specification.
5. **Build a simulator of the Native API** (MGT-4) from the documentation and sample records.
6. **Write mapping tests** (MGT-3) from the field tables: one test per mapping rule and per code map, in both directions.
7. **Implement** the Adapter until the mapping tests pass.
8. **Run the Target Specification's tests** (EXP-1) against the Adapter and the simulator, then against a test instance of the Adapted Product.
9. **Walk through this specification's requirements** and record, for each AUDITABLE one, where its evidence is.

### Notes for AI-assisted development

- Give the assistant the requirement files of this specification and of the Target Specification, not only the API descriptions. The requirements carry rules (MAP-5, CMP-3, ERR-5, TRC-4) that an API description does not.
- Ask for the Mapping Specification as a separate artefact before any code, and review it. Generated code that follows a reviewed mapping is far easier to check than code whose mapping is implicit.
- Watch for invented defaults. An assistant asked to make responses validate will fill required fields with plausible values. MAP-5 forbids this; the gap goes in the Adapter Descriptor.
- Watch for silent retries and queueing added "for resilience". ERR-5 and EXP-6 restrict both.
- Keep native credentials out of the prompt, the repository and the Mapping Specification (SEC-4).

## Choosing extensions

| Situation | Claim |
|---|---|
| Modern product, one native call per operation | Core only |
| Legacy product that spreads one resource over several native resources | Response Composition |
| Target Specification defines events that subscribers rely on | Event Bridging |
| One Adapter offered as a shared service to several organisations | Tenant Routing |
