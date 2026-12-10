# Next steps: review follow-ups for the Adapter specification draft

This is a work brief for an agent picking up the review of the first draft (commit `325b4a6`). The repo is a
**specification**, not code: Markdown requirement files with YAML front matter, plus an OpenAPI 3.1 file
(`resources/api.yml`). The findings below are logic gaps and inconsistencies in the spec.

## Conventions to follow

- Requirements live in the YAML front matter of `requirements/*.md`. Each one has `id` (left empty),
  `status: DRAFT`, `level` (REQUIRED/RECOMMENDED), `observability`, `interaction`, optional `contract`,
  `statement`, optional `documentation`, `api_operation_id` and `test`. The label is in the comment above it
  (`# EXP-8 (working label; ...)`). New requirements take the next free number in their prefix.
- In `documentation`, use the existing prefixes: `Condition:`, `Constraint:`, `Evidence:`.
- **If you add, remove or change the level of a requirement, update the README "In numbers" table.**
  Recount from the front matter and don't trust the table.
- Keep every front matter block valid YAML. Validate with:
  `for f in requirements/*.md; do ruby -ryaml -e 'YAML.safe_load(File.read(ARGV[0]).split(/^---$/)[1])' "$f" || echo "BAD $f"; done`
  (system Ruby works; the repo's asdf Python has no version pinned, so use `/usr/bin/python3` if you need
  Python).
- Validate `resources/api.yml` as OpenAPI 3.1 after editing it, for example with
  `npx @redocly/cli lint resources/api.yml`.
- When you rename or move a requirement, grep the whole repo for the old label.
- Prose style: plain, short sentences, British spelling (the existing text uses "fulfil", "behaviour"). Don't
  overuse em dashes, and never put spaces around them.

## Tasks

Ordered by priority. Tasks marked **needs a decision** have more than one reasonable fix. Pick the
recommended option unless the maintainer has said otherwise, and record the choice in the commit message or
in `resources/open-questions.md`.

### 1. Make the descriptor schema enforce its conditional rules

`resources/api.yml` (descriptor schema, around lines 62–160). Several REQUIRED rules exist only in prose, so
non-conformant descriptors still validate:

- `events` must be present when `extensions` contains `events` (EVT-3).
- `events.pollingIntervalSeconds` must be present when `events.detection` is `POLLING` (EVT-3).
- `events.catchUpWindowSeconds` (or whatever field carries the EVT-4 limit) must be present whenever `events`
  is present (EVT-4).
- `gaps` must be present and non-empty when an operation's `support` is `PARTIAL` (DSC-3).

**Fix:** add JSON Schema 2020-12 `if`/`then` (or `dependentRequired`) blocks. OpenAPI 3.1 supports both.
Also add EVT-4 to `getAdapterDescriptor`'s description, which currently doesn't mention it.
**Done when:** a descriptor that breaks any of these rules fails validation, and the existing example still
passes.

### 2. Say where `/adapter/v1/...` lives relative to the deployment base path

`resources/api.yml:14-19`. EXP-2 allows a deployment base path (several Adapters behind one host), but the
spec never says whether `/adapter/v1` sits under that base path or at the host root. Two Adapters at `/dms`
and `/registry` would both claim `/adapter/v1/descriptor` at the root.

**Fix:** state that the Adapter's own operations sit under the same deployment base path as the Target
Specification API, for example `{basePath}/adapter/v1/descriptor`. Add a matching constraint to EXP-2 or the
descriptor requirement in `requirements/adapter-description.md`. Drop the "cannot collide" claim at line 14,
since a Target Specification is free to define `/adapter/...`. Say what happens if one does (recommended: the
deployment must choose a base path that avoids the clash).

### 3. One descriptor can't describe several major versions (**needs a decision**)

`resources/api.yml:62` (`targetSpecification`) and `:102` (`operations`). EXP-7 recommends serving each major
version of the Target Specification under its own base path, but the descriptor has one `version` and one
`operations` map keyed by `operationId`.

**Options:**
- **(Recommended)** One descriptor per major version, served under that version's base path. This follows
  naturally from task 2. Add a sentence to EXP-7 and to the descriptor requirement.
