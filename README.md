# US Healthcare Payer: Prior Authorization Redesign with AI

**How should a mid-size Medicare Advantage plan meet the 2026-27 CMS prior authorization rules and cut provider burden, while lowering cost and keeping a physician on every denial?**

## The answer

Redesign the process in three moves, in this order: eliminate approvals that are almost always granted, simplify how requests arrive, and only then automate with AI that may approve but never deny. For an illustrative 500,000-member plan built from public benchmarks, the base case shows:

| Result | Base case |
|---|---|
| Requests that no longer need a nurse | **45%** (15% eliminated, then 35% of the rest approved by AI) |
| Average standard decision time | **3.0 days to 1.3 days**, well inside the 7-day CMS limit |
| Net plan saving | **About $9.3M a year**, 32% of prior authorization admin cost, payback in about 5 months |
| Provider side | About $2.1M a year in transaction cost and 41,000 practice-staff hours saved |

Compliance and provider experience are the reason to act. The saving makes the programme pay for itself.

## Why now

- **CMS-0057-F:** from 1 January 2026, decisions within 7 days (standard) and 72 hours (expedited), a specific reason for every denial and public metrics. A FHIR Prior Authorization API is due by 1 January 2027.
- **Provider burden:** physicians report about 40 requests and 13 hours of staff time a week, and 95% say prior authorization delays care (AMA, 2026).
- **Peers are moving:** UnitedHealthcare, Cigna, Humana and Aetna have cut prior authorization scope, and the industry has pledged real-time answers for 80% of complete electronic requests by 2027.

## The process, before and after

**Current state.** Half of the pain sits upstream of any clinical judgement: unclear requirements, fax submission, manual re-keying and cases that pend while the CMS clock runs.

![Current-state process map](images/current_state_map.png)

**Future state.** Clear cases are approved in real time. An AI layer reads, checks completeness and matches clinical criteria. Nurses review AI summaries, and only a physician can deny. Appeal outcomes feed back into the code list and thresholds every month.

![Future-state process map](images/future_state_map.png)

## Safeguards

- The AI layer has **no deny output**. A physician signs every adverse decision, as 42 CFR 422.566 requires.
- Auto-approval only for services on an approved list, with all criteria met and confidence of 0.95 or more. Post-acute care is never auto-approved in the pilot.
- **Safety break-even:** the saving is lost only if more than 1.8% of auto-approvals are cases a physician would deny. The pilot stops at 1.0%.
- Monthly fairness and drift checks, and a full audit trail on every decision.

## What is in this repository

| File | What it is |
|---|---|
| [Executive summary (PDF)](Prior_Authorization_Executive_Summary.pdf) | Five-slide executive cut: the answer, why now, where the time goes, the redesign, and the business case with the decision needed |
| [Deck (PDF)](Prior_Authorization_Redesign_Deck.pdf) | 13 slides: answer, three moves, why now, industry scan, current and future process maps, elimination rule, AI design, business case, governance, 90-day pilot and sources |
| [Deck (PowerPoint)](Prior_Authorization_Redesign_Deck.pptx) | Editable version of the deck |
| [Business case model (Excel)](Prior_Authorization_Business_Case_Model.xlsx) | Inputs, service portfolio, cost model, provider view, compliance clocks, safety check, sensitivity, low/base/high scenarios and industry benchmarks |

## Approach

- Mapped the current process across member, provider, intake, nurse, medical director and appeals, and tagged eight pain points.
- Set an elimination rule from break-even economics: checking a service only pays if its denial rate exceeds about 6.8%.
- Designed each AI step with its data, confidence threshold and human role.
- Built the business case from six drivers anchored to KFF, CAQH, AMA, BLS and CMS data, with low, base and high scenarios.
- Planned a 90-day regional pilot with a control region and a go or no-go gate at day 60.

---

Independent project, 2026. The plan is illustrative and built from public benchmarks. No client data is used.
