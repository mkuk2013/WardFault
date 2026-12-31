# WardFault — Project Plan

## Name decision (checked 31 Dec 2026)
- **MediSim** — taken: 107 GitHub repositories with this name, including an established EHR-simulation research project. Rejected.
- **CareSim** — taken: 31 GitHub repositories, plus existing social-care simulation models. Rejected.
- **WardSim / HospitalSim** — taken by existing open-source hospital simulators. Rejected.
- **WardFault** — **0 GitHub repositories** with this name at check time (GitHub API search, `in:name`). Chosen. It says exactly what the project does: inject faults into a hospital ward's systems and see whether the system catches them.
- Repository not created yet — name reserved by decision only, pending Mukesh's go-ahead.

## The problem
Every hospital in the world runs software for patient records, medication orders, lab results, bed allocation and billing. When that software fails in a small way, the consequences are not small:

- Two patients' files get mixed up, and treatment follows the wrong record.
- A medication dose is entered or calculated incorrectly.
- A lab report is delayed, or attached to the wrong patient.
- The same bed is booked for two patients at once.
- A patient is charged twice for the same service.

Hospitals cannot test these failures on real patients. Developers building hospital software have no safe, shared place to reproduce them either. Each team discovers the same failure modes alone, sometimes in production.

## The idea
WardFault is an open-source **hospital failure simulator**: a safe sandbox with entirely fictional patients where a failure is deliberately injected into a hospital workflow, and the system under test must detect it and recover correctly.

For every scenario WardFault shows three things:
1. **What went wrong** — the injected fault, step by step.
2. **Caught or missed** — whether the safeguard detected it before harm.
3. **Correct recovery** — the exact steps that restore a safe state.

Think of it as a flight simulator, but for hospital software instead of pilots.

## Why worldwide
Patient-record mix-ups, dose errors, lost lab results, bed shortages and billing errors happen in every country, in large hospitals and small clinics alike. The workflows are universal even when languages and regulations differ, so scenarios written once can be reused and translated everywhere. All data is synthetic — no real patient information ever enters the system.

## Who it is for
- Developers building hospital/clinic software who want failure cases to test against.
- Students learning health informatics or software testing.
- Hospital IT teams training staff on what good safeguards look like.
- Open-source contributors who want a meaningful, well-scoped project.

## Version 1 (this release)
A zero-install web demo (`index.html`, no build step) with five scenarios:
1. Patient file mix-up
2. Wrong medication dose
3. Lab report attached to the wrong patient / delayed
4. Bed double-booking
5. Double billing charge

Each scenario can be run with safeguards **ON** (fault is caught, recovery shown) or **OFF** (fault reaches the patient/bill, harm shown), so the value of each safeguard is visible, not just claimed.

## Roadmap
- **v0.2 — Scenario format:** scenarios as data files (JSON) so contributors add cases without touching engine code; a scenario authoring guide.
- **v0.3 — More failure modes:** allergy alert ignored, duplicate patient registration, discharge summary sent to wrong family, appointment double-booking, blood-unit mismatch check, offline mode sync conflict.
- **v0.4 — Test harness:** run the same scenario suite against an external hospital system via API and produce a pass/fail safety report.
- **v0.5 — Chaos mode:** random faults at random times during a simulated hospital day; score = harm prevented.
- **v1.0 — Community release:** translated scenarios, contributor leaderboard, documented architecture decisions (ADRs), sample integrations in JavaScript/Python/PHP.

## How contributors will be brought in (FinSim playbook)
1. **Small, clear first tasks:** every scenario is a self-contained unit; "add one scenario" is a perfect first pull request. Label them `good first issue`.
2. **Discussions before code:** weekly discussion topics ("Which hospital failure should we simulate next?") so people shape the project, not just patch it.
3. **Fast, kind reviews:** reply to every issue/PR quickly; thank contributors publicly in release notes.
4. **Visible progress:** monthly summary post with numbers (scenarios, contributors, merged PRs) — momentum attracts momentum.
5. **Ownership paths:** active contributors are invited to own an area (scenarios, engine, docs, translations) — the maintainer pathway that made FinSim grow.
6. **Zero-setup contribution:** the demo runs by opening one HTML file; nobody needs Docker or a database to make their first contribution.

## Safety and honesty rules
- Synthetic data only. Never real patient data, names, or records.
- WardFault is a testing/education tool. It is **not** a medical device and must never be used for real patient care, diagnosis, or treatment decisions.
- No claim of being "the first" hospital simulator — others exist. WardFault's distinction is its focus: **failure injection and recovery verification** for hospital *software workflows*, in a form anyone can run and extend.
