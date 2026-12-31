# Contributing to WardFault

Thank you for helping make hospital software safer. Every contribution — a scenario, a correction, a translation, a review — counts.

## The easiest first contribution: add a scenario

Each scenario is a self-contained story with five parts:

1. **Department & title** — e.g. *Pharmacy — Wrong medication dose*.
2. **Summary** — one or two sentences a non-medical reader understands.
3. **Injected fault** — the exact mistake that happens (wrong file, slipped decimal, double-click…).
4. **Two timelines** — what happens with the safeguard ON (fault caught) and OFF (harm occurs), step by step.
5. **Correct recovery** — the concrete steps that restore a safe state.

In this release, scenarios live in the `SCENARIOS` array in `index.html`. Copy an existing entry, change the content, open `index.html` in your browser to test, and submit a pull request.

## Rules that keep WardFault trustworthy

- **Synthetic data only.** Invent every name, ID and amount. Never paste real patient data, screenshots, or records — even anonymized ones.
- **Realistic, not dramatic.** Steps should reflect how hospital systems actually behave. If you work in healthcare and a step is unrealistic, please say so — that feedback is gold.
- **Safeguards must be implementable.** Every "caught" timeline should name a real technique (identity check, range validation, idempotency key, locking, barcode match…), not magic.
- **No medical advice.** WardFault teaches software safety, not treatment. Recovery steps describe system/process actions, not clinical decisions.
- **Plain language.** A student in any country should understand your scenario without a medical dictionary.

## Other ways to help

- **Review scenarios** for realism and clarity.
- **Translate** scenario text into your language.
- **Improve the demo** — accessibility, mobile layout, keyboard support.
- **Propose failure modes** in Discussions before building them, so we can shape them together.

## Pull request checklist

- [ ] Demo still runs by opening `index.html` (no build step added).
- [ ] All data is fictional.
- [ ] Scenario shows fault → caught/missed → recovery.
- [ ] Language is clear and respectful to patients and staff.

## Code of conduct

Be kind. Many contributors are students or first-time open-source participants, and some are healthcare professionals giving scarce time. Review the work, encourage the person.
