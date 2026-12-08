SOS Code - SOS Session Log - December 7, 2026 (Session 67 - EOD)
================================================================================
Whole-session log. No patient names in this log. Record IDs only.
Session number 67 assumed from the last repo log (Session 66, 2026-12-06).

================================================================================
1. WHOLE-SESSION SUMMARY
================================================================================
- October 2026 MPU: Empath, AccentCare and VITAS saved FINAL. InnoVage built but on
  hold for one decision (REF-1766).
- September 2026 MPU Empath and AccentCare re-saved with the corrected FY2026
  per-diem sentence. FY2027 Florida hospice rate file created.
- Remit automation extended: email-sourced intake path, daily weekday remit check,
  and an explicit unapplied credit in remit_post_payments.
- Zoho Books partner AR reconciled to the Achieva bank export for 08/01 to 12/07.
  Late AR went from 56 invoices / $124,234 at the start of the day to
  12 invoices / $23,228.
- New Books income account "Legacy Invoice Payments" (code LIP) for payments on
  old-system invoices dated before 08/01/2026.
- Report for Josh drafted as a Claude Doc; outstanding invoice list built as a
  Claude Sheet.

================================================================================
2. MPU REPORTING
================================================================================
October 2026 FINAL (device ~/Claude/SOS/MPU Reporting/<Partner>/):
- Empath: 17 pages, 104 visits, 102 diversions, 47 qualifying, $211,296;
  YTD $1,454,418. FY2027 per-diem sentence: $209.14 (DeSoto) to $232.91 (Broward),
  GIP $1,095.21 to $1,214.38.
- AccentCare: 16 pages, 28 visits, 27 diversions (96.4%), 6 qualifying, $26,071;
  YTD $310,608 / 74 qualifying. Per-diem $214.93 (Pinellas) to $232.91 (Broward),
  GIP $1,124.22 to $1,214.38.
- VITAS: 4 pages, 5 visits, 5 diversions, 0 qualifying, $0. Page 3 is a summary
  page ("Section 01, Continued, Executive Summary") added at Neil's request.
- InnoVage: NOT saved. 98 referrals, 97 unique patients, 93 evaluated in October
  (95.9%), 97 evaluations performed (93 + 4 carried in), 4 open. Three open ones
  print "Received <date>; evaluated <date>, counted in November" (REF-1782,
  REF-1831, REF-1832). REF-1766 has no PVS in any month, no assignment and was not
  billed; decision pending. Reminder set for 2026-12-08 9:00 AM ET.

September 2026 corrections: Empath and AccentCare FINALs re-saved with FY2026
per-diem figures (Empath $211.25 Polk to $222.28 Sarasota, GIP $1,101.95 to
$1,157.12; AccentCare $212.62 Pinellas to $215.31 Hillsborough, GIP $1,108.81 to
$1,122.22). Generators updated.

Rates: sos_hospice_rates_fl_2027.xlsx created from CMS R13976CP (46 FL rows).
Open flag: sos_hospice_rates_fl_2026.xlsx holds FY2025 numbers and the April to
August reports used it.

MPU rulings this session:
- Visits with no priced category are omitted from savings but count as visits
  and diversions.
- NG tube work is priced as G-Tube/PEG Management.
- A ruling on one partner's report applies to the others.
- Hospice ID: review other data first; truly blank is NOT PROVIDED; a complete
  lettered ID wins over a short form.
- Show the patient name next to every REF or PVS ID in chat (never in the repo).

Creator data fixes (workflows skipped, all confirmed): hospice IDs set on
PVS-1847-JK/REF-1661, PVS-2074-JK/REF-1854, PVS-1966-AS/REF-1711,
PVS-2036-JK/REF-1756, PVS-1974-JK/REF-1718; PVS-2071-JK/REF-1842 set NOT PROVIDED;
name fields corrected on PVS-1838-JK and REF-1646.

