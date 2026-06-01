# Meta App Install Issues — Investigation One-Pager

**Owner:** Parynaz Adamy (EM, Operators + Aristocats) · **PM:** Erica Walker
**Context:** 7 support cases + 3 product gaps on Meta/DEPT App Installs since Dec 2025. Root causes cluster on the SAM / `ads-api` booking flow owned by **Operators (CAC)** and **Aristocats (SSA)**. SKAN *reporting* surface is **Measurement (`#adp-measurement`)**.
**Goal:** Confirm root cause + scope, kill the "clone/recreate" workaround, prevent recurrence.

---

## P0 — Active / Urgent

### 1. SKAD + mobile_app_id not persisted on ad-set create (AM-12325, AM-11426; product gap #10)
- **What to verify:** Whether the booking-flow change that regressed persistence of `skadEnabled` / `mobile_app_id` / `ad_account_id` (returning NULL/false) shares a root cause with **CAC-7608** (`AdSet V4 update echoes stale streamingContexts…` — PlacementsDecorator/merge dropping ad-set fields). Find the offending PR in `services-pilot`.
- **Why it's ours:** These fields were built by us — **SSA-809** (skadEnabled), **SSA-1138** (mobile_app_id), **SSA-811** (mobile_app_id GraphQL), **CAC-6565** (SkAD toggle), **CAC-5644** (Fix SKAD logic). AM-12325 comment: *"broke because of a change the booking team made recently."*
- **Verify with:** Aumit Leon (aumitl@ — deployed hotfix), Jonathan Henry (jhenry@ — CAC-7608 author), Tomas Rios (tomasr@ — AM-12325 assignee, Measurement).
- **Decide:** Is there a backfill path for already-created ad sets so we stop telling clients to clone/recreate? (3+ Meta ad sets currently affected.)

### 2. SKAN showing disabled across ALL campaigns after daily-cap increase (product gap #10, email-only, no ticket)
- **What to verify:** Is SKAN actually off on the backend, or is this the display-only bug (AM-11426 class)? Is it triggered by the daily-cap/budget change path or the booking-flow regression (#1)?
- **Verify with:** Measurement (`#adp-measurement`) for the reporting surface + cap interaction; our booking flow for persistence. Confirm before campaigns keep running.

---

## P1 — Recurring booking-flow failures

### 3. App Installs ad-set validation (AM-11047)
- **Verify:** Why `'datasetId' cannot be included for OPTIMIZATION_PREF_APP_INSTALLS` blocks duplicating/creating ad sets in active App Install campaigns, with no field-level error surfaced. Reproduced internally.
- **Ours:** Operators booking validation. Check coverage gap vs **CAC-7439** (App Installs IT Tests).

### 4. Status "Unknown" / ACTIVE_RESTRICTED / ad sets auto-reactivating (AM-11595)
- **Verify:** Whether **SSA-1801** (*Clean up stale ACTIVE_RESTRICTED statuses — AM-11565 follow-up*) fully covered this, or stale statuses recur. Confirm "Unknown" is mapped in campaign-service statuses + Help Center.
- **Ours:** Aristocats (SSA-1801) already remediated a sibling case.

### 5. Draft not locatable / submission failure (CAC-7407, AM-2003377)
- **Verify:** Draft-management reliability in the App Installs workflow (linked to AM-11047). Cf. **CAC-7407** (Create Ad Set button missing). Is there a systemic draft-state issue?

### 6. MMP switch Kochava→AppsFlyer blocked (AM-10846)
- **Verify:** Owner split — CS flagged routing between `#adp-measurement` and `#adco-operators`. Confirm who owns the "app attached to active ad sets" guardrail in the booking flow.

---

## P2 — Product gaps to road-map (PM: Erica Walker)

### 7. New creatives don't inherit SKAN settings (gap #9)
- **Decide:** Can SKAN be auto-inherited when creatives are added to a live ad set, instead of forcing net-new ad sets? Operational burden + attribution-gap risk.

### 8. Pacing drop-off after budget increase — 30.4x monthly cap (gap #8)
- **Decide:** Fix/redesign or clearly communicate the 30.4x monthly-cap throttling. Likely Measurement/delivery — confirm owner, but raise on behalf of client.

---

## Cross-cutting ask
- **Why are these concentrated on App Installs specifically?** Run the pattern across the objective, not as one-offs.
- **Recurrence safeguards:** What guardrails (tests/alerts) prevent another booking-flow change from silently dropping ad-set fields? 7 issues on one objective.

## Key contacts
| Area | Person / Channel |
|---|---|
| Booking-flow SKAD hotfix / root cause | Aumit Leon (aumitl@) |
| Operators BE (decorator/merge, ad-set draft) | Jonathan Henry (jhenry@) |
| Product / roadmap / pacing / SKAN inheritance | Erica Walker (ewalker@) |
| Measurement (SKAN reporting, cap interaction) | Tomas Rios (tomasr@), `#adp-measurement` |
| Squad channels | `#adco-operators`, `#adco-aristocats`, `ads-booking-support` |
