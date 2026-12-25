# Real case study: Resolving a shirt fit problem

**Evidence:** actual Serena response, captured December 24, 2026. The screenshots are selected, cropped excerpts of the rendered ChatGPT response, not a reconstructed or synthetic transcript. Private measurements, unrelated content, personal identifiers and private reference links are excluded.

I asked Serena for help with a shirt that fit poorly around the shoulders. I didn't want to size up automatically if that would compromise the silhouette I was looking for. This case illustrates how previous clothing feedback can inform a personalized recommendation and how a sizing decision can remain conditional on additional evidence.

## 1. Grounding the recommendation in prior fit observations

Serena referred to previous clothing preferences and separately retained positive and negative observations about fit and material. The My List labels identify reference-backed items rather than new AI recommendations.

The assistant also explained a concrete trade-off: a larger size could provide needed shoulder room while making the waist too loose. This distinguished a potential problem with the garment's cut from a problem with its labeled size.

![Actual Serena output showing provenance labels, mixed fit observations and sizing trade-off](../assets/real-fit-advice/01-provenance-and-tradeoff.jpg)

## 2. Defining the target fit

Serena expressed the goal across several garment regions rather than reducing it to a single preference such as “slim fit.” This makes the objective more useful for evaluating alternative sizes and cuts.

![Actual Serena output describing the desired fit by garment region](../assets/real-fit-advice/02-target-fit.jpg)

## 3. Asking for the evidence that changes the decision

Instead of committing to another size, Serena asked a targeted follow-up question about the fit away from the shoulders. It compared possible observations and explained how each could lead to a different next step.

![Actual Serena output including a targeted fit question and conditional decision table](../assets/real-fit-advice/03-fit-decision.jpg)

## What this demonstrates

| Design principle | Evidence in the response |
|---|---|
| Contextual grounding | Previous clothing preferences and fit history inform the current advice |
| Data provenance | Reference-backed items are marked with the My List label |
| Granular feedback | Positive and negative fit or material observations remain distinct |
| Multi-criteria reasoning | Fit across garment regions is evaluated together |
| Uncertainty handling | The size recommendation depends on missing fit information |
| Human-centered decision support | The assistant provides relevant alternatives without making the purchase decision for the user |

This is evidence of an actual recommendation workflow, not proof that the final garment fit perfectly, that a purchase or return was completed, or that the assistant achieved a measured performance improvement. Serena is a configured AI assistant; the underlying model and response rendering are supplied by the host platform.

[Back to Serena's README](../README.md)
