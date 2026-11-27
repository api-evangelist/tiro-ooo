# Tiro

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

Tiro provides AI‑powered meeting notes that transcribe and translate conversations in real time and turn them into documents using customer‑defined templates. The service captures audio from phones, watches, or browsers and syncs the resulting notes with tools such as Slack, Notion, and Teams for teams and enterprises. It also offers security certifications including SOC 2, ISO 27001, and HIPAA compliance for enterprise customers.

**Areas:** AI meeting notes · transcription · translation · enterprise security · document automation

## Tiro on APIs.io

Everything profiled for Tiro is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/tiro-ooo/](https://apis.io/providers/tiro-ooo/)** — or go straight to one of the APIs or properties below.

### APIs (12)

- [Tiro Folder API](https://apis.io/apis/tiro-ooo/tiro-ooo-folder-api/) — Operations for retrieving folders
- [Tiro Note API](https://apis.io/apis/tiro-ooo/tiro-ooo-note-api/) — Operations for managing notes and their paragraphs
- [Tiro Note Document API](https://apis.io/apis/tiro-ooo/tiro-ooo-note-document-api/) — Template-based document generation from notes
- [Tiro Note Document Template API](https://apis.io/apis/tiro-ooo/tiro-ooo-note-document-template-api/) — Operations for managing note document templates
- [Tiro Note Share Link API](https://apis.io/apis/tiro-ooo/tiro-ooo-note-share-link-api/) — Manage share links for notes
- [Tiro Note Summary API](https://apis.io/apis/tiro-ooo/tiro-ooo-note-summary-api/) — Operations for retrieving note summaries
- [Tiro Organization API](https://apis.io/apis/tiro-ooo/tiro-ooo-organization-api/) — Endpoints for organization API keys. An organization key is issued by an organization admin, carries fixed scopes chosen at issuance, and can reach the…
- [Tiro Realtime Transcription API](https://apis.io/apis/tiro-ooo/tiro-ooo-realtime-transcription-api/) — Create, get, list, and end realtime transcription sessions. Audio and results flow over the WebSocket at `wsUrl`, documented in [WebSocket…
- [Tiro Voice File API](https://apis.io/apis/tiro-ooo/tiro-ooo-voice-file-api/) — Operations for voice file processing
- [Tiro Wiki API](https://apis.io/apis/tiro-ooo/tiro-ooo-wiki-api/) — Access workspace wikis — unified knowledge graphs built from notes. Requires a workspace with wiki plan and activation enabled.
- [Tiro Word Memory API](https://apis.io/apis/tiro-ooo/tiro-ooo-word-memory-api/) — Manage word memories to improve voice transcription accuracy. Register important terms like company names, people's names, and product names so Tiro…
- [Tiro Workspace API](https://apis.io/apis/tiro-ooo/tiro-ooo-workspace-api/) — List the workspaces an API key can reach. Workspace-scoped endpoints take a `{workspaceGuid}` path segment; get it from `GET /v1/external/workspaces`.

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### AsyncAPI (1)

Event-driven and webhook contracts.

- [Tiro Ooo Webhooks](https://apis.io/asyncapis/tiro-ooo/tiro-ooo-webhooks/)

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [Tiro Agentic Access](https://apis.io/agentic-access/tiro-ooo/tiro-ooo-agentic-access/)

#### JSON Schema (6)

The data models the API reads and writes.

- [FolderDetail](https://apis.io/schemas/tiro-ooo/tiro-ooo-folder-detail/)
- [Note](https://apis.io/schemas/tiro-ooo/tiro-ooo-note/)
- [Paragraph](https://apis.io/schemas/tiro-ooo/tiro-ooo-paragraph/)
- [RealtimeTranscription](https://apis.io/schemas/tiro-ooo/tiro-ooo-realtime-transcription/)
- [VoiceFileJob](https://apis.io/schemas/tiro-ooo/tiro-ooo-voice-file-job/)
- [WikiPageDetail](https://apis.io/schemas/tiro-ooo/tiro-ooo-wiki-page-detail/)

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [Tiro Ooo Context](https://apis.io/jsonld/tiro-ooo/tiro-ooo-context/)

#### Governance rules (1)

Spectral rulesets for the provider's contracts.

- [Tiro API Rules](https://apis.io/rules/tiro-ooo/tiro-ooo-rules/)

#### Security (4)

Authentication, trust centre, and vulnerability disclosure.

- [Tiro Authentication](https://apis.io/security/tiro-ooo/tiro-ooo-authentication/)
- [Tiro Domain Security](https://apis.io/security/tiro-ooo/tiro-ooo-domain-security/)
- [Tiro Trust Center](https://apis.io/security/tiro-ooo/tiro-ooo-trust-center/)
- [Tiro Vulnerability Disclosure](https://apis.io/security/tiro-ooo/tiro-ooo-vulnerability-disclosure/)

#### Plans and pricing (1)

Published plans, tiers and prices.

- [Tiro Plans Pricing](https://apis.io/plans/tiro-ooo/tiro-ooo-plans-pricing/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://tiro.ooo/)
- [Documentation](https://docs.tiro.ooo/)
- [Getting started](https://docs.tiro.ooo/en/guide/start/quickstart)
- [API reference](https://docs.tiro.ooo/en/developers/reference/external-viewers)
- [Pricing](https://tiro.ooo/pricing)
- [Blog](https://tiro.ooo/blog)
- [Security](https://tiro.ooo/security)
- [Compliance](https://tiro.ooo/security)
- [Terms of service](https://tiro.ooo/terms-of-service)
- [Privacy policy](https://tiro.ooo/privacy-policy)
- [Status](https://status.tiro.ooo/)

## API Evangelist rating

**Kin Score 67.9** — exemplar · rubric 0.28.0 · scored 2026-11-26

| Facet | Score |
|---|---|
| Discoverability | 78.6 |
| Contract quality | 72.5 |
| Contract governance | 79.1 |
| Operational transparency | 45.2 |
| Developer ergonomics | 56.4 |
| Access clarity | 61.3 |

**Agent readiness 63.4** — agent-ready (gated down from agent-native)

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | unknown |
| Reversibility Documented | — |
| MCP Server | documented (partial credit) |
| Auth Clarity | served (partial credit) |
| Idempotency | — |
| Error Semantics | verified |
| OpenAPI Examples | verified |
| Rate Limit Signal | — |
| Event Surface Described | unknown |
| Agent Skills | unknown |
| Well Known Catalog | — |
| Consent Identity | — |
| Agent Card | conformant |
| Dry Run Mode | — |
| Delegated Identity | served (partial credit) |
| Protected Resource Metadata | verified |
| Dynamic Client Registration | yes |
| Agentic Commerce | — |
| Pagination Ratio | — |
| Operation Distinctiveness | distinct |
| MCP Tool Quality | na |

**Regulatory alignment 35.3** — Horizontal (data, software, accessibility, platform)

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/tiro-ooo/](https://apis.io/providers/tiro-ooo/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for Tiro: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/tiro-ooo/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
