> **Status:** draft  
> **Audience:** the owner of this fork, for review; upstream later  
> **Last verified:** 2026-10-06  
> **Issues:** none yet (no fork issue and no upstream issue for this spike)

What a view model between an entry and the entry screen of KeePassDX should do, and what the spike leaves out. This is a spike: it asks whether the idea fits, and it does not propose a pull request. Nothing here is implemented.

The page has two groups. The **requirements** (`VM-`) say what the spike must show or keep. The **experiments** (`VX-`) are questions answered by observation; an experiment gives no pass or fail unless it says so.

## 1. The end condition

**The spike does not implement the proposal it starts from. It proves three things only:**

1. KeePassDX can normalise an ordinary entry into a backend-neutral record.
2. A schema and style pair can produce a generic, secret-safe view model from that record.
3. This coexists with the current template system, without changing storage or the real entry screen.

Everything else is out of scope (section 2.8). If the spike starts to grow a second schema engine, it has left its end condition.

## 2. Requirements

Basis: **Proposal** is the pasted proposal ("PDH": a `_schema` field names the entity type, JSON Schema says what the data is, a render-style says how it is shown). **Upstream** is what KeePassDX does today. **Owner** is a decision of the owner. Every status is "proposed".

### 2.0 Where upstream stands today

Facts read from upstream `develop` (read-only, 2026-10-05); the requirements below respect them.

- Templates exist: `Template`, `TemplateSection` and `TemplateAttribute` give sections, labels, a type (text, list, date, divider), `protected`, and options (`lines`, `link`, `items`, `format`, `default`). Templates are ordinary entries in a templates group, in the field format of the KeePass "Entry Template Manager". An entry points to its template with the custom field `_etm_template_uuid`.
- The path to the screen is `DatabaseInfo.getEntryInfoFrom` → `EntryInfo` → `TemplateAbstractView.setEntryInfo` → `TemplateView` → `TextFieldView` and its protected variants.
- `EntryInfo` already holds the **plain text of a protected value**. Protection is a flag of the view, not a property of the model.
- A field reference `{REF:...}` is resolved in the core library when the entry is read. It returns the **referenced value**, not the identity of the other entry.
- Not present: a schema in a declarative form, JSON text in a field, a backend-independent view model, validation, several entity types on one entry.
- Tests: one template test (`TemplateAttributeOptionTest`). Nothing tests the template engine, `EntryInfo` or the views.

### 2.1 Core invariants

These hold for the whole spike. A result that breaks one is a defect, never a change of the requirement.

| ID | What is required | Basis | Scope |
|---|---|---|:---:|
| VM-001 | An entry stays an ordinary KeePass entry. Every attribute is a visible standard or custom field. No hidden JSON blob holds the whole record. | Proposal | in |
| VM-002 | The spike never writes to the database. Entries are read, and the view model is built in memory. | Owner | in |
| VM-003 | An entry with neither `_schema` nor a template is shown exactly as today. | Owner | in |
| VM-031 | **Nothing is dropped.** An attribute that the style does not list is shown after the listed sections. A generic renderer must never hide a field silently. | Owner | in |
| VM-032 | **A schema without a style is still useful.** An entity with a schema and no style is shown with a default style made from the schema (title, then the properties in schema order). The style is optional presentation, never required metadata. | Owner | in |
| VM-041 | **The new view model never contains a protected value.** `EntryInfo` holds plain text today, and the spike does not change that. The boundary is the new `RenderedRecord`: a protected row holds `Protected` and no text, and no secret reaches its text, JSON or Markdown form, or its `toString`. | Proposal; Owner | in |
| VM-014 | **The screen never goes blank and never crashes** because of a schema or style. An unknown schema, a schema that fails to read, a recursive `$ref`, a malformed or very large JSON text: the entry is shown as it would be without a schema, and the problem is listed. | Owner | in |

### 2.2 Entity types and schema

| ID | What is required | Basis | Scope |
|---|---|---|:---:|
| VM-004 | `_schema` lists one or more entity types (`bank-account@0, online-account@0`). The types compose; no combined type is invented. | Proposal | in |
| VM-010 | Meaning is described in JSON Schema. The spike has no validation language of its own. | Proposal | in |
| VM-011 | What JSON Schema lacks is a small set of `x-pdh-*` keywords: `x-pdh-protected`, `x-pdh-link`, `x-pdh-json-text`, `x-pdh-level` (read only). | Proposal | in |
| VM-012 | **Validation uses a real JSON Schema library, or is left out of the first step. The spike does not write its own `required`, `anyOf` or `dependentRequired` engine.** Which keywords are checked is whatever the library supports; the keywords that matter to the view model (`x-pdh-*`, `$ref` to the shared types) are read by the spike. | Owner | in |
| VM-013 | A compound value stored as JSON text in one field (postal address, GeoJSON, JWK) is parsed into an object in the normalised record (`x-pdh-json-text`). An entry is never one JSON field. | Proposal | in |
| VM-015 | A record that fails its schema is still shown, and the failures are listed. | Owner | in |

