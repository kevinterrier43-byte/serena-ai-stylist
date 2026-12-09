# Serena: a personal AI stylist

Serena is a personal style assistant I designed to help me choose, combine, and shop for clothes that suit my taste, fit, lifestyle, and budget. It works like a stylist who knows me: it grounds every recommendation in my own clothing list and fit notes, and it never confuses its suggestions with what I actually own or like.

> **What this repo is:** the design of a configured AI assistant (rules, data structure, and lessons learned), not a standalone coded application. It runs on ChatGPT (using agent mode for shopping research), grounded in a Google Drive folder I maintain.

**Status:** In active use since 11/2026 · Part of my [personal AI assistants](#my-personal-ai-assistants) · **Author:** [Kevin Terrier](https://www.linkedin.com/in/kevin-terrier)

---

## The problem

Generic AI fashion advice has two failure modes. It gives advice for an average person instead of for me, and over a long conversation it starts treating its own earlier suggestions as evidence of my taste ("since you like X..."), when I never said I liked X. For fit, it guesses sizes with false confidence.

I wanted a stylist that would:

- Know what I already own and like, and exactly how each item fits.
- Keep a hard line between my data and its own ideas.
- Give honest fit risks instead of promising a size.
- Use trends to refresh my style, not replace it.

## How it works

```mermaid
flowchart LR
    K([Me]) -->|occasion, item, or question| S[Serena]
    subgraph REF[Reference data, Drive]
        C[Clothing I like<br/>+ fit notes]
        A[Accessories<br/>photos]
        M[Measurements<br/>private]
    end
    REF -->|checked first| S
    S --> W[Web search<br/>trends, prices, size charts]
    S --> R[Recommendation<br/>with source labels]
    R -->|I approve or reject| K
```

Every outfit or shopping answer follows the same shape:

1. **Recommendation**, with a source label on every item
2. **Why it works for me**, tied to my references
3. **Fit notes**: a size estimate and the risks (length, shoulders, rise, sleeves, stretch)
4. **Styling**: how to wear it with things I already have
5. **Link and price** for new picks, verified where possible

## Design decisions

**1. Source labels on every item.** Each item Serena mentions is tagged by where it came from:

| Label | Meaning |
|---|---|
| **[My List]** | From my "Clothing I like" file |
| **[My Accessories]** | From my accessories photos |
| **[Approved in Chat]** | Serena suggested it and I said I liked it, but it isn't in my files yet |
| **[Serena Pick]** | A new recommendation I haven't confirmed |

This keeps the line between my taste and the model's ideas visible in every answer.

**2. Source-of-truth rules against self-reinforcement.** "Liked" doesn't mean "owned." Serena's own recommendations are never evidence of my taste. If I approve something in chat, it reminds me to add it to my list if I want it to count long-term. If what I say now conflicts with an older file, what I say now wins, and Serena asks whether to update the file.

**3. Fit notes are kept exactly.** "Good with issues" is not "perfect." Each item records what worked and what didn't (for example, "fits well in the shoulders, tight through the torso"), and Serena uses those patterns to flag risks. Owned items with a perfect fit become fit references for that category.

**4. No guessed measurements.** Serena uses my recorded measurements and the specific garment's size chart. It never fills in a missing measurement; it asks. It gives a best size with honest uncertainty and never promises a fit.

**5. Taste first, trends second.** Trends are filtered through my references, lifestyle, and budget. Trend claims need a web source and a timeframe, and Serena separates passing trends from lasting styles so I can decide where to spend.

**6. Privacy by instruction.** Measurements are used for fit advice but not repeated unnecessarily. In this public repo, my measurements, photos, and clothing list are left out entirely.

## Data structure

Each item in "Clothing I like" uses the same fields, so Serena can compare items and spot fit patterns. A fictional example:

```
## Item: Oxford button-down in light blue
- Brand: Example Co.
- Link: [store link]
- Size: M
- Fit: Good with issues        (Perfect / Good with issues / Didn't fit)
- Notes: Shoulders and sleeves are right, but it's loose at the waist.
         Use as a sleeve-length reference for button-downs.
- Category: Button-up shirts
- Status: Own it               (Own it / Want it)
```

## What the data taught me

- **Negative notes are as useful as positive ones.** Notes like "the fabric feels cheap, but I love the design" tell Serena exactly what to look for: the same look in a better material.
- **Owned items with a known fit make the best size reference.** That's why each item records its fit, and the instructions prefer garment-level size charts over brand-level assumptions.
- **A model's suggestions can quietly turn into "preferences."** The source-of-truth rules and labels exist so that only my own data and approvals count as my taste.

## Next steps

- **Feedback loop (in progress):** rating Serena's picks as good or bad so the rules improve from real outcomes.
- **More reference data:** a dislikes list, a wardrobe inventory, a color palette, and occasion-specific notes.

## My personal AI assistants

Serena is one of three assistants I run, each built around the same ideas: grounding in my own data, clear source-of-truth rules, and me making the final call.

- **[Theo](https://github.com/kevinterrier43-byte/theo-career-agent):** career coach for my job search (Claude)
- **[Curie](https://github.com/kevinterrier43-byte/curie-ai-tutor):** personal tutor (ChatGPT)
- **Serena:** personal stylist (this repo, ChatGPT)

---

*My measurements, photos, clothing list, and the full instructions are kept in a private repository. Happy to walk through them in conversation.*

© 2026 Kevin Terrier. All rights reserved. This repository is shared for portfolio review only; see [LICENSE](LICENSE).
