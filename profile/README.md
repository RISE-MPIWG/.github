# RISE – Research Infrastructure for the Study of Eurasia

> **Project status: retired.** The [RISE & SHINE project](https://www.mpiwg-berlin.mpg.de/research/projects/rise-and-shine-research-infrastructure-study-eurasia) at the Max Planck Institute for the History of Science (MPIWG) has ended. The repositories in this organization are kept for reference and are no longer maintained: issues and pull requests will not be answered. The hosted RISE services at `rise.mpiwg-berlin.mpg.de` may no longer be available.

> **Security:** the RISE applications ([rise_middleware](https://github.com/RISE-MPIWG/rise_middleware) and [rise_rp](https://github.com/RISE-MPIWG/rise_rp)) run on end-of-life versions of Rails and Ruby with known, unpatched vulnerabilities, and the hosted services were shut down for this reason. Read the security notes in those repositories before reusing the code.

RISE was a digital research infrastructure developed by the
[Max Planck Institute for the History of Science](https://www.mpiwg-berlin.mpg.de/).
It securely linked third-party research tools with textual collections, both
licensed and open-access, through a standard API called **SHINE**.

[Website](https://rise.mpiwg-berlin.mpg.de/) ·
[RISE Catalog](https://rise.mpiwg-berlin.mpg.de/resources) ·
[SHINE docs](https://rise.mpiwg-berlin.mpg.de/pages/doc_for_developers)

## Who it was for

| Audience | What RISE offered | Relevant code |
|---|---|---|
| **Resource provider** (archive, library, scholar with a collection) | Hosting and publishing texts via SHINE and the RISE Catalog | [rise_rp](https://github.com/RISE-MPIWG/rise_rp) – the RP Toolkit |
| **Research tool developer** | Letting their users browse and import SHINE resources inside their tools | [rise_js_client](https://github.com/RISE-MPIWG/rise_js_client) – the JS Toolkit, or [react-shine-api](https://github.com/RISE-MPIWG/react-shine-api) for React |
| **Research institute** | Access to licensed texts for their members | The [RISE Catalog](https://rise.mpiwg-berlin.mpg.de/resources) |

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
