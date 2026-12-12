# Use local schemas in bdrxml

**Version 2 · December 11, 2026 · Prepared by Codex · Reviewed against bdrxml 2.0.0 at `06fe915`**

**Goal.** Reduce Library of Congress (LOC) schema lookups by changing how bdrxml uses the installed neuxml package. Leave neuxml unchanged. The work requires no fork, new neuxml release, or runtime replacement of neuxml functions.

## Target objectives

1. **Use neuxml’s existing support for local file paths** wherever bdrxml selects the schema for a record.
2. **Bundle missing schemas and fix their internal references** so validation can read each schema and its dependencies locally.
3. **Remove bdrxml’s seventh MODS 3.4 lookup during import** by reusing the field neuxml has already defined.

After completing and measuring these three changes, [review the six remaining lookups](#later-review-of-the-six-remaining-lookups). Defer the decision about maintaining MODS Python classes in bdrxml until that review. The first three objectives can be completed while imports still depend on an XML catalog.

This plan builds on the [review of LOC lookups](REPORT_ensure_internal_calls.md). File names are relative to the repository root.

## What changed since the original plan

The [current package](pyproject.toml) requires Python 3.12.16 or newer. The lockfile selects neuxml 1.0.0 and lxml 6.1.3. Drop the proposal to copy a schema from eulxml and replace its loader functions at runtime. neuxml already ships MODS 3.4. A change installed by bdrxml comes too late if an application imports `neuxml.xmlmap.mods` first. Replacing the file loader alone also misses schema compilation.

| When the application acts | What the current code does |
| --- | --- |
| Imports [MODS](bdrxml/mods.py), directly or through METS or FOXML | neuxml reads the 3.4 schema to determine field types and choices for six classes. bdrxml’s `RelatedItem.type` causes a seventh read. Reading these definitions does not compile the schema. |
| Calls `is_valid()` or `validation_errors()` on `Mods` or `Mods37` | bdrxml opens its bundled 3.8 or 3.7 schema. The class selects the version, even if the XML names an older one. |
| Reads `xmlschema`, calls `schema_valid()`, or loads XML with `validate=True` | neuxml can pass the class’s schema URL to `loadSchema()`. It selects the schema before it adds a caller’s resolver to the document parser. A resolver is the code that decides where to read a requested file. |
| Calls `schema_validation_errors()` | neuxml accesses the schema and returns its error log. This can load the schema. It does not perform a new validation. |
| Validates [METS](bdrxml/mets.py) or [Darwin Core](bdrxml/darwincore.py) | `BDRMets` already inherits validation against an unversioned LOC address. Darwin Core’s record set starts locally in `validation_errors()`, but four imports still name external files. Inherited methods can also start at the remote address. |

### What the temporary checks showed

All 68 existing tests passed with `XML_CATALOG_FILES` initially unset. neuxml adds its own catalog during import. Starting instead with an unrelated empty catalog caused fresh imports of `bdrxml.mods`, `bdrxml.mets`, `bdrxml.foxml`, and `neuxml.xmlmap.mods` to fail on MODS 3.4. A request to resolve a URL may be satisfied locally. Counting these lookups does not tell us how many web requests reached LOC.

In a temporary copy of bdrxml, changes to MODS 3.7, MODS 3.8, Darwin Core, and `RelatedItem` passed all 68 tests with neuxml’s bundled catalog available. MODS 3.4 lookups during import dropped from seven to six. After import, the tests and extra validation checks for those record types showed no remote schema lookups. The empty-catalog import still failed. METS schema validation remains untested.

## Objective 1 — Use local file paths for validation

Start with [`Mods` and `Mods37`](bdrxml/mods.py) and [`SimpleDarwinRecordSet`](bdrxml/darwincore.py). Apply the same approach to `BDRMets` once its schema is bundled. The XML class selects the schema. Passing a resolver to the file or string loader comes too late to affect that selection.

1. Use the local file path in `XSD_SCHEMA` where callers do not rely on the existing URL. Keep the URL written to the XML separate from the file used for validation.
2. Preserve the public MODS URLs. In the temporary check, changing `XSD_SCHEMA` directly caused two [existing tests](test/mods_test.py) to fail. Instead, compile the matching local file with `xmlmap.loadSchema(local_path)` and provide it on each bdrxml class through `xmlschema` and `_xmlschema`. The first serves record methods. The second is a private neuxml attribute used by both loaders with `validate=True`. Isolate that dependency in bdrxml and test it when neuxml changes. Set the schema separately on `Mods37` so it cannot inherit 3.8.
3. Move shared validation code to `bdrxml/schema_resolver.py`. Keep `bdrxml.darwincore.get_schema_validation_errors(schema_name, lxml_node)` working with its current arguments, empty success list, and detailed error log. Have MODS and Darwin Core use the shared code directly.

**Completion check.** After import, the record methods and both validating loaders use the matching local file. Valid and invalid examples give the expected results, and serialized schema locations stay unchanged.

## Objective 2 — Bundle missing schemas and fix their internal references

Keep the files bdrxml supplies in `bdrxml/schemas/`. Reuse installed resources where practical. Record the source and version of each added file and retain its notices. Make any changes to schema contents in bdrxml’s own copies.

| Resource | Action |
| --- | --- |
| MODS 3.4 and generic `mods.xsd` | For validation that bdrxml controls, use neuxml’s separate packaged files and resolve their XML and XLink imports locally. The six reads that neuxml initiates during import are a separate question for the later review. |
| MODS 3.7 and 3.8 | Keep bdrxml’s existing files and relative imports. Preserve `make_mods()` as 3.8 and `make_mods(schema_version='3.7')` as 3.7. Keep rejecting unsupported versions. |
| Darwin Core | In `tdwg_dwcterms.xsd`, change the three absolute import locations to `dcterms.xsd`, `dc.xsd`, and `xml.xsd`. In `dcterms.xsd`, change the XML import to `xml.xsd`. Mapping URLs alone produced duplicate-import warnings in a local check. The four edits compiled eight local files without warnings and preserved both sample results. |
| METS | Choose and record a specific METS release compatible with representative records before mapping the unversioned identifier. Bundle its dependencies and retain source notices. Test valid and invalid METS separately from its embedded `mets_record.mods`. Neither installed package currently supplies `mets.xsd`. |
| FOXML’s `fox.dc` | Use neuxml’s `oai_dc.xsd`, `simpledc20021212.xsd`, and `xml.xsd`. Map the exact Simple DC identifier in the importing file. Its spelling differs from the catalog entry. |
| IR and rights | Each class currently passes a namespace and a location together as one schema address. Keep the emitted pair. For explicit validation, use a verified single local schema or report locally that validation is unavailable. Never silently pass an unchecked record. |

When bdrxml compiles an XSD itself, use an explicit parser with `no_network=True`, `load_dtd=False`, and `resolve_entities=False`. The bundled `xml.xsd` names `XMLSchema.dtd`, but the local checks did not need to read it. Resolve relative imports and includes from the containing file. Stop on missing or unknown dependencies and distinguish a missing schema from invalid XML.

Keep public imports, field names, namespaces, public MODS URL constants, and serialized `xsi:schemaLocation` values unchanged. Writing a URL into XML does not open it. Do not add automatic validation to factories, follow hints to select a version, or introduce a validator for a class without one.

**Completion check.** Each supported schema and every file it imports or includes are available after installation. They compile locally without unresolved imports or conflicting locations. Test a missing top-level file and a missing dependency in temporary copies. Both should give clear local errors.

## Objective 3 — Remove bdrxml’s seventh MODS 3.4 lookup

In [`bdrxml/mods.py`](bdrxml/mods.py), reuse the `type` field that neuxml already defined for `RelatedItem`. The temporary check used `class RelatedItem(NeuXmlRelatedItem, BaseMods)` and removed the duplicate `SchemaField` declaration. Preserve bdrxml’s `label` field and the fields inherited from `BaseMods`.

**Completion check.** In one fresh process, import `neuxml.xmlmap.mods` and then `bdrxml.mods`. The second import should add zero MODS 3.4 lookups. In another fresh process, import `bdrxml.mods` first. With neuxml 1.0.0 and its catalog working, expect six lookups instead of seven. Repeat through METS and FOXML. Verify that `RelatedItem.type` retains the same choices and that related items survive serialization and reloading.

## Checks for the three objectives

Add a `unittest` module under `test/` and register it in [run_tests.py](run_tests.py). Start new interpreters for import checks because the runner imports other modules before executing tests. Set the catalog environment before startup. Record each identifier requested and the file opened. Measure import and validation separately so the six remaining lookups cannot hide new requests during validation.

- Run the validation checks with an empty schema cache on first use. Test the [README example](README.md#usage) and repeat it with the loader imported from `neuxml.xmlmap` before importing bdrxml.
- Pass [`MODS_38_XML`](test/mods_test.py) through both `Mods` and `Mods37`. It must pass as 3.8 and fail as 3.7. A simple title without a version passed both schemas in the local check. Alternate the classes in one process to catch incorrect reuse.
- For each supported record type, check good and bad XML through `is_valid()` and `validation_errors()`. Then call `schema_valid()` and inspect `schema_validation_errors()`. Test both `load_xmlobject_from_file()` and `load_xmlobject_from_string()` with `validate=True`. A record that fails the schema should raise `XMLSyntaxError` during loading.
- Check that ordinary loading preserves older hints, skipped validation stays skipped, and simultaneous validations keep their errors separate. Record any additional requests from neuxml’s re-exported `MODS`, `MODSv34`, and child classes separately for the later review.

## Release checks

Follow the README’s [local installation](README.md#local-installation) and [tests and packaging](README.md#tests-and-packaging) instructions to install the locked dependencies, run the test suite, and build both package formats. Verify every required resource in the wheel and source archive. Install each in a separate environment outside the checkout and run the same checks on the [CI Python versions](.github/workflows/tests.yml). Type-check changed Python with the project’s settings.

Install dependencies before isolating the test processes. Deny outbound connections and watch for attempted DNS lookups and connections from Python and native libraries. Include a build with network support where available. A passing test suite, uv’s `--offline` option, or a Python socket patch alone cannot establish that no connection was attempted.

Report the number of schema lookups during import, validation results, and any network attempts separately. Keep the catalog requirement documented for workflows that still need it.

## Later review of the six remaining lookups

Once the three objectives pass, decide whether the six MODS 3.4 lookups inside `neuxml.xmlmap.mods` justify maintaining MODS Python classes in bdrxml. No copying of those classes is planned at this stage.

1. Repeat the import checks with neuxml’s bundled catalog, with an unrelated catalog, and without usable catalog mappings. Record local file reads, actual network attempts, and import failures separately. Check how often the remaining catalog dependency affects applications.
2. Weigh those results against the maintenance cost. A separate temporary experiment used a local copy of neuxml’s roughly 438 lines of MODS Python code. All 68 tests passed with an empty catalog and no observed remote schema lookups. Those classes map Python attributes to XML elements and attributes. They are separate from the XSD files in objective 2. Maintaining them would require reviewing future changes to neuxml’s mappings and checking compatibility with downstream code.
3. Record the decision to keep using neuxml’s mappings or propose a separate change to maintain local mappings. Revisit catalog independence only after the affected workflows pass without catalog assistance.

The [earlier report](REPORT_ensure_internal_calls.md) also covers caller-supplied URLs, direct `loadSchema()` calls, external DTDs, stylesheets, and RDF vocabulary reads. Those remain separate follow-up topics. Completing the three objectives alone does not guarantee that every operation stays offline.
