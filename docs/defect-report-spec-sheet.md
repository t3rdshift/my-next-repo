# Defect Report — Product Spec Sheet (v1)

**Phase:** 0.1 (bridge from locked 10-block prompt → buildable/usable product).
**Companion to:** Business DNA doc (wins on conflict) → Session #5 Handoff → Suite Roadmap → this file.
**Source of truth for behavior:** Handoff §5 (locked 10-block prompt). This spec *implements* that prompt; it does not change it.
**Report #:** 1 of the Trade AI Job Planner suite.

> Nothing here reopens a locked decision. Audience, the five-step loop, the no-fabrication rule, and the help-branch priority are all fixed. This document turns them into field behavior, a decision tree, and validation rules a builder can follow.

---

## 1. What the product does (one paragraph)

A tradesman documents a defect he found during inspection, troubleshooting, or repair. He gives rough field input — **text, voice, or photo, in any combination** — and the AI structures it into a clean, scannable Defect Report organized as **Symptom → Cause → Test → Fix → Verify**, in proper trade terminology, in **under 5 minutes on-site**. The AI **never invents a field** he didn't give it. If only the Symptom is present, it *offers help* (safety-first, then report-finishing, then troubleshooting) — it never passively saves a half-empty report and never asserts a cause or fix as fact.

---

## 2. User journey (target: < 5 minutes, on-site)

1. **Open** → new Defect Report.
2. **Pick fixed fields** (dropdowns, ~5 sec): Asset Type, Severity.
3. **Dump the input** any way that's fastest: talk it out, type it rough, snap a photo — or any mix.
4. **AI structures** the narrative into the five fields + Tools/Materials.
5. **Branch check** (only if input is thin — see §5): AI flags safety, offers to finish, or offers troubleshooting.
6. **AI returns 3 variations** (Multiplier) of the structured report.
7. **Tradesman picks one**, optionally tweaks, confirms.
8. **File or hand off** — auto-ID/timestamp/location stamped.

Design rule: steps 2–4 must be fast enough that talking through a defect on the way to the truck produces a filed report. If it feels like paperwork, it failed.

---

## 3. Fields & behavior

Structure is **fixed**; terminology **adapts to the trade**. Missing fields render as `[Not yet documented]` — **never blank, never an inferred guess.**

| Field | Type | Behavior | Validation |
|---|---|---|---|
| **Auto ID / Timestamp / Location** | System | Auto-generated at creation | From device clock/GPS; not user-editable |
| **Asset Type** | Dropdown | Fixed list, seeded per trade (e.g. Electrical — Circuit/Breaker, Panel/Circuit…) | Required. Drives terminology dictionary lookup |
| **Severity** | Dropdown | **Critical / Urgent / Routine** | Required (see §4) |
| **Symptom** | AI-structured, 1–2 sentences | What was observed. The one field that can stand alone → triggers §5 branches | Required to save |
| **Cause** | AI-structured, 1–2 sentences | Suspected root cause | If absent → `[Not yet documented]`. **Never inferred.** |
| **Test** | AI-structured, 1–2 sentences | The reading/check that confirmed the cause | If absent → `[Not yet documented]`. Photo evidence attaches here |
| **Fix** | AI-structured, 1–2 sentences | Remedial action taken | If absent → `[Not yet documented]`. **Never inferred.** |
| **Verify** | AI-structured, 1–2 sentences | The reading/check confirming the fix held | If absent → `[Not yet documented]`. Photo evidence attaches here |
| **Tools/Materials Used** | List | Captured from input; seed for future Bill-of-Materials (Logistics Estimator role) | Optional |

**Output template** (exactly as locked in Handoff §9):
```
Defect Report — [Auto ID / Timestamp / Location]
Asset Type: [dropdown value]
Severity: [dropdown value]
Symptom: [1-2 sentences]
Cause: [1-2 sentences]
Test: [1-2 sentences]
Fix: [1-2 sentences]
Verify: [1-2 sentences]
Tools/Materials Used: [list]
```

---

## 4. Severity matrix

| Level | Meaning | Interaction effect |
|---|---|---|
| **Critical** | Immediate hazard / out of service / unsafe to operate | Pairs most often with a safety-escalation symptom (§5, Branch 1) |
| **Urgent** | Needs prompt attention; degraded but not immediately dangerous | Standard flow |
| **Routine** | Documented, schedule normally | Standard flow |

Severity is the tradesman's call (dropdown). The AI does **not** override it, but a safety-escalation trigger in the Symptom (§5) surfaces regardless of the severity chosen.

---

## 5. The decision tree — what happens when input is thin

When the tradesman submits, the AI evaluates completeness. If Cause/Test/Fix/Verify are present, structure and return (§2 step 6). **If only Symptom (or clearly partial) is present, do NOT passively save.** Run the branches **in this fixed priority order**:

