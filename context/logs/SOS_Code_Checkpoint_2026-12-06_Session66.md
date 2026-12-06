SOS Code - CHECKPOINT - 2026-12-06 (Session 66)
Covers work on 2026-12-04, 2026-12-05 and 2026-12-06. Previous log: Session 65b (2026-11-16).
.ds on hand: v71, generated 2026-11-23 13:53:14. Changes made live since then are NOT in it.

================================================================================
1. NOVEMBER 2026 BILLING - CLOSED IN CREATOR AND BOOKS
================================================================================
Read live from Creator on 2026-12-06 after the last batch.

Referrals dated in November: 263
PVS dated in November: 269 (257 Counted, 10 Cancelled, 2 Duplicate)
Invoiced: 256 visits, $76,344.00, 34 Books invoices INV-000170 to INV-000203
Not invoiced: PVS-2338-AS (Empath - Tidewell), Hold Yes, no complexity level, waiting on Josh

By branch (visits / total):
AccentCare - Broward 4 / 1,978 (INV-000178, 179)
AccentCare - Hernando 1 / 55 (INV-000180)
AccentCare - Hillsborough 2 / 398 (INV-000181)
AccentCare - Pasco 2 / 600 (INV-000182)
AccentCare - Pinellas 3 / 750 (INV-000183)
Empath - Marion 11 / 3,379 (INV-000184, 185)
Empath - Polk 3 / 195 (INV-000186)
Empath - Suncoast - HIL 23 / 6,260 (INV-000187 to 189)
Empath - Suncoast - PIN 40 / 19,937 (INV-000170 to 177)
Empath - Tidewell 53 / 22,162 (INV-000190 to 198)
Empath - Trustbridge 2 / 1,150 (INV-000199)
InnoVage - Orlando 67 / 11,725 (INV-000202, 203)
InnoVage - Tampa 44 / 7,700 (INV-000200)
VITAS - Villages 1 / 55 (INV-000201)

By partner: Empath 132 / 53,083; InnoVage 111 / 19,425; AccentCare 12 / 3,781; VITAS 1 / 55.

October comparison (same rules, read live): 243 referrals, 236 counted visits, $68,905.
November is +20 referrals, +21 visits, +$7,439. Empath +$9,782, InnoVage +$2,275,
AccentCare -$3,822, VITAS -$796.

Two invoice records failed in Books and were reset with reset_invoice_by_id (now Void,
no Books invoice was created for either):
- 4904890000001287177, Suncoast - PIN, 6 visits, $2,888. Books error code 18: the
  characters < and > are not supported. Cause: ">" in Reason_for_Referral on PVS-2189-AS.
  Reason text edited, rebilled as INV-000176.
- 4904890000001287303, InnoVage - Orlando, 67 visits, $11,725. Books error code 15:
  line item description must be under 6,000 characters. 67 visits came to about 7,500.
  Rebilled with Max Invoice Total 5950 as INV-000202 (34 visits) and INV-000203 (33).

Same-day pairs: run_invoice_batch stops a batch when two visits share referral, DOS and
complexity level. Worked around with two runs per branch: PVS-2161-AS (Suncoast - PIN)
and PVS-2274-AS (Broward) were held for run 1, released, and billed alone in run 2
(INV-000177, INV-000179).

================================================================================
2. NOVEMBER PRE-BILLING CLEANUP (writes to Creator, Draft rows, form workflows skipped)
================================================================================
- Row_Status Cancelled + Hold Yes: PVS-2134-JK, 2135-JK, 2193-JK, 2195-JK, 2203-JK,
  2206-JK, 2213-JK, 2322-JK, 2198-JK, 2348-JK.
- Row_Status Duplicate + Hold Yes: PVS-2334-JK, PVS-2335-JK.
- Complexity_Level Telemedicine, charge 65.00: PVS-2155-JK, 2253-JK, 2349-JK.
- Type_of_Procedures filled on 30 PVS that had it blank (read from the full note).
- Hold Yes on PVS-2338-AS (no complexity level).
- Reason_for_Referral edited to remove < and >: PVS-2189-AS, PVS-2327-JK.
- PVS-2278-NH reassigned to Dawn Birmelin with set_pvs_provider COMMIT; now PVS-2278-DB.
  Her Employees Portal Email was corrected first by Neil (it held a wrong last name).

================================================================================
3. RULES NEIL STATED (must go into the EOM runbook and every EOM agent)
================================================================================
1. Imaging orders bill as Telemedicine at this time. If an imaging-only referral's note
   documents a real in-person visit, bill what the note shows.
