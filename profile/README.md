# RISE – Research Infrastructure for the Study of Eurasia

> **Project status: retired.** The [RISE & SHINE project](https://www.mpiwg-berlin.mpg.de/research/projects/rise-and-shine-research-infrastructure-study-eurasia) at the Max Planck Institute for the History of Science (MPIWG) has ended. The repositories in this organization are kept for reference and are no longer maintained: issues and pull requests will not be answered. The hosted RISE services at `rise.mpiwg-berlin.mpg.de` may no longer be available.

> **Security:** the RISE applications ([rise_middleware](https://github.com/RISE-MPIWG/rise_middleware) and [rise_rp](https://github.com/RISE-MPIWG/rise_rp)) run on end-of-life versions of Rails and Ruby with known, unpatched vulnerabilities. Read the security notes in those repositories before reusing the code.

RISE was a digital research infrastructure developed by the
[Max Planck Institute for the History of Science](https://www.mpiwg-berlin.mpg.de/).
It securely linked third-party research tools with textual collections, both
licensed and open-access, through a standard API called **[SHINE](#the-shine-api)**.

[Project page](https://www.mpiwg-berlin.mpg.de/research/projects/rise-and-shine-research-infrastructure-study-eurasia) ·
[SHINE API](#the-shine-api)

## The SHINE API

SHINE is the lasting research output of RISE: a lightweight REST API standard for exchanging texts between the institutions that hold them and the research tools that analyse them. A text repository that exposes its material through SHINE can be browsed and imported by any tool compatible with the SHINE API format.

**Data model.** SHINE describes texts as a four-level hierarchy, with every object identified by a `uuid`, returned as JSON, and able to carry its own metadata:

<p align="center"><img src="https://raw.githubusercontent.com/RISE-MPIWG/.github/main/profile/shine-data-model.svg" alt="SHINE data model: Collection, Resource, Section (sections can nest through parentUuid), Content unit" width="760"></p>

- **Collection**: a set of resources offered by a provider, such as a database or a corpus
- **Resource**: a single work, such as a book or a gazetteer, with optional metadata (author, language, …)
- **Section**: a part of a resource, such as a chapter; sections can nest through `parentUuid`
- **Content unit**: the text itself, such as a paragraph or a page

**Metadata at every level.** Any object in the hierarchy (collection, resource, section or content unit) can carry metadata as a JSON object, organised in namespaces:

- `dublincore`: descriptive metadata using the Dublin Core elements: `title`, `creator`, `contributors`, `date`, `description`, `language`, `subject`, `publisher`, `rights`, `source`, `relation`, `coverage`, `format`, `identifier` and `type`
- `shine`: SHINE's own fields, which say what each level of the hierarchy represents for this text: `resource_type`, `section_type` and `content_unit_type`
- `extra`: anything else a provider wants to expose

For example, at the resource level:

```json
{
  "dublincore": { "title": "The Odyssey", "creator": "Homer", "date": "1932" },
  "shine": { "resource_type": "book", "section_type": "page", "content_unit_type": "line" },
  "extra": { "anything": "extra" }
}
```

Metadata is **inherited and overridden** down the hierarchy. Asking for an object's metadata (`GET /api/{collections|resources|sections|content_units}/{uuid}/metadata`) returns what it inherits from its ancestors, with its own metadata merged on top. A language set on a collection therefore applies to every text in it, while a resource, section or content unit can override it with its own value. In the RISE implementation the merge happens at the namespace level, so a namespace set at a lower level replaces the inherited one as a whole.

**Making SHINE metadata JSON-LD compatible.** SHINE metadata was meant to be usable as linked data, but RISE never implemented this. Because the metadata is plain JSON with predictable field names, a provider or tool can turn it into JSON-LD by adding a JSON-LD 1.1 `@context`, without changing the metadata itself:

- declare `dublincore` and `shine` as `@nest`, so they act as grouping keys only
- map each Dublin Core field to its [DCMI term](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/) (`creator` to `dcterms:creator`, and so on)
- map the SHINE fields to a SHINE vocabulary
- give the object an `@id`, such as its API URL

Fields the context doesn't map, such as everything under `extra`, are ignored by JSON-LD processors.

<details>
<summary>Example: the resource above as JSON-LD</summary>

```json
{
  "@context": {
    "@version": 1.1,
    "dcterms": "http://purl.org/dc/terms/",
    "shinev": "https://github.com/RISE-MPIWG/.github/blob/main/profile/README.md#",
    "dublincore": "@nest",
    "shine": "@nest",
    "title": "dcterms:title",
    "creator": "dcterms:creator",
    "date": "dcterms:date",
    "description": "dcterms:description",
    "language": "dcterms:language",
    "subject": "dcterms:subject",
    "publisher": "dcterms:publisher",
    "rights": "dcterms:rights",
    "source": "dcterms:source",
    "relation": "dcterms:relation",
    "coverage": "dcterms:coverage",
    "format": "dcterms:format",
    "identifier": "dcterms:identifier",
    "type": "dcterms:type",
    "contributors": {"@id": "dcterms:contributor", "@container": "@set"},
    "resource_type": "shinev:resourceType",
    "section_type": "shinev:sectionType",
    "content_unit_type": "shinev:contentUnitType"
  },
  "@id": "https://provider.example.org/api/resources/1cdfc71d-cd0b-49c0-96a4-147d82bf05da",
  "dublincore": {"title": "The Odyssey", "creator": "Homer", "date": "1932"},
  "shine": {"resource_type": "book", "section_type": "page", "content_unit_type": "line"},
  "extra": {"anything": "extra"}
}
```

A JSON-LD processor reads this as standard Dublin Core statements about the resource, for example `<…/resources/1cdfc71d…> dcterms:creator "Homer"`, plus `resourceType`, `sectionType` and `contentUnitType` statements in the SHINE vocabulary. The SHINE terms use this README as their vocabulary address (`https://github.com/RISE-MPIWG/.github/blob/main/profile/README.md#`), so anyone who looks up a SHINE term lands on its definition here.

</details>

**Minimum endpoints for a resource provider.** A provider joins SHINE by implementing five read-only endpoints, authenticated with an API token sent in the `RISE-API-TOKEN` header:

| Endpoint | Returns |
|---|---|
| `GET /api/collections` | Collections the caller has access to |
| `GET /api/collections/{uuid}/resources` | Resources in a collection |
| `GET /api/resources/{uuid}/sections` | Sections of a resource |
| `GET /api/sections/{uuid}/content_units` | Content units of a section |
| `GET /api/resources/{uuid}/metadata` | *(optional)* Metadata of a resource |

**Specifications** (Swagger 2.0):
- [SHINE Resource Provider API](https://github.com/RISE-MPIWG/rise_middleware/blob/master/swagger/v1/for_resource_providers.json): the minimal contract above
- [Full SHINE API](https://github.com/RISE-MPIWG/rise_middleware/blob/master/swagger/v1/swagger.json): the complete API as RISE implemented it, including corpora, research tools and import URLs
- Reference implementations: [rise_rp](https://github.com/RISE-MPIWG/rise_rp) on the provider side, [rise_js_client](https://github.com/RISE-MPIWG/rise_js_client) and [react-shine-api](https://github.com/RISE-MPIWG/react-shine-api) on the tool side

## Who it was for

| Audience | What RISE offered | Relevant code |
|---|---|---|
| **Resource provider** (archive, library, scholar with a collection) | Hosting and publishing texts via SHINE and the RISE Catalog | [rise_rp](https://github.com/RISE-MPIWG/rise_rp) – the RP Toolkit |
| **Research tool developer** | Letting their users browse and import SHINE resources inside their tools | [rise_js_client](https://github.com/RISE-MPIWG/rise_js_client) – the JS Toolkit, or [react-shine-api](https://github.com/RISE-MPIWG/react-shine-api) for React |
| **Research institute** | Access to licensed texts for their members | The RISE Catalog, served by a [RISE middleware](https://github.com/RISE-MPIWG/rise_middleware) instance |

## Repositories

**Core**
- [rise_middleware](https://github.com/RISE-MPIWG/rise_middleware) – authenticates and authorizes resource exchanges via SHINE, with an admin interface for providers, tool developers and institutions
- [rise_rp](https://github.com/RISE-MPIWG/rise_rp) – RP Toolkit: reference implementation of a RISE Resource Provider

**Clients & integrations**
- [rise_js_client](https://github.com/RISE-MPIWG/rise_js_client) – JS Toolkit: framework-agnostic JavaScript client for the SHINE API
- [react-shine-api](https://github.com/RISE-MPIWG/react-shine-api) – React module for integrating the RISE API into research tools
- [docusky_widget](https://github.com/RISE-MPIWG/docusky_widget) – DocuSky widget
- [eXist-db-xqm-mapper](https://github.com/RISE-MPIWG/eXist-db-xqm-mapper) – XQuery mappings from eXist-db XML to SHINE endpoints (fork of BetaMasaheft/BetMas)

**Tools & examples**
- [hylg](https://github.com/RISE-MPIWG/hylg) – Python script for fetching local gazetteer texts via RISE
- [RISE-MPIWG.github.io](https://github.com/RISE-MPIWG/RISE-MPIWG.github.io) – DH2020 RISE workshop materials

## Get everything

With plain git:
```bash
for r in rise_middleware rise_rp rise_js_client react-shine-api docusky_widget \
         eXist-db-xqm-mapper hylg RISE-MPIWG.github.io; do
  git clone https://github.com/RISE-MPIWG/$r.git
done
```

Or with the [GitHub CLI](https://cli.github.com/):
```bash
gh repo list RISE-MPIWG --json name -q '.[].name' | xargs -I{} gh repo clone RISE-MPIWG/{}
```

All repositories are MIT-licensed unless noted otherwise.
