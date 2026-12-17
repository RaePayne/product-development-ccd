# My Health Record Security Conformance

> **Brand:** Corum Health Services (CCD)
> **Last updated:** 2026-12-18
> **Owner:** Raelene Payne
> **Status:** Draft
> **ADO:** 68560 (related: 68559, the LOTS equivalent)

## Summary

The Agency requires systems that connect to My Health Record to meet its security conformance profile (DH-4187:2025, v1.0.1). The implementation cut-off is 30 June 2027. The profile has four Mandatory requirements, four Conditional requirements (mandatory only if their condition applies) and a larger set of Recommended requirements that may become mandatory in future releases.

Today CCD stores passwords hashed and has a configurable password auto-log-off, but a codebase scan found no multi-factor authentication (MFA). The Mandatory requirements that touch CCD are: staff sign-in security (session timeout and MFA), a check that CCD depends on no Office templates with Flash, Silverlight or Shockwave content, and a Corum process to notify customers and the Agency when a CCD version reaches end of support.

The solution is to bring CCD to the four Mandatory requirements, confirm which Conditional requirements apply, and declare conformance before 30 June 2027. Pharmacies benefit by keeping their My Health Record connection.

---

## Scope

**In scope:**
- SEC-0081 Session timeout: default of 15 minutes or less, configurable up to 2 hours
- SEC-0271 MFA capability, configurable by the pharmacy, including how often a staff member is asked
- SEC-0020 Confirm CCD uses no Office templates with Flash, Silverlight or Shockwave content
- SEC-0410 End-of-support notification process for customers and the Agency
- Verifying the Conditional requirements (see Assumptions) and recording the result

**Out of scope:**
- Recommended (SHOULD) requirements, for example penetration testing, breached-password checks and OWASP ASVS. The profile does not mandate them.
- LOTS (ADO 68559), handled separately.
- Replacing the existing password rules (length, retry limit, refresh, reuse, complexity).

---

## Works With Existing Product

CCD already has password sign-in with configurable password rules and an auto-log-off setting (system parameters under Password, including `PasswordAutoLogoff`). Passwords are stored hashed. This work extends sign-in; it does not replace it.

What changes: staff sign-in gains an optional second step (MFA), a way to set MFA up for each staff member, and a pharmacy-level setting for how often the second step is asked. Session timeout is checked against the profile limits and adjusted only if CCD's default or maximum exceeds them.

What stays the same: existing password rules and the sign-in flow for staff with MFA switched off. The profile lets a pharmacy turn MFA off (for example where it uses enterprise single sign-on), so CCD must keep working with MFA off.

Implementation detail belongs in the CCD codebase repo, not here. Xumi has already passed this conformance; its MFA behaviour is the proposed model (see Open Questions).

---

## Assumptions

