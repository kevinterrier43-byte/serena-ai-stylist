# Architecture
## Runtime
ChatGPT Project with instructions, Google Drive reference data and shopping research tools where available.
| Layer | Responsibility |
|---|---|
| Reference | Clothing preferences and fit notes, accessory references, measurements |
| External | Garment details, size charts, price, availability |
| Recommendation | Match preferences and context, identify fit risks, label provenance |
| Feedback | User accepts/rejects, may update reference file |
## Proposed data model
Separately represent ownership, preference, item provenance, fit observations, size chart evidence and timestamps. See [synthetic reference](../schemas/sample-items.json).
Do not automatically promote a suggestion to a confirmed record. User confirmation alone is pending until persisted. Do not store raw body measurements publicly.
## Reproduction
Use the synthetic fixtures in an isolated chat; don't connect private shopping or reference files. The proposed schema is a starter, not the present storage format.
