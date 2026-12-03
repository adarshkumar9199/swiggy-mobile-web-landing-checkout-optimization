# Swiggy Mobile Web Landing Page & Checkout Optimization

**Portfolio area:** Product Growth, UX/CRO and Experimentation  
**Project type:** Independent front-end prototype  
**Surface studied:** Swiggy mobile web (m.swiggy.com)

## Project overview

This is a focused mobile UX prototype exploring how a food-ordering landing page and checkout journey could reduce uncertainty and unnecessary effort. It is deliberately separate from the broader **Swiggy Digital Marketing & CRO Audit** project.

The prototype focuses on four connected design questions:
1. Can a customer discover the menu without unnecessary entry interruption?
2. Does the landing page continue the campaign or offer message?
3. Can the customer understand the complete payable amount before checkout?
4. Can address and payment steps be made easier to complete?

## Explore the project

- [Open interactive mobile prototype](index.html)
- [Read product insights and experiment plan](PRODUCT_READOUT.md)

## Interactive features

- Toggle between a conceptual control screen and a proposed variant.
- Review UX notes explaining the design changes.
- Adjust a target CVR slider to explore modelled incremental orders and GMV.
- Review a proposed A/B testing matrix with primary metrics and guardrails.

## Scenario assumptions — not Swiggy internal data

The calculator uses 11.24 million assumed monthly sessions, a 2.10% assumed baseline CVR, an adjustable target CVR and an assumed ₹340 average order value. At a 2.90% target CVR, the scenario produces 89,920 incremental orders and approximately ₹3.06 crore incremental GMV per month.

These are illustrative calculations, not measured conversion lift or actual Swiggy business outcomes. GMV is not profit. The example address, offer and payable amount in the wireframe are fictional interface content, not live Swiggy pricing or promotions.

## Files

| File | Purpose |
|---|---|
| index.html | Responsive front-end prototype with before/after toggle, scenario slider and experiment matrix |
| PRODUCT_READOUT.md | UX rationale, design decisions, scenario maths, experiment plan, limitations and interview explanation |\n| data/prototype_assumptions.csv | Structured scenario inputs and fictional wireframe values with explicit status labels |\n| data/experiment_plan.csv | Structured UX experiment hypotheses, metrics and guardrails |

## Tech used

- HTML
- CSS
- Vanilla JavaScript

## Limitations and disclaimer

This is an independent educational project and is not commissioned by, affiliated with or endorsed by Swiggy. The control screen is conceptual and does not claim to reproduce the live product. The proposed variant is not deployed. No backend, live menu, location API, coupon service, address API or payment gateway is connected. All figures are illustrative assumptions and no experiment has been conducted. A real release would require usability testing, accessibility checks, first-party analytics, engineering and operational validation.