1. **CCD is installed at the pharmacy, not hosted by Corum** — So SEC-0250, SEC-0460 and SEC-0480 (Conditional, hosted systems only) do not apply. `Status: Unvalidated`
2. **Passwords are stored securely enough for SEC-0086** — CCD hashes passwords with SHA-256 and a per-user salt (the salt is the person's ID rather than a random 32-byte value; the profile only recommends random). Needs developer confirmation. `Status: Unvalidated`
3. **CCD uses no Office templates with Flash, Silverlight or Shockwave** — No Office template files were found in the codebase. `Status: Unvalidated`
4. **CCD's default auto-log-off is 15 minutes or less and its maximum is 2 hours or less** — The setting exists; its default and cap are not yet confirmed. `Status: Unvalidated`
5. **Declaration follows the Xumi submission** — Xumi passed this conformance; Corum reuses its test specification and vendor declaration. `Status: Unvalidated`

---

## Use Cases

### Sign-in security

#### UC-MHR-001: Staff sign in with multi-factor authentication and time out when inactive

`Status: New`

**As a** pharmacy owner or manager, **I want** staff to sign in with a second factor and be signed out after inactivity **so that** only authorised people can reach patient information, including My Health Record.

**Acceptance Criteria:**
- A pharmacy can turn MFA on or off; the profile lets a pharmacy disable it
- An administrator can set MFA up for a staff member (for example by scanning a QR code with an authenticator app)
- Each staff member has an MFA setting. The values are: not set (sign-in unchanged), all sign-ins, or My Health Record access only
- When MFA applies, the staff member is asked for the code after the password
- The pharmacy can set how often the code is asked (SEC-0271 requires a configurable frequency)
- An incorrect or expired code is refused and the sign-in does not proceed; the message does not say which factor failed
- After the inactivity period the staff member is logged off or asked to re-authenticate (SEC-0081)
- The default inactivity period is 15 minutes or less; a pharmacy can configure it but not above 2 hours
- Staff with MFA not set can sign in exactly as they do today
- The administrator can reset a staff member's MFA (for example for a lost phone), and the reset is logged with who and when

**Decisions:**
- **Which second factor do we offer?** — Authenticator app (Microsoft or Google Authenticator), to match Xumi. *Why:* Xumi has already passed conformance this way, and reusing it keeps both products consistent. [To be confirmed with engineering]
- **Is MFA required for all staff?** — No. It is configurable per staff member and per pharmacy. *Why:* SEC-0271 requires the capability, not enforcement. Pharmacies using single sign-on may switch it off.
- **Is re-authentication after timeout a password or password plus MFA?** — [To be defined]. *Why:* the profile accepts either logging off or re-authenticating; Xumi asks again after the inactivity timeout, which is the proposed model.

**Notes:** Covers SEC-0081 and SEC-0271 (Mandatory). Profile section 3.1.

---

### Conformance obligations

#### UC-MHR-002: Corum meets the non-sign-in Mandatory obligations

`Status: New`

**As a** Corum product owner, **I want** the remaining Mandatory requirements confirmed and evidenced **so that** Corum can declare conformance before 30 June 2027.

**Acceptance Criteria:**
- Written confirmation that CCD uses and depends on no Microsoft Office templates containing Flash, Silverlight or Shockwave content (SEC-0020), or those templates are removed
- A documented process for notifying all known CCD customers and the Agency when a CCD version is no longer supported or receiving security updates (SEC-0410)
- The process names who sends the notice, how customers are identified, and how the Agency is contacted
- Each Conditional requirement (SEC-0086, SEC-0250, SEC-0460, SEC-0480) is recorded as applies / does not apply, with the reason
- The results are in the conformance declaration submitted to the Agency

**Decisions:**
- **Do we treat Conditional requirements as in scope?** — Verify them, and build only if one applies. *Why:* they become Mandatory if their condition is met, and CCD's hosting model is assumed, not confirmed.

**Notes:** Covers SEC-0020 and SEC-0410 (Mandatory). SEC-0410 is a process, not a code change.

---

## Wireframe

- [Wireframe — My Health Record Security Conformance](quick-spec-myhr-security-conformance-wireframe.html)

Low-fidelity layout of MFA set-up for a staff member, the code prompt at sign-in, and the timeout re-authentication prompt (UC-MHR-001). UC-MHR-002 has no screens.

---

## Open Questions

- [ ] Can Corum obtain Xumi's completed conformance test specification and vendor declaration, to use as the template for CCD? (Rae / Greg Pryde)
- [ ] What is CCD's current default auto-log-off and its maximum? (Engineering, Alex Moiseenko)
- [ ] Is CCD ever hosted by Corum for any customer, which would make SEC-0250, SEC-0460 and SEC-0480 apply? (Rae / engineering)
- [ ] Which CCD release carries the MFA change, and when must the build start to reach sites by 30 June 2027? LOTS suggests starting by February 2027. (Rae / engineering)
- [ ] Which staff are reached by "My Health Record only" MFA, given CCD's staff roles? (Rae / engineering)
- [ ] What is the effort estimate for CCD MFA? LOTS estimated about 12 developer days plus 3 QA days, reusing Xumi's code. (Engineering)

---

## References

- [Security conformance profile DH-4187:2025 v1.0.1](DH_4187_2025_MyHealthRecordConnectingSystems_SecurityConformanceProfile_v1.0.1.pdf) — SEC-0081 (p.8), SEC-0271 (p.9), SEC-0020 (p.14), SEC-0410 (p.31)
- ADO 68560 (CCD) and ADO 68559 (LOTS equivalent, includes the Xumi-based estimate)
- [CCD terminology dictionary](../terminology-dictionary/ccd-terms.md)