================================================================================
3. REMIT AUTOMATION
================================================================================
- Workflow Remit_Intake_Read (form Remit_Intake, Created, On Success) updated in
  Creator: when there is no Remit_File but Source_Email_ID and Extracted_Lines are
  filled, Zia is skipped and the record is read from the fields. Repo .dg NOT yet
  updated (needs the next .ds export).
- Function remit_post_payments updated in Creator: a customer block in the split
  may carry "unapplied_credit". Invoices applied plus credit must equal the
  payment; a negative credit blocks; the credit is noted in the log and result.
  Repo functions/remit_post_payments.dg updated by hand from the pasted code and
  diffed against v72 (only the intended lines changed).
- Scheduled task "SOS Daily Remit Check": weekdays 6:43 AM ET. Reads Gmail remits
  (last 21 days), creates Remit_Intake records only, never posts. Reports READY TO
  APPROVE, FOLLOW-UP, LATE INVOICES, NOT YET LATE. Posts only on Neil's yes.
- Bank-sourced intakes: when no remit exists, Source_Email_ID = BANK-<bank ref>,
  Payment_Reference = the bank reference.
- TERMS RULE: net 30 from the sent date (Books issued_date). An invoice is late on
  day 31 after it was sent. Ignore the Books due date for lateness.

================================================================================
4. BANK RECONCILIATION (Achieva export, 1,549 transactions, 01/01/2025 to 12/07/2026)
================================================================================
Posted through Remit Intake with Neil's approval:
- Empath EFT-00006127, 09/02, $25,830: Books payments 27 to 29.
- Empath EFT-00012395, 10/14, $44,400: payments 30 to 35, deposit matched.
- Empath EFT-00023223, 10/30, $15,501: payments 36 to 39, deposit matched;
  $2,063 paid on void INV-000110 held as unapplied credit on Suncoast - Pinellas.
- Chapters bank ref 585161283, 08/28, $1,413: payments 40 to 42 (INV-000010,
  011, 027). Matched by exact amount, no remit.
- InnoVage bank refs 588371224 (09/14, $13,300; INV-000056, 057), 596728640
  (10/28, $8,750; INV-000100, 101), 598079047 (11/03, $5,775; INV-000114, 115),
  600490551 (11/16, $3,150; INV-000116, 117): payments 43 to 50, all deposits
  matched. Matched by exact amount, no remit.
- InnoVage remit 113225 (10/19, $29,925) re-applied: payment 1 Orlando =
  INV-000098 $7,700 + credit $7,875; payment 2 Tampa = INV-000099 $7,175 + credit
  $7,175. The remit paid voided INV-000088 to 095 and their replacements. Deposit
  matched by hand in Books banking.

Filed under Legacy Invoice Payments ($27,794, seven deposits):
- AccentCare $14,199: 08/05 $3,409 (EFT0091279), 08/26 $2,401 (EFT0092279),
  09/09 $4,239 (EFT0092835), 09/16 $4,150 (EFT0092976). Remits list old-system
  invoice numbers 001xxx dated April to July.
- InnoVage $12,950 (08/14, bank ref 582803545), no remit.
- VITAS $545 (08/06) and $100 (10/19), no remit. The $100 matched no invoice and
  was filed as legacy at Neil's direction.

Books banking findings:
- The active checking account (id 7971487000001533008) had no bank lines from
  07/25 to 09/10. Neil imported 104 transactions from a file built from the
  Achieva export ($123,265.00 deposits, $90,947.96 withdrawals).
- Those weeks were sitting in an inactive duplicate of checking 0750
  (id 7971487000002441353, 296 uncategorized). Books has three inactive duplicate
  accounts (0750, 0751, 0849), likely from a second bank connection.
- Books update_customer_payment through the connector needs invoice_payment_id on
  each invoice line and an explicit amount_applied of 0 to un-apply an invoice;
  omitted invoices are kept.

================================================================================
5. BOOKS AR AT EOD (read live 12/07 about 9:45 PM ET)
================================================================================
- 189 invoices in Books: 34 void, 78 paid ($186,012), 77 open ($171,363).
- Late (sent more than 30 days ago): 12 invoices, $23,228.
  AccentCare $19,170: INV-000052, 064, 111, 112, 113, 127, 128, 129.
  Empath - Tidewell $3,127: INV-000069; INV-000071 short $343.
  VITAS $931: INV-000048, 049.
