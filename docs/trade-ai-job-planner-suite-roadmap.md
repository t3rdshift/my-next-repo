# Trade AI Job Planner — Suite Roadmap

**Companion to:** Business DNA document (wins on conflict) → Session #5 Handoff (Defect Report Build) → this file.
**Scope:** How the three reports fit together, what to build in what order, and the gates that decide what happens after Report #1.
**Status of Report #1 (Defect Report):** 10-block prompt LOCKED, homework shipped. Not yet spec'd or built.

> **Governing constraint (from Handoff §7):** The multi-product question was *deliberately parked* — "Revisit ONLY after first product is live and earning, with real usage data, not as a pre-planned roadmap." This roadmap respects that. Everything **after Gate 1 is provisional** and gets decided with real usage data, not pre-committed here. The value of this document is the *spine and the gate*, not a fake-certain three-product march.

---

## 1. The through-line: one engine, three reports

The three reports are not three products. They are **three moments in one job**, run on **one shared engine**.

| | **Job Scope Report** | **Defect Report** ✅ built (prompt) | **Final Report** |
|---|---|---|---|
| **When** | Before / front of job | During / diagnostic | After / closeout |
| **Question it answers** | "What's the work, what will it take?" | "What's wrong, what did I do about it?" | "What got done, here's the proof" |
| **Direction** | Forward-looking (plan/estimate) | Reactive (find → fix → verify) | Backward-looking (aggregate → sign off) |
| **Core structure** | Scope items + Bill of Materials + method/sequence | Symptom → Cause → Test → Fix → Verify | Composed from Scope + all Defect Reports on the job |
| **Build difficulty** | Medium | Highest (built first on purpose) | Lowest (mostly aggregation) |

**Why Defect Report was the right one to build first:** it has the richest, most differentiated logic (the five-step loop, the three help-branches, safety-first escalation, no-fabrication rule, evidence/EXIF tagging). If that engine works and tradesmen *trust* it, Reports #2 and #3 are lighter variations on the same machine. You proved the engine on the hardest case. Keep that logic.

**The key architectural insight:** the **Final Report is largely an aggregation** of the Job Scope + every Defect Report generated during the job. That means:
- It should be built **last** and will be the **cheapest** — *if* the earlier reports emit **structured data**, not just text.
- Conversely: how you store the Defect Report's output *today* determines whether the Final Report is cheap or a rebuild *later*. (See §5, decision D1.)

---

## 2. The shared engine (build once, reuse three times)

Everything below is a suite-level asset. Built well for the Defect Report, it carries #2 and #3 almost for free. Built as a one-off, it gets rebuilt twice. This is where the leverage is.

1. **Trade-terminology dictionary** — seeded + personally verified for electrical/mechanical first; other trades added and verified individually before shipping, never assumed. *(Compounding asset: each verified trade = a new addressable segment.)*
2. **No-fabrication rule** + the `[Not yet documented]` pattern — safety/liability core, identical across all three reports.
3. **Hybrid input pipeline** — text / voice / photo, any combination. "Speak it before you write it."
4. **Evidence handling** — photo attaches tagged to the field it supports, with EXIF timestamp/location validation. Not a photo dump.
5. **Classification dropdowns** — fixed fields (Asset Type, Severity) for speed + zero error.
6. **The 10-block prompt method itself** — the reusable *authoring* method for building Reports #2 and #3. This is L.A.'s repeatable IP.
7. **Multiplier UX** — generate 3 variations, tradesman picks the one that reads most naturally.
8. **Fixed structure + adaptive terminology** — structure never changes; terminology adapts to the trade.
9. **Structured output / data model** — reports emit fielded data, so the Final Report can compose them and usage can be measured.

---

## 3. Phased roadmap

### Phase 0 — Defect Report to *live and earning* (NOW → Gate 1)

This is the whole near-term roadmap. Reports #2 and #3 do not start here.

- **0.1 — Spec sheet** (the other parked open loop from §8): user journey (<5 min on-site), field-by-field behavior, the three help-branches as an explicit decision tree, safety-escalation triggers, photo/EXIF rules, the `[Not yet documented]` behavior. *This is the bridge from locked prompt → buildable/usable.*
- **0.2 — Build the MVP.** De-risk by input mode: **text-first** (proves the five-step structuring + no-fabrication), then **voice** (matches the real habit), then **photo/EXIF** (heaviest, and Computer-Vision audit is a stretch feature — see §4). Don't block v1 on vision.
- **0.3 — First real users** + the week-one manual and video (also a §8 open loop). Get it in the hands of actual tradesmen on actual jobs.
- **0.4 — Instrument for usage data** (this is what unlocks Gate 1): which fields get used, where the help-branches fire, terminology gaps hit, time-to-complete vs the <5-min target, and whether they *stand behind it / hand it off*.

