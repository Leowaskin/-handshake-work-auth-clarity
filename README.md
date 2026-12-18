# Work Authorization Clarity — a Handshake prototype

**Prototype with made-up data.** All students, employers, and listings in this project are invented.

## What this prototype does

Handshake shows many international students a warning on job pages: *"Your work authorization does not match what is requested for this job."* The warning doesn't say why, whether the student is actually eligible, or what to do next — so eligible students skip roles they could take, and ineligible ones can't tell a hard restriction from a routine authorization step.

This prototype replaces that single warning with a clear eligibility explainer on the job page, for a made-up F-1 student ("Maya Chen"):

- **On-campus job at her school** → "You're eligible — no extra authorization needed," with the reason (F-1 status covers on-campus work) and the one follow-up step if hired.
- **Off-campus internship** → "You can apply — this role needs CPT before you start," with the CPT sequence (apply → offer → internship course → updated I-20 → start).
- **Citizenship-required posting** → "This posting requires U.S. citizenship," stated plainly, with the Apply button disabled and a preference to hide such roles.

Each state has a "Why am I seeing this?" expander that explains what Handshake compared and why. A toggle shows today's warning ("before") next to the explainer ("after").

## How to run it

Open `index.html` in any browser — it's a single self-contained file with no build step and no network calls. Or visit the live link in the project description.

## AI tools used, and my rules for working with an AI agent

I built this with an AI coding assistant (Muse). My rules:

1. The problem and the product decisions are mine — I picked the work-authorization warning because I hit it myself as an F-1 student applying to an on-campus role.
2. Every eligibility claim in the copy must be accurate for F-1 students; I reviewed each scenario's wording against how on-campus employment and CPT actually work.
3. The agent writes code; I verify behavior by clicking through every state before anything is published.

**One AI output I changed:** the first draft of the explainer used a single generic message ("You may need authorization for this role") for all three scenarios. I threw that out — the whole point is that the three cases are different (eligible now / eligible with CPT later / not eligible), so I had the agent split it into three distinct verdicts with different colors, steps, and Apply-button behavior. A single hedged message would have recreated the exact problem the prototype is fixing.

## One code choice, and why

All scenario content lives in one `SCENARIOS` object, and a single `render()` function paints the page from it. The three eligibility states differ only in data (verdict, steps, explanation, button state), not in layout — so one render path guarantees the page structure stays identical across states, which is also how the real feature would be built: one explainer component, driven by an eligibility result.

## Assumptions

- The eligibility logic is hard-coded for the demo (fake responses): a real version would compute it from the student's visa type, school, and the posting's requirements.
- CPT wording is simplified to the common path (internship course + updated I-20); schools vary, and the real UI should link to the student's own international office.
- "Hide citizenship-restricted roles" is shown as a suggested preference, not implemented as a settings page — one flow, per the brief.