### 2.3 Normalised record

| ID | What is required | Basis | Scope |
|---|---|---|:---:|
| VM-020 | The normalised record is `{id, schema[], properties{}, protected[]}`. It has no KDBX type. | Proposal | in |
| VM-021 | The normaliser takes the same input shape from a second source, an in-memory test source, so that backend independence is tested and not claimed. Other backends are out. | Proposal; Owner | in |
| VM-022 | A `{REF:...}` value is resolved by the existing core code before normalisation. The record holds the **resolved value**, as upstream returns it. | Upstream | in |
| VM-023 | A **link** is a different mechanism from a reference: a property marked `x-pdh-link` holds the identity (UUID) of another entry, and the view model shows `{kind: link, id, label}`. The spike proves link and reference **separately** (VX-008); it does not assume that reference resolution gives an identity. | Proposal | in |

### 2.4 Render-style

| ID | What is required | Basis | Scope |
|---|---|---|:---:|
| VM-030 | A style names the entity (`bank-account@0`), the title attribute, sections (label, rows) and per row: attribute, `copy`, `multiline`, `collapsed`. It holds presentation only and never redefines meaning. | Proposal | in |
| VM-033 | With several entity types on one entry, the sections follow the order of `_schema`. A property that occurs in more than one type is shown **once**, where its first style entry puts it. | Owner | in |

### 2.5 View model

| ID | What is required | Basis | Scope |
|---|---|---|:---:|
| VM-040 | The view model is a plain data tree: `RenderedRecord(title, sections)`, `RenderedSection(label, rows)`, `RenderedRow(attribute, label, value, copy, multiline)`, `RenderedValue = Text \| Protected \| Link`. The names are illustrative. It contains no Android class. | Proposal | in |
| VM-042 | Reveal and copy of a protected value use the existing path (`requestChangeFieldProtection`, `requestCopyField`, the gate for copying protected fields), not the view model. | Upstream; Owner | in |
| VM-043 | A test fails if a known secret string occurs anywhere in the serialised view model. It runs over every case. | Owner | in |
| VM-044 | **Edit mode.** The builder can make a second view model for editing. It lists the properties that have no value yet, because an input needs a row. Each row has the kind of input (text, multiline, date, secret) taken from the schema and the style, and a marker when the schema requires the property. | Owner | in |
| VM-045 | The edit screen of the spike changes an in-memory copy of the record only. Nothing is written back to any store. After every change the findings are shown again. | Owner | in |
| VM-046 | A secret input shows its text from the record layer, not from the view model, so VM-041 holds in the edit mode too. **This is Claude's choice, not yet confirmed by the owner;** the alternative is an edit view model that holds the value, which weakens VM-041. | Claude (to confirm) | in |

### 2.6 Relation to the existing templates

| ID | What is required | Basis | Scope |
|---|---|---|:---:|
| VM-050 | **Side by side, no replacement.** An entry with only `_schema` takes the new path. An entry with only `_etm_template_uuid` keeps the old path. The spike does not change `Template`, `TemplateEngine` or the `_etm_*` fields. | Owner | in |
| VM-051 | A table records, attribute by attribute, what templates already do (sections, labels, type, protected, `lines`, `link`, `items`, `format`) and what schema plus style would add. | Upstream | in |
| VM-052 | An entry with **both** is an explicit experiment (VX-009), not a rule decided in advance. | Owner | in |

### 2.7 Test page and wiring

| ID | What is required | Basis | Scope |
|---|---|---|:---:|
| VM-060 | A debug page ("ViewModelLab", in the same debug app, no launcher entry, like the MarkdownLab) shows, for one case, in this order: the rendered view, the rendered edit, and the technical blocks (the stored fields, the normalised record, the view model as text in both modes). | Owner | in |
| VM-061 | The real entry screen is **not changed** in the spike. | Owner | in |
| VM-062 | Schemas and styles are files (test resources) first. Packaging in the database comes later and is not part of the spike. | Owner | in |
| VM-063 | A new dependency (a JSON Schema library) needs the maintainers' approval upstream (CONTRIBUTING). In the spike it is allowed, and its licence, size and the lowest Android version it runs on are measured (VX-007). | CONTRIBUTING; Owner | in |

### 2.8 Out of scope

- Editing entries through the model, and writing `_schema` or any other field.
- Access, custodian and recovery rules; breach checks and other operations on the data.
- Other backends than KDBX and the in-memory test source.
- Rendering of passkey and OTP beyond the existing views.
- What `x-pdh-level` means (it is read, not used).
- Translation of schema labels.
- A pull request.