- Not late: 65 invoices, $148,135 (27 sent 11/15 = $67,248; 38 sent 12/06 =
  $80,887). The 11/15 batch turns late 12/16.
- Credits on account $17,168: InnoVage - Orlando $7,875, InnoVage - Tampa $7,175,
  Suncoast - Pinellas $2,063, AccentCare - Hillsborough $55.
- Books shows 13 overdue ($25,964); the extra is INV-000136 (dated 10/18, sent
  11/15), not late until 12/16 under the terms rule.
- CAVEAT: the result rests on InnoVage ($15,925) and Chapters ($1,413) matches made
  by exact amount. Neil is getting the missing remits; re-evaluate when they arrive.

================================================================================
6. DECISIONS
================================================================================
- Double payments are held as credit on account, not refunded now.
- Old-system payments are marked with a separate income account, Legacy Invoice
  Payments, so more older records can be added later.
- Account code LIP and payment mode "Bank Transfer" were Claude's choices; Neil can
  change them. Books auto-categorize rule offers were declined.
- Report for Josh: plain language, no method explanation.

================================================================================
7. OPEN ITEMS
================================================================================
- Confirm the 7 AM deposit matcher paired: Chapters $1,413, Empath $25,830
  (EFT-00006127), $5,750 (EFT-00006245), $2,033 (EFT-00005949).
- Missing remits (InnoVage x5, Chapters x1, VITAS x2): Neil to obtain; re-check the
  amount matches.
- AccentCare follow-up on 8 late invoices, $19,170 (email not drafted).
- Decide refund or apply for the $17,168 in credits and tell each partner.
- Empath - Tidewell INV-000069 unpaid and INV-000071 short $343.
- VITAS INV-000048 and INV-000049, 119 days.
- Remit Intake cleanup: four records for ref 113225 (three test, one Needs Review)
  and EFT0094932 (Posted, deposit categorized by hand) never reach Deposit Matched.
- Books banking: 95 uncategorized lines in active checking, including July Empath
  deposits (07/27 $15,684, 07/29 $48,432); three inactive duplicate accounts;
  Books balance does not equal the bank balance.
- Daily remit check prompt does not yet know the bank-sourced path or the legacy
  account rule.
- Repo: Remit_Intake_Read .dg not synced; export a fresh .ds (v73).
- InnoVage October MPU: REF-1766 decision, then build and save FINAL.
- AccentCare October: two DOBs wrong with no source (REF-1718, REF-1632); hospice
  IDs left as entered on REF-1813 and REF-1726.
- REF-1856 has an assignment with no provider and no PVS; REF-1523 to assign.
- VITAS Moderate billed $343 vs $323 on file.
- Queued builds: PVS link field on Referrals_Main (detail and quick view); EOM
  agents; Invoice Batch layout; Fax Retry Sweep.

================================================================================
8. ARTIFACTS
================================================================================
- Claude Doc: Partner Receivables Report 12-07-2026
  https://claude.ai/artifact/2Lh1ZnUCjAq5k3UH6nwKqU
- Claude Sheet: SOS Outstanding Invoices 12-07-2026
  https://claude.ai/artifact/1KZPyp5XcWe653BPsmibbU
- Bank gap import file: Achieva_Checking_0750_2026-07-24_to_2026-09-10.csv (chat
  download only).
- Scheduled tasks: SOS Daily Remit Check (weekdays 6:43 AM ET); reminder for
  REF-1766 on 2026-12-08 9:00 AM ET.

================================================================================
9. NEXT SESSION
================================================================================
1. Read the morning remit check and confirm the four deposits matched.
2. REF-1766 decision, then finish InnoVage October MPU.
3. AccentCare AP follow-up email for $19,170.
4. Export v73 .ds and sync Remit_Intake_Read.
5. Update the daily remit check prompt for bank-sourced deposits and legacy.
6. Return to the EOM agents build.
