# Serena — Personal stylist

**Grounded recommendations and preference modeling**

I built Serena to make personalized styling and shopping advice more useful by grounding it in my actual preferences, fit history, lifestyle and budget. The goal is to feel like working with a knowledgeable stylist rather than operating a piece of software.

[Architecture](docs/architecture.md) · [Design decisions](docs/portfolio-design.md) · [Evaluation](evaluations/README.md) · [Roadmap](ROADMAP.md)

**Platform:** ChatGPT Projects, Google Drive reference data and shopping research tools where available  
**Implementation:** Configured personal AI assistant, not a standalone coded application. The instructions, workflow design, data organization and quality controls are my work; the model, connectors and execution environment are platform capabilities.

## What problem does it solve?

Generic shopping advice often ignores personal taste, confuses items someone likes with items they own, or estimates clothing sizes without enough evidence. Serena addresses these problems by separating preference from ownership, grounding recommendations in fit history and current product information, and explicitly communicating uncertainty.

## See it in action

[Real case study: resolving a shirt fit problem](examples/real-fit-advice.md) — actual cropped Serena output demonstrating how prior fit evidence informs a sizing-versus-cut decision.

[Illustrative styling and shopping workflow](examples/recommendation.md) — a fictional request, grounded recommendation shortlist, fit assessment and feedback, with no real product listing or purchase.

## Current capabilities

| Capability | Responsibility |
|---|---|
| Personal styling | Combine clothing and accessories while considering preferences, lifestyle, occasion and budget |
| Shopping research | Find relevant products and report links, prices and availability when verifiable |
| Fit and sizing | Use recorded measurements, garment-specific sizing information and prior fit observations to suggest sizes and flag risks |
| Trend guidance | Filter current trends through personal preferences and distinguish verified trends from uncertain claims |
| Preference provenance | Distinguish user reference data, actual ownership, chat-approved suggestions and new AI recommendations |
| Feedback handling | Preserve detailed fit feedback and ask before promoting new or conflicting preferences to reference data |

[Public instruction summary](instructions/public-instructions.md) · [Synthetic item representation](schemas/sample-items.json)

## Data architecture and governance

Serena uses a user-maintained Google Drive Reference Data layer. A distinct Operational Data layer is a planned extension for evolving feedback and recommendation history. External product information and conversation context supplement reference data; they do not silently replace it.

| Data layer | Access and purpose |
|---|---|
| **Reference Data** | Authoritative clothing preferences, fit notes, accessory references and measurements; changes require user confirmation |
| **Operational Data (planned)** | Intended writable layer for user-approved feedback and recommendation history; not yet a separate folder or implemented tracker |
| **Conversation context** | Current needs and explicit feedback; a newly liked suggestion is not automatically a persistent preference |
| **External product evidence** | Current garment details, sizing charts, pricing and availability; verify where possible and flag unknowns |

Ownership, preference and source of information are separate dimensions. For example, a liked item is not necessarily owned, and a suggested item is not evidence of the user's established taste.

| Recommendation label | Interpretation |
|---|---|
| My List | From the user's clothing references; check ownership separately |
| My Accessories | From the user's accessories reference |
| Approved in Chat | Liked in conversation, not yet persisted to authoritative reference data |
| Serena Pick | New AI recommendation, not evidence of an established preference |

These are instruction-level provenance and write-boundary policies, not independently enforced access controls. [Architecture and proposed data model](docs/architecture.md) provide more detail.

## Architecture concepts

Three focused views of Serena's AI workflow design. The diagrams represent conceptual architecture; detailed instructions and private reference data are intentionally excluded.

### Architecture concept 01: Context-grounded recommendations

```mermaid
flowchart TD
 U[Styling or shopping request] --> C[Retrieve relevant context]
 R[(User reference data)] --> C
 C --> P[Evaluate candidate items]
 E[Current product or trend evidence] --> P
 P --> Q[Compare against taste and practical constraints]
 Q --> O[Shortlist with reasons and source labels]
 O --> H{User decision}
```

Rather than treating popularity as a recommendation signal on its own, Serena considers fit, taste, occasion, lifestyle and budget together. External fashion or product information is evidence for the current decision, not a new user preference.

| Engineering principle | Application in Serena |
|---|---|
| Context engineering | Retrieve relevant user references and combine them with the current request |
| Multi-criteria decision-making | Consider aesthetic fit, practical needs and budget together |
| Grounded generation | Tie recommendations to observed preferences and explicit context |
| Data provenance | Distinguish reference-backed items from newly suggested products |
| Uncertainty handling | Flag unverified product claims, prices or availability |

