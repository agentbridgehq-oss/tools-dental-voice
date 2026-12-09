# Dental Voice Agent — Missed Call Recovery

Shows a dental practice what unanswered calls cost per month, and what an AI receptionist would change.

Single file: `index.html`. No build step, no dependencies, no backend, no tracking.

## What you enter

| Input | Meaning |
|-------|---------|
| Inbound calls per month | Total calls the practice receives |
| Average patient lifetime value | Revenue per patient over their time at the practice |
| Missed call rate | Percentage of calls nobody answers |
| Front desk hourly cost | What reception cover costs per hour |

## What you get back

- Missed calls per month
- Recoverable calls, using a **35% recovery assumption stated on the page**
- Recoverable revenue per month
- Receptionist cost per month (`hourly × 160 hours`)
- Voice agent cost per month (`calls × $0.40`)
- Net monthly difference, plus a short action list

## Features

- Instant calculation with a short loading state, no page reload.
- Every field auto-saves to `localStorage`; **Reset defaults** restores the starting numbers.
- **Download Free Summary** builds a plain-text report in the browser and saves it locally. No email, no upload, no payment.
- Results scroll into view after calculating.
- Mobile-first layout, works down to 390px.

## Run it

Open `index.html`. That is it.

## Honest limits

- The 35% recovery rate and the $0.40 per-call agent cost are **editable assumptions**, not measured results or published benchmarks. The page says so.
- Lifetime value is supplied by the visitor; the tool does not claim a typical practice value.
- There is no paid tier and no checkout. An earlier $9 PDF button was removed because it was a dead end with no payment provider behind it.
- Not financial or clinical advice.
