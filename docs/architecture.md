# Architecture

## Runtime

Serena is a configured ChatGPT Project with instructions, Google Drive reference data, and shopping research tools where available. It is not a separately deployed recommendation application.

| Layer | Responsibility |
|---|---|
| Reference | User-maintained clothing preferences and fit notes, accessory references and measurements |
| Conversation | Current request, clarifications and explicit user feedback |
| External | Garment details, size charts, product pricing, availability and current trend evidence where available |
| Recommendation | Match preferences, occasion, lifestyle and budget; identify fit risks; label provenance |
| Feedback | Preserve user-confirmed or rejected recommendations, distinguish chat approval from persisted data, and request confirmation for reference updates |

The instruction-level access policy protects source-of-truth integrity. Model-generated content and external information are not automatically promoted to user reference data. A current explicit preference overrides a stale reference for the current response, but persistent changes require user confirmation.

## Proposed data model

Separately represent ownership, preference, item provenance, fit observations, size-chart evidence and timestamps. See [synthetic reference](../schemas/sample-items.json). User confirmation in chat is not a persistent record unless it is written to the reference data. Do not store or publish raw personal measurements in this repository.

## Conceptual workflows

See the [three architecture concepts](../README.md#architecture-concepts) for contextual recommendation, evidence-grounded sizing and the preference-feedback boundary, with a [synthetic sample run](../examples/recommendation.md).

## Reproduction

Use synthetic fixtures in an isolated chat. Do not connect private shopping or reference files. The proposed schema is a starter, not the present storage format.