## 3. Experiments

The result of an experiment is an observation. The last column names what it informs.

| ID | What is tried | Informs |
|---|---|---|
| **VX-001** (the most important) | Express three templates of upstream (credit card, Wi-Fi, ID card, from `TemplateBuilder`) as schema plus style. What cannot be said? If they cannot be expressed cleanly, the idea is missing something. | VM-051 |
| VX-002 | Build the view model of the same entity from the memory source and from a KDBX entry. Identical? | VM-021 |
| VX-003 | A bank account that is also an online account, on one entry: the section order under the rule VM-033. | VM-033 |
| **VX-004** (pass or fail) | A hostile entry: an unknown `_schema`, a schema that cannot be read, a recursive `$ref`, a malformed JSON text, a huge JSON text, a protected property that the schema does not mark. Pass: the entry is shown, nothing crashes, the problem is listed, and no secret leaks. | VM-014, VM-015, VM-041 |
| VX-005 | The view model of a protected property in four forms (text, JSON, Markdown, `toString`). Does any form contain the secret? | VM-041, VM-043 |
| VX-006 | The time to build the view model for 1,000 entries, on the FP4 and on an emulator, with and without the validation. | VM-012 |
| **VX-007** (the library test, a checklist; result in section 6) | OptimumCode `json-schema-validator` against the **real** files: load the real `types.schema.json` and the entity schemas and register them explicitly; validate valid and invalid samples through `$ref`; run `anyOf`, `dependentRequired` and `if` / `else`; check that `pattern` behaves the same on Android; read the error object; check whether the failing schema location is enough to find the `x-pdh-level` next to it; run on API 19, 24, 28 and the current version; record the size added to the APK and the dependencies. | VM-012, VM-063 |
| VX-008 | A `{REF:...}` value and an `x-pdh-link` value, each on its own: what the record and the view model contain. | VM-022, VM-023 |
| VX-009 | An entry with both `_schema` and `_etm_template_uuid`: what each path shows, and what a person would expect. | VM-052 |

## 4. Decisions

Taken from the owner's review of the first draft, 2026-10-05.

| Question | Decision |
|---|---|
| Templates | side by side, no replacement (VM-050) |
| Where schemas and styles live | files in the test resources first, packaging in the database later (VM-062) |
| Read-only | yes (VM-002) |
| Validator | a real JSON Schema library if it runs on the Android versions in question, otherwise no validation in the first step; no validator of our own (VM-012) |
| Several entity types | the order of `_schema`; a repeated property is shown once, the first style entry wins (VM-033) |
| Schema and style files of the proposal | the real files are to be used, not made-up equivalents |
| Page name | `Requirements-Entry-View-Model` |
| Secrets in the edit mode | Claude's choice, to be confirmed: shown from the record layer (VM-046) |

## 5. The real schema and style files

Found at `D:\github.com\practical-digital-housekeeping\cprima-pdh\schemas`. The folder grows: on 2026-10-05 it held 3 entity types, a few hours later 12, and on 2026-10-06 (read again for this page) **19**. Counts below are from that last reading. It holds `types.schema.json` (16 value types), `catalogs/default.json` (the entity types, pinned to exact versions, `unknown_attributes: warn`), and per entity type one `.schema.json` and one `.render.json`: 19 and 19, 40 JSON files in all. Each file says it is licensed CC-BY-4.0.

**The 19 entity types** (all version 0): api-credential, bank-account, bank-card, contract, credit-card, device, device-account, fido2, hsm, identity-document, keypair, membership, online-account, openwrt-device, organization, person, sim-card, software-license, wifi-access-point. Together they define **53 unique property names**.

What the files use, counted by a text search:

| Used | How often |
|---|---|
| `$ref` to `types.schema.json`, `pattern` (15), `enum` (2), `format` (2), `required`, `type` | in the schemas |
| `allOf` (6) with `anyOf`, `dependentRequired`, `if` / `else` | bank-card, contract, credit-card, online-account, openwrt-device, wifi-access-point have rules; `anyOf`, `dependentRequired` and `if` / `else` occur once each |
| `x-pdh-protected` | 26 |
| `x-pdh-level` (`warn` or `error`, on a property or on a rule) | 9 |
| `x-pdh-entity` | 19 (one per schema) |
| `x-pdh-link` | 2 (`contract`, targets organization and person; `device-account`, target device) |
| `x-pdh-json-text` | 0 |
| render style: `sections`, `label`, `rows`, `attribute`, `copy`, `multiline`, `collapsed` | in the styles |

What this changes in the requirements:

