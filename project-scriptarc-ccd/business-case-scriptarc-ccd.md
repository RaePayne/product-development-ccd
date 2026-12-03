> **Last updated:** 2026-12-04
> **Owner:** Rae (Product Manager)
> **Status:** Draft — development nearly complete; QA, site commitments and Xumi scope to be confirmed

# Business Case — ScriptARC on CCD

**Source:** ADO User Story 30079 (ScriptARC - initial CCD implementation) and product-owner clarification. ARR figures come from the supplied ScriptARC customer dashboard (44 sites, $28,460.16 ARR, plus a 7-site example extract). Per-site ARR for the new sites is an estimate, not a contracted figure.

---

## Strategy & Objective

Make ScriptARC available on CCD so the 8 CCD sites waiting for it can adopt it, and so Corum earns ScriptARC licence and support revenue from those sites. Most development is already complete, so this is a low-cost way to grow ScriptARC revenue and to give CCD parity with the sites already using ScriptARC.

---

## Situation

ScriptARC is used by 44 sites today, generating $28,460.16 ARR (about $646.82 per site). It is not yet available on CCD. Eight CCD sites are waiting for it. Development under ADO 30079 is mostly done and awaiting QA; Pierre has about 1 week of development left. [Why ScriptARC is not yet available on CCD, and the current QA status, are to be confirmed.]

---

## Solution

Finish the initial CCD implementation of ScriptARC (ADO 30079): complete the remaining development, pass QA, then release to the 8 waiting sites. Once delivered, repurpose the build for Xumi as a follow-on. The functional scope and integration approach are held in the ADO story and are [To be defined] here.

---

## Customer / Market

**Target customer:** CCD sites that want ScriptARC. Eight are waiting; the names and commitment status of these sites are [To be defined].

**Scale / risk if not done:** Eight sites. At the ScriptARC portfolio average of $646.82 ARR per site, they represent an estimated **$5,175 ARR** (range $4,619–$6,158, using the lowest and highest per-site ARR in the 7-site example extract: $577.32–$769.80). That would add about 18% to current ScriptARC ARR ($28,460.16). Not delivering leaves this revenue unrealised and may frustrate CCD sites that have asked for it.

**Alternatives customers have:** [To be defined] — what these sites do today without ScriptARC, and whether any would move to a competing product, needs confirming.

---

## Market Validation

- Eight CCD sites are waiting for ScriptARC (source: product owner). Named sites and any written commitment are [To be defined].
- ScriptARC is already paid for by 44 sites at a consistent $577.32–$769.80 per site per year (7-site example extract), which supports the pricing assumption.

---

## Strategic Alignment

- Grows recurring revenue from an existing Corum product with little incremental development.
- Extends the Dispense line consistently across CCD, rather than leaving ScriptARC limited to its current sites.
- The build can be repurposed for Xumi, so the investment serves more than one platform.

---

## Challenges / Risks

- QA is still pending; defects found could extend the remaining ~1 week of development. Likelihood and impact are [To be defined].
- Dependent on one developer (Pierre) for the remaining work.
- The 8 sites are waiting but not confirmed as contracted, so the estimated ARR may not be fully realised or may arrive later than expected.
- Per-site ARR is an average from existing sites and may differ for CCD sites (pricing, site size).
- Xumi reuse is an assumption; scope and effort are not yet assessed.

---

## Development Effort / Cost

**Confidence:** Somewhat confident — most development is done and the remainder is estimated by the developer; QA effort is not yet estimated.

| Phase | Scope | Effort | Notes |
|---|---|---|---|
| Phase 1 | Complete ScriptARC initial CCD implementation (ADO 30079), QA and release to the 8 waiting sites | ~1 week remaining development (Pierre); QA effort [To be defined] | Assumes QA finds no major rework |
| Phase 2 | Repurpose the build for Xumi | [To be defined] | Scope and estimate to be assessed after Phase 1 |

---

## Value / Benefit

**Confidence:** Somewhat confident — based on actual per-site ARR from 44 existing sites, but the 8 sites are not yet confirmed as contracted.

Estimated $5,175 ARR from 8 new sites (range $4,619–$6,158), against about 1 week of remaining development plus QA. Further value from Xumi reuse is [To be defined] and is not included in the figures above.

---

## Key Success Metrics

- All 8 waiting sites live on ScriptARC on CCD within [target date to be defined] of QA sign-off.
- ARR from CCD sites of at least $4,619 (8 sites at the lowest per-site ARR in the extract), with a target of about $5,175.
- No critical defects raised against ScriptARC on CCD in the first [period to be defined] after release.
- Xumi scope and estimate agreed after Phase 1.

---

## Next Steps

- Pierre — complete remaining development (~1 week) — due date [To be confirmed].
- QA owner [To be assigned] — complete QA of ADO 30079 and confirm release readiness — due date [To be defined].
- Product Management (Rae) — confirm the 8 sites, their commitment status and expected go-live dates — due date [To be defined].
- Product Management and Engineering — assess scope and estimate for Xumi reuse once Phase 1 is released — due date [To be defined].

---

## Overall Assessment

**Positive**

Most of the development is done, about a week remains, and eight sites are waiting. At the existing ScriptARC average this is an estimated $5,175 ARR for a small remaining cost, with a reusable build for Xumi. The key condition is QA passing without major rework and the 8 sites converting to paid ScriptARC. The risk of inaction is leaving that revenue unrealised and the waiting sites unserved.
