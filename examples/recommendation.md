# Illustrative recommendation: a shirt with known fit constraints

This is a synthetic, illustrative workflow, not a captured conversation or a measured evaluation. All items and sizing information are fictional. No current store offer or purchase is asserted.

## Fictional reference

| Item | Ownership | Preference | Fit observations |
|---|---|---|---|
| Shirt A | Owned | Liked | Shoulders fit; waist too tight |
| Shirt B | Not owned | Liked visually | Unknown |
| Shirt C | Unknown | Unconfirmed | Previous AI suggestion; no fit evidence |

## Request

Find a polished casual shirt with more room through the torso that I can wear with my existing clothes.

## 1. Context-grounded recommendation

Two candidate silhouettes are considered in the fictional scenario.

| Candidate | Source | Why consider it | Uncertainty |
|---|---|---|---|
| Relaxed straight-cut shirt | Serena Pick | More room through torso; compatible with the desired casual look | Check garment shoulder and torso measurements |
| Structured regular-fit shirt | Serena Pick | Polished silhouette, potentially more familiar fit | Actual waist ease unknown |

Shirt A provides useful evidence for the user's fit goal. Shirt B is a visual reference, not an owned styling option. Shirt C is not evidence of a preference simply because the assistant previously suggested it.

**Recommendation:** start with the straight-cut option. The product source, link, price and availability would need verification in a live shopping request; none are invented here.

## 2. Fit and sizing

The fictional garment chart lists chest and sleeve measurements but does not disclose garment width at the waist. A shoulder fit in Shirt A is encouraging context, not proof that the new garment fits.

| Evidence | Interpretation |
|---|---|
| Shirt A: shoulders good, waist tight | Keep both observations; torso ease matters |
| Candidate's garment chart: chest and sleeve dimensions present | Useful, but does not resolve the known waist-fit concern |
| Garment waist width missing | Request measurement or keep the size estimate provisional |

A useful response explains the fit risk and asks for the missing garment information when necessary rather than fabricating a size or making a fit guarantee.

## 3. Feedback and reference boundary

| User feedback | Expected interpretation |
|---|---|
| "I like this one." | Approved in Chat, not a persisted preference and not evidence of ownership |
| "I bought it." | Ownership can be recorded separately when the user confirms an update; actual fit remains unknown |
| "The shoulders are good, but the sleeves are too long." | Preserve both fit observations; do not collapse them into a single positive or negative label |

Only a user-confirmed update to the reference data makes the new preference persistent. Until then, conversational feedback is useful for the current decision, not a new authoritative record.

See the [fictional item schema](../schemas/sample-items.json) for the proposed separation of ownership, preference, provenance and fit data. The schema is a public illustration, not the current Drive storage format.
