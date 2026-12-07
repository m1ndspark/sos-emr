SOS Code - SOS Session Log - December 6, 2026 (Session 66 - EOD)
================================================================================
Covers everything after the Session 66 checkpoint (commit ec97375) plus a whole-session
summary. No patient names in this log. Record IDs only.

================================================================================
1. WHOLE-SESSION SUMMARY
================================================================================
- November billing closed: 256 visits, $76,344.00, INV-000170 to INV-000203, all sent.
- October catch-up billed: INV-000204 ($700, 4 Orlando 3008s) and INV-000205 ($343,
  PVS-2041-JK). October total 234 visits, $68,730.00.
- Oct and Nov checked against Zoho Books: nothing else billable. Open items listed in 6.
- September MPU reports rebuilt from live Creator data and saved as FINAL:
    Empath      18 pages  93 visits, 91 diversions (97.8%), 40 qualifying, $171,733.22
                          YTD Apr-Sep 685 visits, 272 qualifying, $1,236,503
    AccentCare  14 pages  25 visits, 25 diversions, 7 qualifying, $29,348.57
                          YTD Apr-Sep 68 qualifying, $284,537
    InnoVage    12 pages  115 referrals, 10 repeats folded, 105 unique, 99 evaluated in
                          month (94.3%), 101 evaluations performed (KK 69, AS 32),
                          6 carried to October
  Files: MPU Reporting/<Partner>/MPU_<Partner>_September2026_FINAL.html and .pdf.
  Working files: MPU Reporting/_Working/sep_empath, sep_accentcare, sep_innovage
  (payload JSON, payload builder, generator, tpl, font file, prior month payload).
- EOM agents (main thread) still not built. Rules gathered tonight are in section 4.

================================================================================
2. SEPTEMBER MPU: DECISIONS NEIL MADE
================================================================================
Empath
- PVS-1308-NH (note reads only TEST, billed $150 on INV-000118) is left out of the
  report. Shown as 1 excluded on review. PVS-1544-JK (patient expired before placement,
  No Charge) stays in as a visit and is NOT a diversion.
- PVS-1516-JK (sent to ED) is not a diversion. All other counted visits are diversions,
  regardless of the provider Yes/No field.
- 14 service types read from the full note where Type_of_Procedures did not match.
- No Other category exists, so visits with no matching priced service are omitted from
  savings. NG tube visits (PVS-1801-JK, PVS-1752-JK) are Consultation/Evaluation, not
  G-Tube/PEG. A straight cath for a urine specimen (PVS-1791-AS) is Lab Draw, not
  Catheter Management. They still count as visits and diversions.
- September uses the rates billed in September: 575 / 343 / 150 / 55.
- Per diem sentence uses only the counties visits fell in: Polk $202.26 to Sarasota
  $215.35, GIP $1,058.00 to $1,123.60. Source: sos_hospice_rates_fl_2026.xlsx.
AccentCare
- 8 service types read from the full note. PVS-1528-JK (straight cath that relieved
  urinary retention, 800 mL) IS priced as Catheter Management.
- PVS-1803-JK is counted once as Catheter Management (see wrong-patient note, section 6).
- Per diem range: Pinellas $208.24 to Hillsborough $209.59, GIP $1,087.94 to $1,094.70.
InnoVage
- REF-1523 shown as carried, circumstance "Assigned; evaluation pending". Neil to assign
  it to Kayla in the app.
- REF-1444 left as is in Creator (referral date 09-11, evaluated 09-02). Excluded from
  turnaround, so turnaround covers 98 of 99.
- 2 August referrals evaluated in September (REF-1164, REF-1182) are in the 101 performed
  and outside the September completion rate.

================================================================================
3. REPORT DESIGN CHANGES (APPLY TO EVERY MONTH GOING FORWARD)
================================================================================
- New page 3, "Section 01 Continued, Executive Summary". Hospice reports carry five
  blocks: Month over Month, Clinical Highlights, Referral and Demand Patterns, Financial
  Benefit, Opportunities. InnoVage carries four: Month over Month, Evaluation Highlights,
  Referral and Demand Patterns, Opportunities (never a dollar figure). The original
  Executive Summary page is unchanged. All later pages renumber by one.
- Time of day: Referral_Added_Time is blank on most September referrals. Notified_Time
  stands in. The caption states how many referrals carry a recorded time
  (Empath 83 of 107, AccentCare 21 of 29, InnoVage 71 of 105).
- Branch page wording: on a tie, "led by X at n, with Y at n." Last sentence reads
  "The savings model counted n qualifying visits, ..." so no sentence starts with a digit.
- Zero-count procedures are dropped from the page 3 sentences.
- Chart label for G-Tube/PEG benchmark corrected to $2,549 (template had $2,550).
- Long footers ("see Disclaimers") get a gap and 10.5px so they do not collide with the
  month label.
- Cover issued date: Monday after month close (October 5, 2026 for September).
- Hospice ID prints "Not Provided" in red when Creator holds NOT PROVIDED.

