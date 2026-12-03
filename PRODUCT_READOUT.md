# Product Readout — Swiggy Mobile Web Landing Page & Checkout Optimization

## Project framing

This is a focused product UX prototype, separate from the broader **Swiggy Digital Marketing & CRO Audit**. Its centre of gravity is the mobile screen experience: entry, campaign message continuity, cart price transparency, address entry and payment handoff.

**Data status:** All rates, traffic volumes, prices, performance metrics, sample sizes and projected outcomes are illustrative assumptions. The screens are conceptual and do not claim to reproduce Swiggy's current live interface. No proposed change has been deployed or tested.

## Problem statement

A mobile-web customer should be able to understand three things quickly:

1. Is this service available at my location, and what is relevant to me?
2. What offer or menu did I arrive for?
3. What is the complete amount I will pay, and how can I complete checkout?

The prototype explores ways to reduce uncertainty and unnecessary effort at these decision points.

## Prototype walkthrough

| Screen area | Control concept | Proposed direction | UX principle |
|---|---|---|---|
| Entry | Location step and prominent app prompt | Easier location discovery and compact dismissible app prompt | Reduce interruption |
| Campaign | Generic landing content | Campaign-matched offer header | Maintain message continuity |
| Cart | Coupon/fees less visible until later | Show subtotal, charges, discount and final payable total | Price transparency |
| Address | Longer manual entry | Simpler address selection concept | Reduce input effort |
| Payment | Generic payment step | Clear UPI continuation action | Reduce checkout friction |

The sample address and ₹199 + ₹34 − ₹75 = ₹158 payable example are illustrative interface content, not live offers or actual Swiggy pricing.

## Key design decisions

- Keep the primary food-ordering action visually clear.
- Avoid blocking menu discovery with a large app-install prompt.
- Carry campaign context into the landing experience.
- Show the complete payable amount before the final payment step.
- Make address and payment actions easier to understand and complete.
- Preserve accessibility, readable contrast, keyboard operation and clear error states in a production implementation.

## Scenario model

The prototype uses the following assumptions:

- Monthly sessions: 11.24 million.
- Baseline CVR: 2.10%.
- Adjustable target CVR: 2.10%–3.20%.
- Example target CVR: 2.90%.
- Assumed AOV: ₹340.

At 2.90% CVR, the simple scenario calculation is:

- Baseline orders = 11.24M × 2.10% = 236,040.
- Target orders = 11.24M × 2.90% = 325,960.
- Incremental orders = 89,920.
- Incremental GMV = 89,920 × ₹340 = ₹3.057 crore.

These are modelled outputs, not measured outcomes. Incremental GMV is not profit and does not account for variable costs, discounts, refunds or cannibalisation.

## Experiment proposal

| Test | Hypothesis | Primary metric | Guardrail |
|---|---|---|---|
| Compact app prompt | Less interruption increases menu discovery | Landing-to-menu rate | App installs / web-to-app migration |
| Campaign-matched header | Message continuity increases relevant engagement | Offer click-through / menu view | Bounce and order quality |
| Upfront payable breakdown | Clear fees and discounts improve cart progression | Cart-to-checkout rate | Contribution margin/order |
| Simplified address | Lower input effort improves checkout completion | Address completion | Delivery address error rate |
| UPI handoff | Clear payment action improves payment success | Payment success rate | Payment failures and refunds |

A real experiment should define the eligible population, randomise users, set a primary outcome and guardrails before launch, calculate sample size from real baseline data, and run long enough to cover relevant day-of-week patterns.

## What to validate before shipping

- Usability-test the wireframe on representative mobile devices.
- Check responsive behaviour, accessibility, touch-target size and keyboard/screen-reader support.
- Confirm location permissions and fallback behaviour.
- Verify offer eligibility, expiry, stacking and abuse controls.
- Display all mandatory charges and taxes accurately.
- Instrument funnel events and validate event deduplication.
- Review payment-provider requirements, error handling and refund states.

## Limitations

- This is a front-end concept, not a production-ready integration.
- No backend, real location service, live menu, coupon engine, address API or payment gateway is connected.
- The before/after screens are illustrative concepts.
- The scenario model uses assumptions and does not demonstrate causal lift.
- A production build would require engineering, legal, security, accessibility and operations review.

## Interview-ready explanation

"I built a focused mobile-web UX prototype for a food-ordering journey. It lets a reviewer switch between a control concept and a proposed variant, explore a conversion scenario, and review an A/B test plan. I focused on campaign continuity, price transparency, location and checkout effort. The prototype is front-end only and uses illustrative assumptions, so I would validate the design with usability testing and first-party funnel data before claiming any conversion impact."
