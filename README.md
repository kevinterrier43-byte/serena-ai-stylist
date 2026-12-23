# Serena — Personal stylist

**Grounded recommendations and preference modeling**

I built Serena to make clothing recommendations based on my actual preferences, fit history, context and budget, without treating its own ideas as facts about me.

[Architecture](docs/architecture.md) · [Design decisions](docs/portfolio-design.md) · [Evaluation](evaluations/README.md) · [Roadmap](ROADMAP.md)

**Platform:** ChatGPT Projects and shopping research  
**Implementation:** Configured personal AI assistant, not a standalone coded application. The instructions, workflow design, data organization and quality controls are my work; the model, connectors and execution environment are platform capabilities.

## What problem does it solve?

A generic recommendation model often guesses what the user likes, confuses items they own with things they merely admire, and makes overly confident sizing claims. Serena is designed to keep the origin of each piece of information explicit.

## See it in action

[Illustrative recommendation with fit feedback](examples/recommendation.md) — fictional measurements, garment information and feedback, demonstrating how Serena should distinguish user data from model suggestions.

## Current capabilities

- Consult relevant clothing references, fit notes and measurements before personalized advice.
- Distinguish owned items, liked items, chat-approved suggestions and unconfirmed recommendations.
- Use garment-specific sizing information where available; communicate uncertainty.
- Filter trends through personal taste, lifestyle, occasion and budget.
- Research current products, links and prices when tools allow.

## How it works

```mermaid
flowchart TD
 U[User request] --> S[Serena instructions]
 R[(User references and fit notes)] --> S
 W[Current product information] --> S
 S --> P[Recommendation with source label and fit risks]
 P --> H{User feedback}
 H -->|Rejected| D[Do not infer preference]
 H -->|Approved in chat| A[Pending confirmation in reference data]
 A -->|User updates reference| R
```

## Data provenance

| Label | Interpretation |
|---|---|
| My List | From the user's clothing references; check ownership separately |
| My Accessories | From the accessories reference |
| Approved in Chat | User liked this suggestion, not persisted to authoritative data |
| Serena Pick | New AI recommendation; not evidence of user preference |

The labels communicate provenance; they are not access-control or automated data-validation guarantees. See [synthetic item data](schemas/sample-items.json) for a proposed structured representation.

## Design decisions

- **Avoid self-reinforcement:** an AI recommendation is not evidence of taste.
- **Preserve negative evidence:** mixed fit feedback is more useful than a single positive label.
- **Separate preference from ownership:** liked does not imply owned.
- **Handle missing information:** never guess a missing user measurement or promise fit.

## Limitations and next steps

The current Drive reference includes clothing, accessories and measurements, but a comprehensive wardrobe inventory, dislikes list and color palette remain planned. The recommendation system relies on instruction adherence, not a coded scoring algorithm. Product availability and fit outcomes may change.

[Evaluation cases](evaluations/test-cases.csv) · [Changelog](CHANGELOG.md)

## Personal AI Assistants

[Theo](https://github.com/kevinterrier43-byte/theo-career-agent) · [Curie](https://github.com/kevinterrier43-byte/curie-ai-tutor) · **Serena** (this project)

Designed by [Kevin Terrier](https://www.linkedin.com/in/kevin-terrier). This public portfolio contains sanitized designs and synthetic examples; the private production data and live configuration are intentionally excluded.
