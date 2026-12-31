# WardFault

**Crash-test hospital software before it reaches a real patient.**

WardFault is an open-source hospital failure simulator. It deliberately injects faults into everyday hospital workflows — patient records, medication orders, lab results, bed allocation, billing — and shows whether the system's safeguards catch the fault, and what the correct recovery is when they don't.

Every patient, staff member, record and amount in WardFault is fictional. No real data is used, ever.

## Why this exists

A patient file opened for the wrong person. A dose entered as 50 mg instead of 5 mg. A critical lab result attached to a file with a nearly identical name. The last ICU bed promised to two patients. A card charged twice because a payment timed out and was retried.

These failures happen in hospitals in every country. They cannot be tested on real patients, and developers building hospital software have no shared, safe place to reproduce them. WardFault is that place: a flight simulator for hospital software.

## Try it (30 seconds, no install)

Open `index.html` in any browser. That's it — no build step, no server, no dependencies.

1. Pick a scenario and press **Run simulation**.
2. With **Safeguards ON**, watch the fault get caught and see the recovery steps.
3. Turn **Safeguards OFF** and run it again to see the harm the safeguard prevents.

### Scenarios in this release

| # | Scenario | Department | Safeguard demonstrated |
|---|----------|-----------|------------------------|
| 1 | Patient file mix-up | Patient Records | Wristband/MRN identity check |
| 2 | Wrong medication dose (10×) | Pharmacy | Dose-range validation with hard stop |
| 3 | Lab report on the wrong patient | Laboratory | Barcode/MRN match on result upload |
| 4 | Bed double-booking | Admissions | Optimistic locking on bed assignment |
| 5 | Double billing charge | Billing | Idempotency keys on payments |

## What WardFault is — and is not

- ✅ A testing and education tool for developers, students, and hospital IT teams.
- ✅ 100% synthetic data. Safe to run anywhere.
- ❌ **Not** a medical device. Never use it for real patient care, diagnosis, or treatment decisions.
- ❌ Not a hospital management system. It simulates *failures*, not daily operations.

## Roadmap

- **v0.2** — Scenarios as data files (JSON) + authoring guide, so anyone can add a case without touching engine code.
- **v0.3** — More failure modes: ignored allergy alerts, duplicate registrations, offline sync conflicts, blood-unit mismatch checks.
- **v0.4** — Test harness: run the scenario suite against an external system via API, get a pass/fail safety report.
- **v0.5** — Chaos mode: random faults during a simulated hospital day, scored by harm prevented.
- **v1.0** — Translated scenarios, documented architecture decisions, sample integrations.

See [PLAN.md](PLAN.md) for the full plan.

## Contributing

WardFault grows the way the best open-source projects do: one small, clear contribution at a time.

- **New here?** Adding one scenario is the perfect first contribution — see [CONTRIBUTING.md](CONTRIBUTING.md).
- **Have an idea?** Open a discussion: *"Which hospital failure should we simulate next?"*
- **Found a bug or an unrealistic step?** Open an issue — clinical and operational realism matters, and corrections from healthcare professionals are especially welcome.

Contributors who stay active are invited to own an area of the project (scenarios, engine, docs, translations) and join the maintainer pathway.

## License

MIT — free to use, modify, and share, with attribution. (License file to be added when the repository is created.)