### 🚪 GATE 1 — "Live and earning" (the parked-decision unlock)

Do **not** sequence Report #2 until these are true. This is the gate §7 refers to.

- [ ] Defect Report shipped and usable by a real tradesman, unassisted, on a real job.
- [ ] Repeat use by more than one tradesman (retention, not just trials).
- [ ] At least one person paying, or unambiguous willingness to pay.
- [ ] Real usage data in hand on the 0.4 metrics.
- [ ] Known failure modes surfaced and understood.

**Only after Gate 1** do the parked questions reopen: multi-product vs. trade-split, which report is genuinely #2, and the monetization model — all decided *with data*, not guessed here.

### Phase 1 — Report #2 (post-Gate-1, provisional: likely **Job Scope Report**)

Default assumption is Job Scope Report (the front of the job, ties to the parked **Logistics Estimator** / Bill-of-Materials role). But **hold this loosely** — Gate 1 data might say the highest-value #2 is actually a *deeper Defect Report v2*, or the Final Report if users are already improvising job-record aggregation. Decide with signal.

### Phase 2 — Report #3 (**Final Report**, build last)

Aggregation/closeout. Cheapest to build *if* §5-D1 (structured output) was honored from Phase 0. Composes Scope + all Defect Reports into a signed-off completion record.

### Continuous streams (run alongside all phases)

- **Terminology dictionary expansion** — electrical/mechanical → next trades, each verified individually before shipping.
- **Engine hardening** — the shared components in §2, improved from real usage.
- **Parked AI roles, gated by risk** (see §4).

---

## 4. Parked AI roles — sequenced by risk, not excitement

From Handoff §7. Each folds into the fuller product spec later, *with its own risk rules*:

| Role | Status | When |
|---|---|---|
| Linguistic Translator (terminology normalization) | Partly in prompt already | Now (part of the engine) |
| Safety Guardrail (safety-first branch) | In prompt already | Now (part of the engine) |
| Logistics Estimator (Bill of Materials + fix sequence) | New | With Report #2 (Job Scope) — natural home |
| Computer Vision Analyst (photo-vs-text evidence audit) | `[UNCERTAIN]` — needs a vision-capable model | **Stretch, not v1.** Don't block Phase 0 on it. |
| Regulatory Fact-Checker (auto code-citation) | **HIGH RISK** | **Latest / most cautious.** Cite a code section only when sourced + verified; otherwise "possible compliance issue — verify against local code." No invented citations, ever. |

---

## 5. Open decisions that actually gate the build

Pulled from §7. Two of these are safe to defer; **one should be defaulted now** because it's cheap to capture and expensive to retrofit.

- **D1 — Audit trail (framed as "decide later," but partially time-sensitive).** Question: do the AI's questions/options land in the report, or only the outcome? *Displaying* it can be decided late (current lean: clean, outcome-only). But *capturing* it is a data-model decision — and because the **Final Report aggregates**, retrofitting a trail you never stored is expensive. **Recommendation: default to capturing the trail in data now (cheap), decide whether to display it later (reversible).** Don't discard what you can't cheaply recreate.
- **D2 — Multi-product vs. trade-split.** Deliberately parked to post-Gate-1. Keep it parked.
- **D3 — Monetization model** (per-report vs. per-seat vs. subscription). Defer to Gate-1 usage data. GTM wedge is already clear: L.A.'s 30-yr trade / 25-yr electrician / 12-yr BNSF credibility + the @AIinYourLife audience.

---

## 6. Immediate next steps

1. **Fold in Session #5 outcomes:** Amplify AI Session #5 with Eric T. (Fri July 10) took the locked 10-block prompt + Skills into the first Amplifier (Strategy + Personal Leverage). Capture anything from that session that changes a decision here — if nothing conflicts, this roadmap stands as written.
2. ~~Write the Defect Report spec sheet (Phase 0.1)~~ ✅ **Done** — see `docs/defect-report-spec-sheet.md`, the bridge from locked prompt to buildable/usable.
3. **Make the D1 call** (default: capture the audit trail in data, decide display later) before any build starts. The spec sheet (§8) already assumes the default — confirm or override.
4. **Hold the line** on the locked audience and the no-fabrication rule as the engine gets real.
5. **Next build step:** Phase 0.2 — text-first MVP of the Defect Report.

---

*This roadmap is subordinate to the Business DNA document and the Session #5 Handoff. It plans the suite's shape and gates; it does not reopen any locked decision.*