================================================================================
4. RULES NEIL STATED TONIGHT (GO INTO THE EOM RUNBOOK AND EVERY AGENT)
================================================================================
1. Before reporting any missing or wrong patient field, review all other data first:
   the patient's other referrals and PVS, attachments on both, the full clinical note,
   the referral notification email AND its attachments (order PDFs carry DOB and MR#),
   and any related email thread.
2. Hospice ID procedure: truly blank becomes NOT PROVIDED. If something is entered, read
   it and decide whether it is an ID or a name. A word such as a branch or "Hospice" is
   not an ID and becomes NOT PROVIDED once step 1 finds nothing.
3. Two IDs for one patient: assume the first referral is the truth.
4. DOB is required. A DOB equal to the referral date is a data entry error. Find the real
   one (rule 1) before moving on.
5. MPU record matching: last name plus DOB. Strip punctuation and suffixes such as "Jr."
   before comparing, or repeat referrals are missed.
6. Service type comes from the full note. Performed versus evaluated is read from the
   note, never from the tag.
7. A wording or design ruling on one partner's report applies to the others without
   asking again.

================================================================================
5. CREATOR WRITES AFTER THE CHECKPOINT (ALL CONFIRMED, FORM WORKFLOWS SKIPPED)
================================================================================
Patient_Hospice_ID
(ID values removed from the repo copy; record IDs only.)
- PVS-1801-JK, PVS-1786-JK, REF-1614, REF-1591: truncated ID completed (two digits added)
- PVS-1776-AS, REF-1551: leading zeros removed
- PVS-1511-JS, REF-1128: replaced with the ID on the first referral (REF-1107 is truth)
- PVS-1778-AS, REF-1566: lowercase prefix letter capitalized
- PVS-1836-AS, REF-1618: Tidewell to NOT PROVIDED
- PVS-1515-JK, REF-1472: Hospice to NOT PROVIDED
- PVS-1528-JK, REF-1463: 4-digit fragment replaced with the full ID
- PVS-1522-JK, PVS-1508-JK, REF-1445: prefix case corrected
Name
- PVS-1778-AS, REF-1566: last name capitalization corrected, full-name fields with it
Patient_DOB
- PVS-1524-JK, REF-1110: DOB equal to the referral date replaced with the real DOB
  (plus REF-1110 text DOB field)
- PVS-1525-JK, REF-1113: DOB equal to the referral date replaced with the real DOB
  (from the order PDF on the referral email; plus REF-1113 text DOB field)
Earlier tonight, before the MPU build (also confirmed): the November and September
MPU-prep writes listed in the Session 66 checkpoint addendum (Type_of_Procedures,
Was_3008_Completed, Diversion and Type_of_Diversion, DOB and Hospice ID fixes,
PVS-2241-KK and PVS-1814-JK marked Duplicate with Hold).

================================================================================
6. OPEN ITEMS
================================================================================
Billing and Books
- INV-000112 (AccentCare - Pasco, $1,606, unpaid): carries a $175 duplicate line for
  PVS-1814-JK. Correct total $1,431. Record retired; invoice correction pending.
- INV-000118: $150 line for PVS-1308-NH (TEST record). Tidewell credit pending.
- Three billed visits with an extra charge ticked and no amount: PVS-1832-AS,
  PVS-2060-AS, PVS-2267-AS.
- PVS-2338-AS: complexity level and whether Cathflo carries a charge. Josh or Ann to
  verify. On Hold.
Charts (Josh, Ann, Kayla)
- PVS-1803-JK holds another patient's 9/30 note (it matches REF-1619, which has no PVS
  and is unbilled). The correct Foley note sits on PVS-1802-JK, the Draft marked
  Duplicate of PVS-1803-JK. Needs a chart correction and a PVS for REF-1619.
- REF-1523: assign to Kayla in the app; evaluation pending.
- REF-1444: referral date 09-11 against evaluation 09-02. Left as is by Neil.
- PVS-1999-MS counted with a Preliminary note. PVS-1758-JK has no visit date.
- 29 Oct/Nov referrals with no PVS (xlsx and email to Josh drafted, not yet sent) plus
  REF-1929 and REF-1750. September's remaining no-PVS referrals.
- PVS-2136-JK clinical note contains pasted chatbot text.
MPU
- November: release decision pending (PVS-2338-AS, 18 referrals with no PVS).
- October: needs the full reconciliation and all three reports.
- Confirm the InnoVage evening pattern in the time-of-day heat map (26 of 71 timed
  referrals fall between 20:00 and midnight).
- Digit-only hospice IDs were treated as valid. Neil said IDs should contain letters and
  numbers. Needs a ruling before the next build.
- VITAS September skipped (no counted visit).
Build and code
- EOM agents: runbook rewrite, rules table, agent design, handoff doc update.
- Invoice Batch form layout simplification (Neil request).
- Fax Retry Sweep fix. create_invoice_from_selection: strip < and >, split over 6,000
  characters. run_invoice_batch same-day pair fix.
- Referral_Added_Time is blank on most referrals. Find why and fix so time of day does
  not depend on Notified_Time.
- Fresh .ds export (v72). Cloudflare rules for three mailboxes.

================================================================================
7. LEARNINGS
================================================================================
- Referral notification emails carry attachments that Creator does not expose through the
  API reports. Check them before calling a field missing.
- MPU_Export and MPU_Export_Referrals are small enough to search by patient across all
  months. API_PVS_All and API_Referrals_All overflow and must be split or processed from
  the saved result file.
- API_Referrals_All does not expose the system Added_Time. Notified_Time is the only
  usable timestamp on most September referrals.
- Creating an Assignments record through the connector skips the On User Input pre-fill
  and the notification is gated by is_portal_admin. Assign in the app.
- InnoVage generator carries hand-written month sentences. September version now builds
  them from the payload (carried-in count, repeats, turnaround base).
- A repeat-referral check keyed on raw last name missed "Jr" against "Jr.".

================================================================================
8. NEXT SESSION, IN ORDER
================================================================================
1. Neil: assign REF-1523 to Kayla; send the Josh email and xlsx.
2. October MPU reconciliation and reports (same method, same page 3).
3. November MPU release decision.
4. INV-000112 and INV-000118 corrections in Books.
5. EOM agents: runbook rewrite and rules table using sections 2 to 4 of this log.
