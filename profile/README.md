# RISE – Research Infrastructure for the Study of Eurasia

RISE is a digital research infrastructure developed by the
[Max Planck Institute for the History of Science](https://www.mpiwg-berlin.mpg.de/).
It securely links third-party research tools with textual collections, both
licensed and open-access, through a standard API called **SHINE**.

[Website](https://rise.mpiwg-berlin.mpg.de/) ·
[RISE Catalog](https://rise.mpiwg-berlin.mpg.de/resources) ·
[SHINE docs](https://rise.mpiwg-berlin.mpg.de/pages/doc_for_developers) ·
[Forum](https://groups.google.com/d/forum/rise--shine) ·
info-rise@mpiwg-berlin.mpg.de

## Where to start

| You are… | You want… | Start here |
|---|---|---|
| **Resource provider** (archive, library, scholar with a collection) | Host and publish texts via SHINE and the RISE Catalog | [rise_rp](https://github.com/RISE-MPIWG/rise_rp) – the RP Toolkit |
| **Research tool developer** | Let users browse and import SHINE resources in your tool | [rise_js_client](https://github.com/RISE-MPIWG/rise_js_client) – the JS Toolkit, or [react-shine-api](https://github.com/RISE-MPIWG/react-shine-api) for React |
| **Research institute** | Access licensed texts for your members | The [RISE Catalog](https://rise.mpiwg-berlin.mpg.de/resources) |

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
```bash
gh repo list RISE-MPIWG --json name -q '.[].name' | xargs -I{} gh repo clone RISE-MPIWG/{}
```

All repositories are MIT-licensed unless noted otherwise.