- **`x-pdh-link` occurs twice, `x-pdh-json-text` nowhere.** A link has a real file behind it now (`contract` points to an organization or a person, `device-account` to a device; both with `allow_self: false`), so VM-023 can be tested against it. `x-pdh-json-text` comes from the proposal text only: VM-013 has no real file behind it, and `address` is a plain multi-line string. The real types cover VM-001 to VM-004, VM-012, VM-023, VM-030, VM-033 and VX-001 to VX-005.
- **The spike's copy is in sync** with the 19 entity types of 2026-10-06 (`cprima-fork/app/sharedTest/resources/viewmodel/schemas`, copied unchanged). A later change to the folder is not picked up by itself.
- **VM-012 is concrete now.** A library must handle `if` / `else`, `anyOf` and `dependentRequired` inside `allOf`. A rule can carry `x-pdh-level`, so a failure is a warning or an error: the view model needs a severity per finding.
- **The online-account schema stands for a passkey and a password rule** (a password or a passkey; a passkey has all four parts or none). That is a good case for VX-004.
- **A rule on a property can be an `x-pdh-level` of `warn`** (for example the address of an online account should start with `https`), so "fails its schema" (VM-015) is not one state.
- **Upstream's `Title`, `UserName`, `Password`, `URL` and `Notes` are property names of the schemas.** The names `Title` and `UserName` match the standard fields of KeePassDX, which helps the normaliser (VM-020).
- **Licence:** the files are CC-BY-4.0. Whether they may be copied into this repository as test data, and what the attribution must say, is not checked.

The same repository also holds an implementation of the pipeline (its commits describe "the records layer": normalisation from memory, KDBX and sops, a linter, protected values never leaving the render, "nothing is dropped", attributes the style does not name last in "Other"). It uses the Python library `jsonschema`. I have not read that code; it is the reference for VM-031 and VM-041, not part of this spike.

## 6. The JSON Schema library

**Chosen for the spike: OptimumCode `json-schema-validator` 0.3.1** (Kotlin, MIT, on `kotlinx.serialization` `JsonElement`). Version 0.5.5 was the first candidate and does not build here. The fallback `networknt/json-schema-validator` (Java, Jackson) was not tried; per the review of this page it supports Draft 2020-12 and registering schema resources, which I have not checked.

**Result of VX-007 so far (measured on the desktop JVM and on one emulator, Android 9):**

| Finding | What happened |
|---|---|
| **0.5.5 is built with Kotlin 2.3** | upstream compiles with Kotlin 2.0.0, which cannot read that metadata (`Module was compiled with an incompatible version of Kotlin`). Version 0.3.1 depends on Kotlin 2.0.21 and builds. |
| **The library brings `uri-kmp`, minSdk 21** | the app declares minSdk 19, and the manifest merger refuses it. For the spike the library is forced in with `tools:overrideLibrary` in a debug and a test manifest. A real gate would be API 21 or higher; Android 4.4 was not run. |
| **A relative `$ref` is not normalised** | `../types.schema.json` resolves to `https://pdh.invalid/schemas/entities/../types.schema.json`, and the library does not remove the `..`. Registering the types file under that unresolved address works. A real project would register under the normalised `$id` if a newer version fixes it; not checked. |
| **No failing keyword on an error** | 0.3.1 gives the schema path and the object path, not the keyword. The keyword is the last part of the schema path. |
| **`x-pdh-level` outside the validator** | works as planned: the failing subschema is found by the schema path in the original file, and its `x-pdh-level` is read. A test shows a warning and an error for the same entry. |
| **All 19 real schemas** | compile and validate; an empty record of each type breaks its rules, and every one renders in the edit mode with findings. A test runs over all of them. |
| **Keywords** | `$ref`, `pattern`, `format`, `enum`, `required`, `allOf` with `anyOf`, `dependentRequired` and `if` / `else` ran without failure. |

**Not measured:** Android 4.4, 7.0 and 13 (only Android 9 on an emulator), the size added to the APK, the time for a larger set of entries, the library 0.3.1 on a phone.

**Two integration points.**

- **Several documents.** The real schemas refer to `../types.schema.json`. The spike registers the types file explicitly and the `$ref` between the documents resolves (see the table).
- **`x-pdh-level`.** The validator does not need to understand it. The spike takes the schema path that the validator reports for a failure, looks the failing subschema up in the original schema file, and reads the `x-pdh-level` there. The severity stays outside the validator.

## 7. Still open

- **A real file for `x-pdh-json-text`**, if VM-013 stays in scope.
- **The licence question** above.
- **The rest of VX-007:** Android 4.4, 7.0 and 13, the added size and the time for many entries.
- **VM-046:** the owner's decision on secrets in the edit mode.
- **A real file for `x-pdh-json-text`**, if VM-013 stays in scope.
- **The licence question** above.

## Related

[Requirements-Notes-Markdown](Requirements-Notes-Markdown), [Research-Markdown-minSdk](Research-Markdown-minSdk), [Test-Strategy](Test-Strategy).