2. A cancelled visit needs no complexity level and should not need a PVS at all, unless
   SOS performed a billable service it chooses not to bill (that is "No Charge").
   Cancellation belongs on the assignment.
3. Every PVS carries its Type of Entry.
4. Type of Procedure is an admin tracking field. When blank, read the complete note and
   assign it.
5. Normalize obvious spelling variations per grammar and professional writing.
6. Possible duplicate check, done by the agent before anything reaches Neil:
   (1) read both notes in full; (2) an Addendum folds into its parent; (3) different
   procedures are separate billable visits; (4) same procedure, compare details;
   (5) matching details, the later entry is the duplicate; (6) check the patient's other
   referrals and PVS within 7 days; (7) bring it to Neil only if still unclear.
   Confirmed duplicates: propose, Neil approves.
7. Any line that bills at $0 is reviewed for accuracy before it prints on an invoice.
8. Agents do these checks on their own before presenting EOM action items.
9. Two Final notes describing different procedures are two procedures. Do not doubt the
   chart because of the batch duplicate check or template wording.
10. Empath invoice max is 2,999 (confirmed).

================================================================================
4. EOM AGENTS (main thread, in progress)
================================================================================
Goal: specialized agents that review Creator data, know every step to close any month,
and present what must be done in dependency order, without reminders.
- No EOM agent exists yet. Only the Website Maintenance Agent is scheduled.
- Handoff doc: claude/SOS_EOM_Agents_Handoff_2026-12-06.md (project). Its 28 findings were
  re-verified against v71: #6 and #18 are wrong, many are partial because
  audit_month_integrity already covers them (modes PVS / BILLING / REFERRALS / DATELESS).
  The doc has NOT been updated with the verification or the rules in section 3.
- Not started: runbook rewrite in dependency order with done-criteria; classification
  rules table; agent design (scope, schedule, model tier, inputs, outputs, write limits).
- New pre-batch checks the agents must run, learned today: scan Reason_for_Referral,
  patient name and MRN for < or >; estimate description length per invoice line and cap
  3008 batches near 34 visits; list same-day same-level pairs and plan the second run.

================================================================================
5. PORTAL USERS AND EMAIL (2026-12-05)
================================================================================
- Portal invites to @sosreferrals.com aliases were not arriving. sosreferrals.com MX was
  moved from Zoho Mail to Cloudflare Email Routing; catch-all is disabled; one routing
  rule per alias. info@sosreferrals.com forwards to Neil.
- Verified one new provider alias end to end (invite received through the rule).
- Runbook written as a Claude Doc: "SOS Portal User Setup Runbook" (Cloudflare destination,
  routing rule, Employees record: Employee Email = real inbox, Portal Email = alias,
  Status Active, Portal Access Types; accept invite; troubleshooting).
- There is no resend-invite button; the invite comes from workflow
  "Portal Access By Status" (Employees, Created or Edited, On Success).

================================================================================
6. FAX (2026-12-04 and 2026-12-06)
================================================================================
- Requested: download links for faxed files in the FAX SENT message on the PVS.
  Decision: one link per file. An updated "Fax This Note On Submit" (Encounter_PatientVisit,
  Created or Edited, On Success) was delivered in chat. NOT pasted yet. Links work for
  licensed logins only, not portal users. The download URL pattern is untested.
- Defect found, parked until after close: schedule "Fax Retry Sweep" is attached to the
  Fax_Log form (15 minutes after Last_Polled_Time), so it fires once per log row and each
  firing runs retry_failed_faxes() over every Retry Pending row. On PVS-2278 two failures
  became 4 retries, then 12, with repeated Fax IDs, and the last failure overwrote the
  PVS Fax_Status to Failed after a later send had succeeded. Read from v71, not confirmed
  against live schedule settings.

================================================================================
7. LEARNINGS
================================================================================
- Zoho Books invoice API rejects < and > anywhere in a line description (code 18).
- Zoho Books line description limit is 6,000 characters (code 15). An InnoVage 3008 visit
  block is about 112 characters, so about 53 visits is the ceiling per line.
- The connector's All_Employees read returns only some fields, but criteria can filter on
  fields it does not return (for example Employee_Portal_Email).
- A form-based schedule fires once per record, not once per run.
- A failed Books post leaves the PVS at Invoice_Status Final with an invoice link whose
  Books number is blank. reset_invoice_by_id RESET returns them to Draft.
- getCreatorRecords did not return a record_cursor here; split date ranges to stay
  under 200 records per read.

================================================================================
8. OPEN ITEMS
================================================================================
See context/23_task_list.md, rows dated S66.