**Example:** [Context-grounded shortlist](examples/recommendation.md#1-context-grounded-recommendation).

### Architecture concept 02: Evidence-grounded fit and sizing

```mermaid
flowchart TD
 U[Candidate garment] --> C[Assess fit evidence]
 R[(Recorded measurements and fit history)] --> C
 G[Garment-specific sizing information] --> C
 C --> A{Enough evidence for estimate}
 A -->|Yes| S[Size estimate and fit risks]
 A -->|No| M[Request missing information or flag uncertainty]
 S --> H[User decides and tries on]
 M --> H
```

Serena is designed to reason about fit at the garment level, not simply assume that a brand or nominal size will fit. Fit is provisional until the garment is tried on.

| Engineering principle | Application in Serena |
|---|---|
| Evidence prioritization | Prefer garment-specific measurements and size charts over general brand assumptions |
| Granular feedback | Preserve separate observations about different fit regions rather than reducing them to one score |
| Grounded estimation | Use recorded user measurements without inventing missing values |
| Uncertainty handling | Surface fit risks and missing evidence instead of guaranteeing a fit |
| Human-in-the-loop | The actual try-on result remains the decisive source of fit feedback |

**Example:** [Fit assessment and missing evidence](examples/recommendation.md#2-fit-and-sizing).

### Architecture concept 03: Provenance-safe preference refinement

```mermaid
flowchart TD
 R[(Authoritative reference data)] --> S[New recommendation]
 S --> F{User feedback}
 F -->|Liked| P[Approved in chat]
 F -->|Rejected or mixed| N[Retain explicit feedback]
 P --> C{User confirms reference update}
 N --> C
 C -->|Confirmed and persisted| R
 C -->|Not confirmed| A[Keep feedback in conversation]
```

This is an intentional feedback boundary: a model-generated recommendation must not become evidence that the user likes it just because the model suggested it. A user's current explicit preferences take priority over older references, but a lasting reference update remains a separate decision.

| Engineering principle | Application in Serena |
|---|---|
| Source of truth | User-confirmed reference data grounds future recommendations |
| State awareness | Distinguish new suggestions, chat approval and persisted preferences |
| Data modeling | Represent preference, ownership and fit observations independently |
| Feedback integrity | Preserve negative and mixed observations; avoid self-reinforcing recommendations |
| Human-in-the-loop governance | Persistent reference changes require user confirmation |

**Example:** [Feedback and reference update boundary](examples/recommendation.md#3-feedback-and-reference-boundary).

## Engineering decisions

- **Avoid self-reinforcement:** an AI recommendation is not evidence of user taste.
- **Separate preference from ownership:** liking a piece does not establish that the user owns it.
- **Preserve fit detail:** retain both what worked and what did not.
- **Handle missing information:** ask when missing context materially changes advice; otherwise state assumptions.
- **Data minimization:** treat measurements as private and use them only where relevant.

[More on design trade-offs](docs/portfolio-design.md).

### Human-centered design

I gave Serena a name and a distinct personality so interacting with it feels more like talking with a knowledgeable personal stylist who knows my context, rather than operating a piece of software. The name is a natural way to address the assistant in conversation, including voice interactions, and helps establish a memorable product identity if Serena is generalized for other users. This is an interaction-design choice, not a separate voice-control mechanism.

## Evidence and iteration

Serena started as a personal stylist in November 2026. The current configuration uses source labels, fit observations and an explicit source-of-truth policy to improve recommendations through continued personal use.

[Changelog](CHANGELOG.md) · [Measurement plan](docs/measurement-plan.md)

## Reliability and next steps

[Evaluation scenarios](evaluations/test-cases.csv) cover provenance errors, missing measurements, mixed fit feedback and uncertain product information. They are proposed manual cases, not a completed formal evaluation. Product availability, pricing and actual fit are not guaranteed.

A structured wardrobe inventory, dedicated dislikes and color palette references, and user-approved feedback logging remain planned. A coded recommendation scoring component is a possible future direction, not a current capability.

### From personal assistant to product

I use Serena for my own styling and shopping decisions, which provides practical opportunities to evaluate the relevance of recommendations and learn from actual fit feedback.

A potential next step is to generalize Serena into a configurable stylist with user-provided style profiles, wardrobe data and fit histories. The recommendation workflows could be reusable while each user's preferences and private measurements remain separate.

## Personal AI Assistants

[Theo](https://github.com/kevinterrier43-byte/theo-career-agent) · [Curie](https://github.com/kevinterrier43-byte/curie-ai-tutor) · **Serena** (this project)

Designed by [Kevin Terrier](https://www.linkedin.com/in/kevin-terrier). This public portfolio contains sanitized designs, selected real output excerpts and synthetic examples; the private production data and live configuration are intentionally excluded.
