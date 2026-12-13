> **Last updated:** 2026-12-04
> **Owner:** Rae (Product Manager)
> **Status:** Draft — follow-on to ScriptARC on CCD; sites, ARR and effort to be defined

# Business Case — ScriptARC on Xumi Dispense

**Source:** Product-owner clarification. The CCD build of ScriptARC (ADO User Story 30079) can be repurposed for Xumi once it is complete. See the [ScriptARC on CCD business case](../project-scriptarc-ccd/business-case-scriptarc-ccd.md) for the shared ARR baseline. No Xumi site or ARR data has been supplied yet.

---

## Strategy & Objective

Extend ScriptARC to Xumi Dispense by reusing the CCD build, so Xumi sites can adopt ScriptARC and Corum earns licence and support revenue from them without a second full development effort.

---

## Situation

ScriptARC is used by 44 sites today ($28,460.16 ARR, about $646.82 per site) and is being brought to CCD under ADO 30079; development is mostly done and pending QA. It is not available on Xumi Dispense. How many Xumi sites want it, and how much of the CCD build carries over, are [To be defined].

---

## Solution

Once the CCD implementation is released, repurpose it for Xumi Dispense. Scope, integration differences between CCD and Xumi Dispense, and the reusable share of the build are [To be defined] and need an engineering assessment.

---

## Customer / Market

**Target customer:** Xumi Dispense sites that want ScriptARC. Planning assumption: 20 sites (not yet validated); names are [To be defined].

**Scale / risk if not done:** Planning assumption of 20 sites, not yet validated. At the portfolio average of $646.82 ARR per site (existing range $577.32–$769.80), that is an estimated **$12,936 ARR** ($1,078 per month), range $11,546–$15,396.

**Alternatives customers have:** [To be defined].

---

## Market Validation

- No Xumi-specific demand evidence is captured yet. Gather the number of interested Xumi sites and any written interest before committing Phase 2 effort.
- ScriptARC's 44 existing paying sites support the pricing assumption.

---

## Strategic Alignment

- Reuses one build across CCD and Xumi Dispense, improving return on the ADO 30079 investment.
- Brings ScriptARC to a wider part of the Dispense customer base.

---

## Challenges / Risks

- Depends on the CCD build completing QA and release first; any delay moves this work.
- The CCD build may not reuse cleanly on Xumi Dispense; integration differences are unassessed.
- Demand is unvalidated, so ARR may be much lower than any illustration above.
- Developer availability after Pierre completes the CCD work is [To be confirmed].

---

## Development Effort / Cost

**Confidence:** Low — no assessment has been done.

| Phase | Scope | Effort | Notes |
|---|---|---|---|
| Prerequisite | Complete and release ScriptARC on CCD (ADO 30079) | ~1 week remaining development plus QA | Tracked in the CCD business case |
| Phase 1 | Assess reuse and scope for Xumi Dispense | [To be defined] | Engineering assessment |
| Phase 2 | Repurpose, QA and release to Xumi sites | [To be defined] | Estimate after assessment |

---

## Value / Benefit

**Confidence:** Low — site demand and effort are not yet known.

Estimated $12,936 ARR ($1,078 per month) from an assumed 20 Xumi sites at the existing per-site average, with lower build cost than a fresh integration. Revise once interested sites are confirmed.

---

## Key Success Metrics

- Xumi sites live on ScriptARC: target 20 (assumption, to be validated).
- Xumi ARR: target about $12,936, benchmarked at $646.82 per site.
- Share of the CCD build reused: target [To be defined].

---

## Next Steps

- Product Management (Rae) — confirm interested Xumi sites and any written interest — due date [To be defined].
- Engineering [owner to be assigned] — assess reuse of the CCD build for Xumi Dispense and estimate effort — due date: after CCD release.
- Product Management — update this case with site count, ARR and effort, then request a go/no-go — due date [To be defined].

---

## Overall Assessment

**Neutral**

The opportunity is plausible and cheap if the CCD build reuses well, but there is no Xumi demand or effort data yet. Proceed to the reuse assessment after CCD release, and confirm interested sites before committing development. Revisit the verdict to Positive once site count and estimate are known.
