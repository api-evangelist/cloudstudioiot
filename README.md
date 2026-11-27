# Cloud Studio IoT

<!-- API-EVANGELIST-PROVENANCE:BEGIN -->
> ### About this repository
>
> **This is not our API.** This repository is an independent, third-party profile of a company's
> **publicly available** API surface, maintained by [API Evangelist](https://apievangelist.com).
> API Evangelist does not operate, host, resell, or support this company's APIs, and is not
> affiliated with or endorsed by the company unless stated on the profile.
>
> **Where the information came from.** Everything here is assembled from material a member of the
> public can reach with a browser and no credentials — the company's own website, developer portal
> and documentation, the specifications it publishes for public use (OpenAPI, AsyncAPI, JSON Schema,
> `apis.json`, `llms.txt` and similar), its public repositories, and its public status, pricing and
> changelog pages. **Nothing here is obtained by breaching a system, defeating an access control, or
> using credentials of any kind.**
>
> **The rating is an independent assessment.** The Kin Score and Agent Readiness rating are
> independently calculated scores of a company's *public* API artifacts, produced by API Evangelist
> against a published rubric. They are not certifications, endorsements, security assessments, or
> audits, and they score published artifacts — not the quality, safety, or security of the software.
>
> **Corrections, re-scores, and removal are free.** No partnership, contract, or purchase is
> required, and you do not need to justify the request.
>
> - **Something wrong?** Open an issue on this repository, or email
>   [info@apievangelist.com](mailto:info@apievangelist.com).
> - **Published something new?** Ask for a re-score and we will re-run the rating.
> - **Want the listing taken down?** Say so and we will honor it. The profile is reduced to your
>   company name, a factual description, and a link to your own site, and the company is recorded as
>   **unrated** — never scored zero for having asked.
>
> **Response times.** Acknowledgement within **one business day**; removal or restriction within
> **two business days**; corrections and re-scores within **five business days**.
>
> **Not from the company, and here with a question?** You are welcome here — we would rather be the
> front line and point you the right way than have a good report go nowhere. What this repository
> can answer is narrow, though, so it is worth knowing who you are actually looking for:
>
> - **A question about how the API works, an account, billing, or a bug in the service** — that is
>   the company's own support, not us. We profile this API; we do not operate it and cannot see
>   your account.
> - **A bug in an open-source project we only catalog** — file it on that project's own repository.
>   This has happened with a real and correct bug report that reached us instead of the people who
>   could fix it, which helped nobody.
> - **Anything about this listing itself** — the description, the tags, the rating, a missing or
>   wrong artifact — is ours. Open an issue here.
> - **Not sure, or something general about API Evangelist or APIs.io** — open an issue on the
>   [APIs.io Inbox](https://github.com/api-search/inbox) and we will route it.
>
> **This repository contains no software, and we will never ask you to download anything.** There is
> no build, release, installer, or binary here — only text and machine-readable API descriptions, so
> there is nothing here that can be "corrupt" or need "repairing". Any issue, comment, or email
> claiming otherwise and offering a download link is not from us and is hostile. Do not follow the
> link; it is a lure. Report it to GitHub and, if you like, tell us at
> [info@apievangelist.com](mailto:info@apievangelist.com) so we can take it down.
>
> **On a security or compliance team?** Email
> [info@apievangelist.com](mailto:info@apievangelist.com) with *security* in the subject line and
> you will get a person, not a form. We will tell you exactly which public URLs this profile was
> built from so your team can see the same surface we did, and we will take the listing down on
> request while you work through it.
>
> Full detail: **[Where this data comes from](https://apievangelist.com/about/where-our-data-comes-from)**
<!-- API-EVANGELIST-PROVENANCE:END -->

Cloud Studio IoT provides an Industrial AI IoT platform delivering end‑to‑end solutions for verticals such as smart cities, energy management, agriculture and manufacturing. Their cloud‑based services include data extraction APIs, AI‑driven analytics, device connectivity (LoRaWAN, MQTT, NB‑IoT) and a low‑code scripting environment. The company emphasizes real‑time telemetry, AI‑powered insights and a comprehensive suite of tools for developers to integrate, monitor and manage IoT deployments.

**Areas:** Company · IoT · Artificial Intelligence · Industrial · Platform

## Cloud Studio IoT on APIs.io

Everything profiled for Cloud Studio IoT is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/cloudstudioiot/](https://apis.io/providers/cloudstudioiot/)** — or go straight to one of the APIs or properties below.

### APIs (7)

- [Cloud Studio IoT Access tokens API](https://apis.io/apis/cloudstudioiot/cloudstudioiot-access-tokens-api/) — Create and delete the persistent access tokens the rest of the API uses.
- [Cloud Studio IoT Alarms API](https://apis.io/apis/cloudstudioiot/cloudstudioiot-alarms-api/) — Alarms recorded by the platform, open and closed.
- [Cloud Studio IoT Alerts API](https://apis.io/apis/cloudstudioiot/cloudstudioiot-alerts-api/) — Alert definitions (the rules that open alarms).
- [Cloud Studio IoT Endpoint data API](https://apis.io/apis/cloudstudioiot/cloudstudioiot-endpoint-data-api/) — Readings reported by endpoints (sensors and actuators).
- [Cloud Studio IoT Geozones API](https://apis.io/apis/cloudstudioiot/cloudstudioiot-geozones-api/) — Geozones of a client and the vehicles inside them.
- [Cloud Studio IoT Instance API](https://apis.io/apis/cloudstudioiot/cloudstudioiot-instance-api/) — Map of clients, facilities, devices and endpoints.
- [Cloud Studio IoT Webhooks API](https://apis.io/apis/cloudstudioiot/cloudstudioiot-webhooks-api/) — Events the platform sends to your own URL: a step of an action ("Call a webhook") and the alarms of an alert when they open, close or are acknowledged.…

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### AsyncAPI (1)

Event-driven and webhook contracts.

- [Cloudstudioiot Webhooks](https://apis.io/asyncapis/cloudstudioiot/cloudstudioiot-webhooks/)

#### MCP servers (1)

Model Context Protocol servers that expose the API to agents.

- [cloudstudioiot-mcp.yml](https://apis.io/servers/cloudstudioiot/cloudstudioiot-mcp-yml/)

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [Cloud Studio IoT Agentic Access](https://apis.io/agentic-access/cloudstudioiot/cloudstudioiot-agentic-access/)

#### JSON Schema (6)

The data models the API reads and writes.

- [Alarm](https://apis.io/schemas/cloudstudioiot/cloudstudioiot-alarm/)
- [Alert](https://apis.io/schemas/cloudstudioiot/cloudstudioiot-alert/)
- [ClientAccessToken](https://apis.io/schemas/cloudstudioiot/cloudstudioiot-client-access-token/)
- [CreateAccessTokenRequest](https://apis.io/schemas/cloudstudioiot/cloudstudioiot-create-access-token-request/)
- [EndpointData](https://apis.io/schemas/cloudstudioiot/cloudstudioiot-endpoint-data/)
- [Geozone](https://apis.io/schemas/cloudstudioiot/cloudstudioiot-geozone/)

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [Cloudstudioiot Context](https://apis.io/jsonld/cloudstudioiot/cloudstudioiot-context/)

#### Governance rules (1)

Spectral rulesets for the provider's contracts.

- [Cloud Studio IoT API Rules](https://apis.io/rules/cloudstudioiot/cloudstudioiot-rules/)

#### Security (3)

Authentication, trust centre, and vulnerability disclosure.

- [Cloud Studio IoT Authentication](https://apis.io/security/cloudstudioiot/cloudstudioiot-authentication/)
- [Cloud Studio IoT Domain Security](https://apis.io/security/cloudstudioiot/cloudstudioiot-domain-security/)
- [Cloud Studio IoT Vulnerability Disclosure](https://apis.io/security/cloudstudioiot/cloudstudioiot-vulnerability-disclosure/)

#### Plans and pricing (2)

Published plans, tiers and prices.

- [Cloud Studio IoT Plans Pricing](https://apis.io/plans/cloudstudioiot/cloudstudioiot-plans-pricing/)
- [Cloud Studio IoT Price Estimates](https://apis.io/plans/cloudstudioiot/cloudstudioiot-price-estimates/)

#### FinOps (1)

What the API costs to run, by operation.

- [Cloud Studio IoT Finops](https://apis.io/finops/cloudstudioiot/cloudstudioiot-finops/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://cloudstudioiot.com)
- [Documentation](https://cloudstudioiot.com/docs/apis-de-extraccion-de-datos)
- [Getting started](https://cloudstudioiot.com/docs/apis-de-extraccion-de-datos)
- [Pricing](https://cloudstudioiot.com/pricing)
- [Sign up](https://cloudstudioiot.com/contact)
- [Support](https://cloudstudioiot.com/contact)
- [Changelog](https://cloudstudioiot.com/docs/release-notes)
- [Blog](https://cloudstudioiot.com/hub)
- [Security](https://cloudstudioiot.com/hub/topics/security)
- [Terms of service](https://cloudstudioiot.com/terms)
- [Privacy policy](https://cloudstudioiot.com/privacy)
- [GitHub](https://github.com/CloudStudioIoT)
- [Status](https://status.cloudstudioiot.com/)

## API Evangelist rating

**Kin Score 52.3** — developing · rubric 0.25.0 · scored 2026-10-23

| Facet | Score |
|---|---|
| Discoverability | 73.2 |
| Contract quality | 55.3 |
| Contract governance | 19.7 |
| Operational transparency | 47.4 |
| Developer ergonomics | 45.2 |
| Access clarity | 65.8 |

**Agent readiness 21.4** — agent-aware

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | derived (partial credit) |
| Reversibility Documented | — |
| MCP Server | — |
| Auth Clarity | bearer (partial credit) |
| Idempotency | — |
| Error Semantics | derived (partial credit) |
| OpenAPI Examples | partial |
| Rate Limit Signal | — |
| Event Surface Described | — |
| Agent Skills | — |
| Well Known Catalog | — |
| Consent Identity | — |
| Agent Card | — |
| Dry Run Mode | — |
| Delegated Identity | — |
| Protected Resource Metadata | — |
| Dynamic Client Registration | — |
| Agentic Commerce | — |
| Pagination Ratio | — |
| Operation Distinctiveness | distinct |

**Regulatory alignment 22.7** — Horizontal (data, software, accessibility, platform)

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/cloudstudioiot/](https://apis.io/providers/cloudstudioiot/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for Cloud Studio IoT: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/cloudstudioiot/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