```
                        ┌─────────────────────────────┐
                        │  Symptom submitted / partial │
                        └──────────────┬──────────────┘
                                       │
         ┌─────────────────────────────▼─────────────────────────────┐
         │ BRANCH 1 — SAFETY (checked FIRST, always)                  │
         │ Does the symptom itself signal immediate hazard?           │
         │  triggers: burning smell, active arcing, gas, live exposed │
         │  wire, structural sag  (extend per trade, verified)        │
         └───────────────┬───────────────────────────┬───────────────┘
                    YES  │                            │  NO
       ┌─────────────────▼───────────┐                │
       │ Flag safety BEFORE anything.│                │
       │ Remind general practice     │                │
       │ (de-energize, don't work    │                │
       │ live). NEVER authorize      │                │
       │ "safe to proceed" — that    │                │
       │ call stays with the         │                │
       │ licensed tradesman.         │                │
       └─────────────────┬───────────┘                │
                         then ▼                        ▼
         ┌───────────────────────────────────────────────────────────┐
         │ BRANCH 2 — REPORT HELP                                     │
         │ Does he already know cause/fix but didn't write it?        │
         │  → ask ONE quick follow-up to capture it.                  │
         └───────────────┬───────────────────────────────────────────┘
                         │ still stuck ▼
         ┌───────────────────────────────────────────────────────────┐
         │ BRANCH 3 — TROUBLESHOOTING HELP                            │
         │ Genuinely stuck? Offer a PRIORITIZED checklist of likely   │
         │ causes / next checks for this symptom + asset type.        │
         │ DECISION SUPPORT ONLY. AI never asserts a cause or fix as  │
         │ fact. Tradesman chooses the path.                          │
         └───────────────────────────────────────────────────────────┘
```

**Disclaimer, shown with Branch 1 & 3 output:** *Troubleshooting and safety suggestions are starting points for a qualified tradesman's own judgment — not a substitute for code compliance or safety procedure.*

**Hard rule across all branches:** anything the tradesman doesn't confirm stays `[Not yet documented]`. A branch-3 suggestion he doesn't accept never becomes the report's Cause or Fix.

---

## 6. Input modes & evidence

- **Text / voice / photo, any combination.** Voice is first-class ("speak it before you write it"), not an afterthought.
- **Photo = evidence, not decoration.** A photo **attaches tagged to the specific field it supports — Test or Verify** — not a generic dump.
- **EXIF validation:** timestamp + location checked against the report's creation context. A photo whose EXIF is missing or inconsistent is flagged, not silently trusted.
- **Vision analysis of photo content (photo-vs-text audit)** is the parked *Computer Vision Analyst* role — `[UNCERTAIN]`, needs a vision-capable model. **Stretch feature, not v1.** v1 attaches + EXIF-validates; it does not "read" the photo.

**Build sequence (de-risk by mode):** text → voice → photo/EXIF. Don't block v1 shipping on photo or vision.

---

## 7. The Multiplier (3 variations)

For the same input, generate **3 variations** of the report — different phrasing choices **within the locked terminology and structure** — so the tradesman picks the one that reads most naturally. Variations **must not** change the five-field structure, the severity matrix, or any locked rule. It's wording, not content.

---

## 8. Data model note (implements Roadmap decision D1)

Store the report as **structured fields, not one text blob.** Two reasons:
1. The **Final Report (suite Report #3) aggregates** Defect Reports — only possible if these are queryable data.
2. **Capture the AI's questions/options (the audit trail) in data now**, even though v1 *displays* outcome-only (clean report). Capturing is cheap; retrofitting a trail you never stored is expensive. Display can be toggled on later for liability audits — a reversible decision.

Suggested captured entities: report core fields · severity · asset type · per-field evidence (photo ref + EXIF result) · input mode(s) used · which branch fired · branch-3 suggestions offered vs. accepted · time-to-complete.

---

## 9. Instrumentation (feeds the Gate-1 usage data)

Track from day one — this is what unlocks the suite roadmap's Gate 1:
- Time-to-complete vs. the < 5-min target.
- Which fields get filled vs. left `[Not yet documented]`.
- Where each branch fires (esp. how often safety triggers).
- Terminology gaps hit (asset types / trades not yet in the dictionary).
- Which of the 3 variations gets picked.
- Retention: repeat use per tradesman, and whether reports get handed off / stood behind.

---

## 10. Out of scope for v1 (parked, not forgotten)

- Computer Vision photo-content audit (needs vision model).
- Regulatory Fact-Checker / auto code-citation (**HIGH RISK** — sourced citations only, ever).
- Bill-of-Materials estimator (Logistics Estimator — lands with Report #2, Job Scope).
- Displaying the audit trail (captured now, shown later).
- Other trades' terminology beyond seeded/verified electrical & mechanical (add individually, verified before ship).

---

*This spec implements the locked 10-block prompt. If this document and Handoff §5 ever disagree, §5 wins.*
