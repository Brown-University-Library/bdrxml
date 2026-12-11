# Keeping bdrxml from contacting loc.gov

**Finding.** Importing `bdrxml.mods` is enough to trigger a Library of Congress (LOC) schema lookup. In a fresh Python process, the XML resolver received the MODS 3.4 URL seven times before the application created a record. With an empty catalog and the installed lxml build, the import failed on the first lookup. Importing METS or FOXML reaches the same code.

MODS 3.7 and 3.8 already validate from package files when an application calls `record.is_valid()`. The same record takes a different route through `record.schema_valid()` or when opened with `validate=True`. Both ask for the LOC URL. **The first change should be to make neuxml read local resources during both class creation and validation.** Editing only bdrxml’s validation methods would leave both gaps.

These are observations of requests to resolve URLs. A resolver can return a local file, refuse the request, or pass it to another loader. lxml’s XML parser normally disables network reads. An actual web call needs a loader and settings that permit it. The checks below did not establish that a request reached LOC. Removing LOC URLs from the XML that bdrxml writes is unnecessary. [lxml parser options](https://lxml.de/parsing.html#parser-options)

## Where a lookup can start

| Operation | What happens today |
| --- | --- |
| **First import of MODS, METS, or FOXML** | `mets` imports `mods`, and `foxml` imports `mets`. In neuxml, `XmlObjectType` reads the MODS 3.4 schema to turn each class’s `SchemaField` declarations into ordinary fields with choices. Six neuxml classes do this. bdrxml’s own `RelatedItem.type` accounts for the seventh read. This reads the schema document for its type definitions. Compiling it for validation is a separate operation. |
| **Validate a MODS 3.7 or 3.8 record** | `Mods.validation_errors()` and `is_valid()` open the matching bundled XSD. Both versions import local `xml.xsd` and `xlink.xsd`. The class selects the version, so a record loaded as `Mods` still uses 3.8 even if its XML declares an older version. Reading `xmlschema`, calling `schema_valid()`, or asking for `schema_validation_errors()` instead uses neuxml’s `loadSchema(XSD_SCHEMA)`, which receives the 3.7 or 3.8 LOC URL. |
| **Validate another MODS class or a child element** | The re-exported `MODS` and `MODSv34`, `BaseMods`, and many child classes inherit the 3.4 URL. Even `TitleInfo().is_valid()` asks for it because neuxml evaluates `self.xmlschema` before `self.schema_validate`. Compiling neuxml’s 3.4 XSD can then request two more LOC resources, `mods/xml.xsd` and `standards/xlink/xlink.xsd`. Its bundled generic `mods.xsd` has the same two imports. |
| **Validate METS** | `BDRMets` inherits neuxml’s validation methods. `is_valid()`, `validation_errors()`, direct schema access, and validation while reading all lead to the unversioned LOC `mets.xsd`. Neither bdrxml’s schema directory nor neuxml’s shipped catalog supplies it. Creating METS only writes the METS and legacy MODS 3.3 schema hints. Validating an embedded `mets_record.mods` separately follows the MODS rules above. |
| **Open XML with validation enabled** | Both `load_xmlobject_from_string` and `load_xmlobject_from_file` obtain the class schema **before** reading the document. neuxml uses an existing class `_xmlschema` or calls `loadSchema(xmlclass.XSD_SCHEMA)`. A resolver supplied to the loader is added to the document parser after that step. For classes without an XSD, `validate=True` requests DTD validation, which can look up an external DTD named by the input. |
| **Give a loader a URL or a schema with external dependencies** | `foxml` exposes the neuxml file and string loaders. `mods.xmlmap` explicitly exposes `parseUri`, `parseString`, `loadSchema`, and the loaders. A URL passed as a filename or schema source can itself be the LOC address. A local document or schema can also refer to another resource. Relative references use the document’s base URI. Parser settings and caller-supplied resolvers affect external DTD and entity handling. The public `get_schema_validation_errors(schema_name, lxml_node)` opens a filesystem path, then compiles its contents. Its argument currently allows files outside the bundled schema set, so their imports matter too. |
| **Run a stylesheet** | Every neuxml `XmlObject` exposes `xsl_transform()`, and `xmlmap.load_xslt()` compiles stylesheets. The stylesheet filename, its imports or includes, and a `document()` read while it runs are distinct opportunities to contact LOC. The method also accepts an already compiled transform with its own settings. No bdrxml factory runs a stylesheet or expands XInclude automatically. A caller who explicitly expands XInclude on a returned lxml tree starts a separate read. [lxml’s resolver and XSLT documentation](https://lxml.de/resolvers.html) |

The implementation paths are in [MODS](bdrxml/mods.py), [METS](bdrxml/mets.py), [FOXML](bdrxml/foxml.py), and the installed neuxml modules `xmlmap/core.py`, `xmlmap/mods.py`, and `xmlmap/fields.py`. The documented usage example imports the neuxml string loader directly, so compatibility with that calling pattern matters. [bdrxml usage](README.md#usage)

Two details matter for applications that extend bdrxml. Defining another subclass with a new `SchemaField` can repeat the class-creation lookup after import. Also, bdrxml’s validation helper calls `etree.parse` without specifying a parser. An application that replaces lxml’s default parser can therefore change how even a bundled schema’s imports are resolved.

### Other formats and dependencies

| Format or operation | What the review found |
| --- | --- |
| **Darwin Core** | `SimpleDarwinRecordSet.is_valid()` and `validation_errors()` start with a local XSD, but its imports lead to Dublin Core and W3C URLs. The inherited schema methods and validating loaders start with a TDWG URL. None of these fixed addresses is LOC. They are still external dependencies, and loading from other sites allows subsequent references or redirects. The single `SimpleDarwinRecord` has no class XSD. [Darwin Core code](bdrxml/darwincore.py) |
| **FOXML, Dublin Core, RELS, and RDF** | `foxml.make()` parses a built-in string. `Fox` and the RELS classes have no class XSD. `Fox.dc` is a neuxml `DublinCore` object whose inherited validator opens the OAI-DC schema. That schema imports Simple DC, which imports the W3C XML schema. Separately, first access to `fox.dc.dcmi_types_graph` or `dcmi_types` asks RDFLib to read a vocabulary from Dublin Core. This uses Python’s URL loader, outside the XML catalog. Its configured destination is Dublin Core. `rdfns` itself builds two RDFLib namespaces from local lists. [FOXML](bdrxml/foxml.py) · [RELS](bdrxml/rels.py) · [RDF namespaces](bdrxml/rdfns.py) |
| **IR metadata and rights** | Their factories write a namespace and schema-location pair as XML metadata. Their root classes also use that two-part string as `XSD_SCHEMA`. Inherited validation hands the entire pair to the loader as one address and can fail before validation. Neither pair names LOC. Rights conversion, indexing, and ordinary IR field edits operate on local data. [IR metadata](bdrxml/irMetadata.py) · [Rights](bdrxml/rights.py) |
| **Creating, editing, reading, and serializing metadata** | After imports finish, ordinary field operations, `make_mods()`, `add_topic()`, and serialization to bytes manipulate XML and strings. Namespace names, schema hints, authority and value URIs, METS file links, FOXML content references, and RDF resource identifiers can all contain LOC URLs without opening them. Unvalidated loading of a local METS document retained its hints without requesting a schema. Another application can choose to follow those hints after receiving the XML. |
| **Maintenance and installation** | neuxml’s optional `catalog.refresh_catalog()` explicitly downloads schemas, including LOC resources, via `requests`. No bdrxml runtime path calls it. PLY handles XPath syntax locally. Installing dependencies with uv is a separate operation. uv’s offline mode governs uv, while the XML and RDF loaders run inside the Python process. |

## What was checked

The review covered all nine package Python files, all eleven bundled XSDs, the tests, the build configuration, and the relevant installed dependency code at bdrxml revision `6dbacb7`. The environment used Python 3.12.16, neuxml 1.0.0, lxml 6.1.3 with libxml2 2.14.6, RDFLib 7.6.0, and PLY 3.11. This lxml build reported catalog support and no built-in HTTP or FTP support. Other builds can differ. [lxml parser options and build features](https://lxml.de/parsing.html#parsers)

- **Catalog behavior.** In separate Python processes, the MODS import succeeded with the catalog variable initially unset and with neuxml’s catalog selected. neuxml adds its own catalog to `XML_CATALOG_FILES` on import, so unsetting the variable alone does not test independence. Starting with a different, valid empty catalog failed on MODS 3.4. neuxml joins a pre-existing value and its own path with a colon. Its catalog lists exact HTTP identifiers for 3.4, generic MODS, XML, and XLink. It has no mappings for MODS 3.7, 3.8, or METS.
- **Calls observed before any external fetch.** A temporary recording resolver supplied neuxml’s packaged 3.4 file so imports could finish. With remote identifiers then refused and neuxml’s schema cache cleared between checks, MODS 3.7 and 3.8 passed `is_valid()` using local files. Their direct schema methods and validating loaders requested LOC. METS and the MODS 3.4 child and root examples also requested LOC. A separate interception of `Graph.parse` confirmed the vocabulary read on `fox.dc.dcmi_types`. A warm schema cache can hide first-use lookups.
- **Darwin Core.** With an empty catalog, ordinary compilation completed with warnings about unresolved imports. The recording resolver stopped at the first Dublin Core URL. In a temporary copy, changing the four absolute import locations in [tdwg_dwcterms.xsd](bdrxml/schemas/tdwg_dwcterms.xsd) and [dcterms.xsd](bdrxml/schemas/dcterms.xsd) to their bundled filenames let the schema compile with eight local files and no warnings. It accepted the repository’s valid example and rejected the invalid one. The bundled `xml.xsd` also declares a relative `XMLSchema.dtd`. These successful checks did not require DTD loading.
- **Existing checks.** All 68 tests passed using `uv run --offline --no-sync ./run_tests.py` in the installed environment with the catalog variable initially unset. The existing wheel and source archive each contained all eleven XSDs with contents matching the checkout. CI runs tests against an installed wheel, but its current checks do not record external resolution attempts. These results establish a baseline on this build. [Test runner](run_tests.py) · [CI workflow](.github/workflows/tests.yml)

To reproduce the first import-time lookup on this revision, run the following from the repository root with its dependencies already installed. It starts a fresh interpreter, intercepts neuxml’s schema-document read before lxml receives it, and prints the requested identifier. The expected ending is `mods-3-4.xsd`. This checks what MODS asks to read independently of any catalog on the machine.

```sh
uv run --offline --no-sync python - <<'PY'
from unittest.mock import patch
from neuxml.xmlmap import core

with patch.object(core, 'load_xmlobject_from_file', side_effect=RuntimeError('read intercepted')) as read:
    try:
        from bdrxml import mods
    except RuntimeError:
        if read.call_args is None:
            raise
        print(read.call_args.args[0])
PY
```

## Implementation plan

1. **Give neuxml a local schema source before MODS classes are defined.** Use neuxml’s packaged MODS 3.4 resource for its six class definitions and bdrxml’s `RelatedItem`. Make both the metaclass’s schema-document reader and `loadSchema` use the same resource selection. Prefer a change in neuxml that works when applications import it first. If needed, ship a pinned compatible neuxml release containing the change. Replacing a function only in `bdrxml.mods` would miss previously imported aliases and work neuxml does before bdrxml gains control. Preserve field types and choices, public imports, canonical schema constants, and serialized XML.
2. **Finish the set of local resources.** Keep distinct entries for MODS 3.4, 3.7, 3.8, and the generic schema if supported by the public loader. Resolve both LOC imports in the legacy schemas. Select and record a compatible METS version for the unversioned URL, then include every file it imports. Apply the four tested Darwin Core edits. For FOXML’s Dublin Core object, use packaged OAI-DC, Simple DC, and XML resources and a local vocabulary for RDFLib. For IR and rights, keep the emitted pair intact and identify the correct single local validation schema, or return a documented local error until one is available. Preserve existing notices and record resource versions. A MODS 3.3 hint or the exported 3.5 URL constant alone does not require new validation support.
3. **Use the same version on every validation path.** Route `is_valid()`, `validation_errors()`, `xmlschema`, `schema_valid()`, `schema_validation_errors()`, and both `validate=True` loaders through the appropriate local schema. Keep the public Darwin Core helper import working. Preserve valid/invalid results, error details, and the existing behavior for classes that skip schema validation. Check the skip flag before loading a schema. If caching compiled schemas, keep errors associated with the right validation call and exercise repeated and concurrent use.
4. **Enforce local reading wherever bdrxml delegates.** For package resources, map known identifiers to exact installed files, resolve relative imports against their containing file, and raise a clear error for missing or unknown resources before the default loader can take over. Apply this to the initial document and every subsequent read. Use explicit no-network parsers and disable external DTD/entity loading for ordinary XML. Preserve local DTD validation only where supported. Cover file and string loaders, `parseUri`, `parseString`, schema helpers, and the aliases exposed by bdrxml. For XSLT, restrict both stylesheet loading and reads and writes while it runs. Accept local files or bytes and define how existing callers migrate from URL inputs, custom resolvers, or compiled stylesheets that bdrxml cannot control. [lxml’s document loading and XSLT controls](https://lxml.de/resolvers.html)
5. **State what applications can rely on.** The simplest rule is that bdrxml’s own operations and every dependency action they initiate use local resources. This also prevents a different host from redirecting a read to LOC. It changes behavior for callers who deliberately use a remote file, vocabulary, or transform. Inventory those callers before release and provide local equivalents. Cover the public `mods.xmlmap` and FOXML loader aliases and the README’s direct-neuxml pattern with the same implementation or a documented migration. A caller’s later use of a raw lxml tree, an RDFLib graph, an independently imported library, or arbitrary Python callbacks is outside bdrxml’s control. An application requiring a process-wide guarantee must also restrict that process’s network access.
6. **Make catalog independence a release check.** Run fresh subprocesses with no usable catalog and with a pre-existing unrelated catalog. Test both import orders, each module by itself, and missing package resources. Start each first-use validation test without a populated schema cache. Record every requested resource and its local destination. Fail on an unexpected identifier, fallback, or unresolved-import warning, even when validation returns success. Run the installed-package checks with outbound networking denied and observe DNS and connection attempts from Python and native libraries. A Python socket patch alone misses native calls. Install dependencies before isolating the test process.

**Acceptance.** Imports, record creation, edits, and round trips must work without a catalog. Valid and invalid examples must give the expected result through each supported validation route, including nested MODS, METS, Darwin Core, and FOXML Dublin Core. Exercise a schema-less class with a DTD, local and unknown schema sources, stylesheet imports and runtime reads, and the RDF vocabulary. Known identifiers must resolve to the expected package files. Unsupported requests must fail locally before DNS or a connection attempt. Verify unchanged serialized hints and field choices. Run against the installed wheel and an installation built from the source archive outside the checkout, across the CI Python versions and representative lxml builds. Retire the catalog requirement for bdrxml after these checks pass.

## Original prompt

```text
Goal: Evaluate all aspects of the bdrxml code to assess what would need to be changed to ensure that all calls to bdrxml code and functions and internal libraries will avoid external calls to loc.gov

Context:

- web-calls to loc.gov most often happen -- I think -- when validating schemas -- but there are likely other situations that trigger such calls.

- we've set up xmlcatalog to avoid such calls -- but it's difficult to thoroughly validate it's in use -- and it can make some "uv" lxml installs trickier.

Tasks:

- Save the output of this evaluation to "bdrxml/REPORT_ensure_internal_calls.md".

- List the situations that could trigger calls to "loc.gov".

- Make a plan to, in the future, ensure all calls to all bdrxml code will not trigger web-calls to "loc.gov"

- Add this prompt to the report.
```