- Make `targetSpecification` and `operations` arrays, one entry per version.

### 4. The DMS example lets an Adapter widen access and skip the permission tests

`resources/examples.md:36`. The example treats a product role that grants *more* than the requested DMS
permission as a PARTIAL gap (DSC-3). Under EXP-1, tests that depend on a declared gap are skipped, so a
READ-only Consumer could delete files and the Adapter would still conform. This goes against SEC-2 and the
Access Protection capability.

**Fix:** rewrite the bullet so that an over-granting role mapping is **not** a gap. Either the Adapter
enforces the narrower permission itself, or the operation is `NOT_SUPPORTED`. Consider a sentence in DSC-3
(`requirements/adapter-description.md:29`) saying that gaps describe data or behaviour the Adapter does not
provide, and never extra access.

### 5. Inbound values for gap fields are silently dropped (**needs a decision**)

`requirements/data-translation.md` (MAP-1, around line 16). For a PARTIAL operation, MAP-1 says to accept
every valid body, but a value for a declared gap field (`examples.md:24`: `/email`) has nowhere to go. The
Consumer gets a success, and the data is lost without anyone being told.

**Options:**
- **(Recommended)** Add a REQUIRED Data Translation requirement: a request that carries a value for a field
  declared as a gap is rejected with the Target Specification's validation error, without a native call (the
  same pattern as MAP-3). Optional fields left empty are fine.
- Accept the request but signal the dropped fields, for example in a response header. This is weaker, and it
  needs a header the Target Specification may not define.

Update `examples.md:24` to show the chosen behaviour, and update the README counts.

### 6. Unauthenticated descriptor and health endpoints (**needs a decision**, low priority)

`resources/api.yml:28, :42`. `security: []` lets anyone read the product name, its tested versions and the
Mapping Specification URL, which helps an attacker fingerprint a legacy system.

**Recommended:** keep health unauthenticated, but cut it down to a status with no product detail. Let the
deployment require credentials on the descriptor (use an optional security requirement such as
`security: [{}, {bearerAuth: []}]`, plus a sentence of prose). Document the trade-off in the descriptor
requirement either way.

### 7. Smaller clean-ups

- **Requirements with no target.** TRC-5 (metrics) is SERVICE_API, but `api.yml` has no metrics operation.
  Either add one or point `contract` at the CFR monitoring format. EVT-3 is CONSUMED_API but has
  `api_operation_id: getAdapterDescriptor`. Move the descriptor reference into its documentation, or split
  out the "states the interval in the descriptor" part. Sweep all SERVICE_API requirements for a missing
  `contract` or `api_operation_id`.
- **Version string.** `CHANGELOG.md:9` and `metadata.yml:16-17` use `0.1-draft`, which isn't SemVer.
  `api.yml:4` uses `0.1.0-draft`. Use `0.1.0-draft` everywhere. Check whether `url_suffix` is consumed by
  tooling before you change it.
- **ERR-6 repeats TRC-1.** `requirements/error-translation.md:75`. Delete ERR-6, or reduce it to a
  cross-reference that says the correlation identifier is also returned on errors. Update the counts.
- **REQUIRED relying on RECOMMENDED.** MGT-1's evidence relies on DSC-5 and an optional schema field. MAP-8
  relies on MAP-11 for declaring identifier tables. Either raise the dependency to REQUIRED, or reword the
  REQUIRED one so that it stands alone.
- **Missing reference.** The Identity Building Block is cited in `requirements/access-mediation.md:89` but
  missing from `introduction/references.md`.
- **Health status codes.** Define the HTTP status that goes with each health `status` value (for example 200
  for UP and DEGRADED, 503 for DOWN) in `api.yml` around line 156.
- **CHANGELOG.** Under `[0.1.0-draft]`, add a short "Changed" note that CMP-3 moved into the core as EXP-8
  and EVT-5 became REQUIRED. Do the same for anything above that changes a level or moves a requirement.

## Out of scope

- Don't assign official requirement numbers (`id:`). Those are issued on acceptance.
- Don't resolve the items already in `resources/open-questions.md` unless a task above says to touch one.
