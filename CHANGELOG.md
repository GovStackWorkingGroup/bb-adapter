---
title: Changelog
---

All notable changes to this specification are documented in this file. The format is based on
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this specification adheres to
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.1-draft] - unreleased

### Added

- First draft. Casts the adapter concept of the GovStack Architecture 1.0.0 (chapter 6.1, *Adaptors*) and the
  wiki page *Adaptor Concept* (2023) into the structure of `bb-template` (branch `beta/2.0`) and the Specification
  Framework (branch `feat/functionalities_extensions_capabilities`).
- The three adaptor classes of Architecture 1.0.0 are kept: Class 1 (URL rewriting) is *Contract Exposure*, Class 2
  (payload mapping) is *Data Translation*, both in the core; Class 3 (synchronous one-to-many calls) is the
  *Response Composition* extension.
- New relative to Architecture 1.0.0: error translation, access mediation, the Adapter Descriptor, traceability,
  mapping management, and the Event Bridging and Tenant Routing extensions.
