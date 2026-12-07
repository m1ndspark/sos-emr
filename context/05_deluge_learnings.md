================================================================================
PHONE / FAX FORMATTER LEARNINGS  (PROVEN 2026-07-10, on Partner_Billing_Contacts)
================================================================================
Context: building the app-wide AAA-MMM-LLLL phone/fax formatter (see context/12
Section B for the full standard + template). These are the Creator-behavior
findings that shaped it.

- subString(start, end) end-index is EXCLUSIVE in this build: subString(0,3)
  returns 3 chars (indices 0,1,2). Confirmed live: 8135551234 formatted correctly
  to 813-555-1234 with subString(0,3)/subString(3,6)/subString(6,10). (Reconciles
  the older bare "subString(0,3) works" note with exact boundary behavior.)

- RE-ENTRY LOOP (important): an On-User-Input formatter that WRITES its own field
  (input.FIELD = ...) can RE-TRIGGER the same On-User-Input event -> it reformats
  -> re-triggers -> infinite loop. Symptom live: an endless spinner on the field
  and the form will NOT save. FIX: a re-entry guard - build the target string
  first, and if the field already equals it, return without re-assigning:
    v_Formatted = ...;
    if(v_Raw == v_Formatted) { return; }
    input.FIELD = v_Formatted;

- FIELD MAX-CHARACTERS FIGHTS A FORMATTER: if a field's formatted output is longer
  than its raw input (e.g. 813-555-1234 = 12 chars vs 10 raw digits), a low
  max-char limit blocks the formatter's own output and/or fires Creator's built-in
  validation. Do NOT use max-char as a digit cap for formatted fields; leave it
  generous/unset and enforce length in the formatter + On-Validate.

- GENERIC "Invalid entries found. Rectify and submit again." popup is Creator's
  FIELD-LEVEL validation. Its text is NOT editable, and it fires BEFORE (or instead
  of) a custom On-Validate alert. To surface a field-specific message, remove the
  field-level rule (usually a max-char or pattern) so your On-Validate alert +
  cancel submit is the sole gatekeeper.

- REJECT vs TRIM: for identity/billing numbers, prefer REJECT (leave a wrong-length
  entry unformatted so it visibly reads as broken) over silently trimming to the
  last/first 10 digits (which can hide a typo). Pair with On-Validate to block save.

- Confirms the existing note that On User Input fires on BLUR, not per keystroke:
  mid-typing the field can briefly show an unformatted/half state; the real
  guarantee is On-Validate at submit, not the live formatter.

CONFIRMED WORKS (add)
- input.FIELD = null;  clears a field's value in On User Input (used in the PVS
  wipe-on-deselect logic).
- alert "..."; cancel submit;  in an On Validate workflow shows a custom message
  and blocks the save (per-field validation messaging).

# Deluge Learnings (Creator)

Source: Deluge/Creator module and the May 8 session log. Creator behavior wins
over generic Deluge docs.

CONFIRMED WORKS
- zoho.loginuserid returns the full email. Use this for all employee lookups.
- matches("regex") works in On User Input.
- replaceAll("-", "") strips specific characters.
- Escape regex special characters with a double backslash, e.g. replaceAll for an
  open parenthesis must escape it as \\(.
- subString(0, 3) works.
- update v_Rec inside a loop is the confirmed Sequence_Tracker update pattern.
- enable FieldName; enables a disabled field.
- disable FieldName; makes a field read-only.
- if(condition) with parentheses works in On User Input.
- Record fetches return collections and require a for-each loop.
- cancel submit requires no message string in v6.

CONFIRMED DOES NOT WORK
- zoho.loginuser returns the org name, not the email. Do not use for lookups.
- An unescaped open parenthesis in replaceAll fails (regex special character).
- update FormName[ID == v_SeqID.toLong()] is unreliable. Use the loop pattern.
- getPrefix() / getSuffix() do not work. Use subString() instead.
- cancel submit in On User Input does not work. It is available on Validate only.
- Real-time keystroke input masking is not possible in Creator. On User Input
  fires on blur, not on keypress. Best available UX is format-on-blur plus
  placeholder text.
- 3-ARG replaceAll(search, replace, true) DOES NOT STRIP (2026-07-23). The 2-arg
  regex form replaceAll("[^0-9]", "") strips non-digits correctly, but adding the
  third boolean regex-flag argument, replaceAll("[^0-9]", "", true), leaves the
  non-digits in place. A formatted 10-digit phone (AAA-BBB-CCCC) kept its dashes,
  so length() was 12 and a length()==10 validation fired a FALSE block on a valid
  number. FIX: use the 2-arg form; every other phone/ID formatter in the repo does.
  Found live on Employees "Validate Employee Phone Block". Do not pass the third
  argument to replaceAll in this build.
  RECURRED 2026-09-22 in send_pvs_fax and the PVS Fax Review On Load; see the
  Session 50 section at the end of this file.
- PARENTHESIZED ||-SUBGROUP INSIDE A COMPOUND if REVERTS ON SAVE (2026-07-14).
  A condition like  if(A && B && (C || D))  -- parentheses grouping an OR inside a
  larger &&-chain -- is SILENTLY STRIPPED by Creator on save, reverting to
  if(A && B && C || D), which parses as (A && B && C) || D (&& binds tighter than
  ||). No error is shown; the grouping is just gone. FIX: split into NESTED ifs,
  which Creator keeps:  if(A && B){ if(C || D){ ... } }  -- equivalent, survives
  the round-trip. Found on PVS_ID_Stamp_Generator. Corollary lessons: VERIFY ANY
  FIX PERSISTED by REOPENING the saved workflow (Creator can silently drop
  constructs it won't accept), and test the EDIT/re-submit path, not just fresh
  creates -- a fresh record's null field can mask a precedence bug that only bites
  on re-submit when the field == "".

SEQUENCE GENERATION PATTERN (REUSABLE)
- Query by the 3-letter prefix code, not the long display name.
  Example: Sequence_Tracker[Object_Prefix == "MPR"]
- Update with update v_Rec inside the loop.
- Typical fields: a long descriptive name (display only), a 3-letter prefix code
  (all queries use this), a numeric sequence (starts at 1001), a lock status.
- "Stamp" means Creator's native 19-digit system ID only. Never use the word
  stamp for custom human-readable IDs.

OAUTH / CUSTOM API
- Creator Custom API requires BOTH scopes: ZohoCreator.report.READ and
  ZohoCreator.customapi.EXECUTE. Report read alone gives an invalid scope error.

CREDENTIALS
- Runtime secrets live in Zoho Connections, invoked by connection name so the
  value never appears in a field, record, export, or script.
- Human and infrastructure logins live in a password manager.
- Never store secrets in a Creator form, field, or record, or in this repo.

================================================================================
DEPENDENT LOOKUP FILTER / DEPENDENT DROPDOWN  (PROVEN 2026-07-02)
================================================================================
Filter a child lookup by a parent selected on the SAME form (e.g. show only the
selected partner's locations in Partner_Location_Link on Partner_Rates):
- Child lookup field -> Field Properties -> Choices -> check "Set filter" -> criteria:
    Field    = "ID" nested UNDER the parent-lookup heading (e.g. under "Partner Link")
    Operator = equals
    Value    = input.<ParentLookupLinkName>   e.g.  input.Partner_Link   (TYPE it)
- KEY: the value box accepts a TYPED field reference  input.<FieldLinkName>  (not just static text).
- Lookup fields do NOT appear as top-level filter criteria; drill into the lookup heading and pick its ID.
- An EMPTY Set filter (checkbox on, no criteria row) applies NO filtering -> shows everything.
- Mirrors Zoho KB "Dynamically Filter Lookup Options Based on Another Lookup Field's Selection"
  (their example: Asset Name filtered by ID equals input.Category).

================================================================================
LOOKUP DISPLAY FIELD MUST BE RELIABLY POPULATED  (2026-07-02)
================================================================================
Symptom: a lookup dropdown shows "No matches found" (or blanks) even for records
that clearly exist and pass the filter.
Cause: the lookup's DISPLAY field was set to a value that is empty on the target
records. Example - Partner_Location_Link display set to Partner_Location_Label,
but that label is populated only by the Location Label Generator (On Success,
Created/Edited); existing locations created earlier had a BLANK label (backfill
never run) -> the dropdown had nothing to display -> "No matches".
Fix: set the lookup display to an always-populated field (Partner Loc Name), OR
run the backfill so the label field is filled before using it as a display field.
Rule: only use a generator-populated field as a lookup DISPLAY after its backfill
has run for all existing records.

================================================================================
CREATOR v6 FINDINGS  (from the 2026-07-29 invoice-engine build, source .ds
SOS_Referrals_App_2026-07-29.ds)
================================================================================
- Report custom actions execute once per selected record, so a report action
  cannot pass a whole multi-select to one function. This is why the Invoice_Batch
  form exists as a staging record: the selection is written to the batch, then one
  function (run_invoice_batch) processes the batch.
- There is no read-only field property. Use "disable Field;" in an On Load
  workflow to lock a field.
- There is no conditional-mandatory property. Enforce it with an On Validate
  workflow: alert, then "cancel submit;". "cancel submit" takes no message
  argument.
- Lookup display formats cannot traverse two hops. A second-hop value must be
  denormalized into a text field on the intermediate form (this is why
  Partner_Location_Label exists on the PVS and referral forms).
- Setting a field via Deluge does not fire that field's On User Input workflow.
  Any dependent logic must be triggered explicitly, not assumed to cascade.
- Creator mobile offline mode blocks any form carrying before-submit workflows
  (on load, on user input, field rules). Encounter_PatientVisit and Referrals_Main
  both carry such workflows, so neither can ever be offline-capable.

================================================================================
CREATOR v6 FINDINGS  (2026-08-05, Session 28 - July import + rate repair)
================================================================================

CRITERIA MATCHING ON EMAIL FIELDS IS CASE-SENSITIVE
Partner_Referral_Contacts[Partner_POC_Email == v_Email] MISSES when the stored
value differs only in letter case. If that field is also `unique`, the miss
falls through to the insert branch and violates the constraint at runtime:
"The field 'org' for key 'Email' is configured to reject duplicate values."
FIX PATTERN: exact-match fetch first (fast path), then a full-table fallback
scan comparing .trim().toLowerCase() on both sides, and only insert if both
passes come up empty.
Found live: 20 of 278 referrals failed the July import - LexieJoiner@ vs the
stored lexiejoiner@. See workflow Partner_Contact_Upsert.

PHONENUMBER FIELDS REJECT AN EMPTY STRING
Assigning "" to a field of type phonenumber throws:
"The value of the field 'X' doesn't conform to a phone number format."
Assign null instead when the value is blank.
WATCH WHEN COPYING BETWEEN FORMS: Referrals_Main phone fields are plain `text`;
Encounter_PatientVisit phone fields are `phonenumber`. A value that is legal on
one side is not automatically legal on the other.
Found live: backfill_pvs_from_referral, first execution.

IMPORTS DO NOT FIRE ON USER INPUT
Extends the existing note that a Deluge assignment does not fire On User Input.
The import wizard's "Execute form workflows" checkbox covers On Add, On Success
and On Validate - it does NOT fire On User Input either.
CONSEQUENCE: Referral Link Pre-Fill is On User Input, so setting Referral_Link
from link_pvs_to_referral leaves every referral-derived field blank. Any
programmatic Referral_Link assignment must be followed by
backfill_pvs_from_referral.

REPORT BULK EDIT DOES NOT RELIABLY WRITE RADIOBUTTON FIELDS
Bulk-editing Partner_Rate_Status (type radiobuttons) from the Partner Rates
report reported success and wrote nothing - the field stayed blank across ~170
records across two attempts. Record DELETIONS from the same UI in the same pass
did save. Use a function for bulk writes to radiobutton fields.

THE FUNCTION EDITOR DOES PROMPT FOR ARGUMENTS
Executing a custom function from the Deluge editor opens an "Enter the value for
the input arguments" dialog. A function with arguments does NOT need a no-arg
wrapper to be run by hand. run_reset_test was built on the opposite assumption
and is unnecessary.

set_current_rate DEPENDS ON Partner_Rate_Status - HANDLE WITH CARE
set_current_rate only considers rows where Partner_Rate_Status == "Active". If
no row for a given key qualifies, it finds no winner and then sets EVERY row for
that key to Current_Rate = "No". A blank status therefore SILENTLY UN-PRICES the
whole rate card the next time backfill_current_rate runs.
RULE: never run backfill_current_rate without first confirming every rate row
carries a status. Bulk-imported rate rows arrive with the status blank.
Found live: wiped ~170 Current_Rate flags on 2026-08-05, recovered with
repair_partner_rate_status.
NOTE (repair_partner_rate_status is not in any export): it was executed live on
2026-08-05 and recovered roughly 170 Current_Rate flags wiped by
backfill_current_rate. It does not appear in the v19 (08-05 18:25, exported after
the repair ran) or v20 (08-08) exports, so it was a one-off that was deleted
after use and has never existed in a versioned artifact. The outcome is the
recovery recorded just above; the function body is not recoverable from the repo,
and if the same recovery is needed again it must be rewritten. Do not treat its
absence as export drift. The closest existing function is fix_accentcare_current_rate
(present in v20, same shape of repair); worth checking whether the rate-status
recovery was actually run under that name.

STAMPED CHARGES DO NOT FOLLOW A RATE CHANGE
Complexity_Charge is written onto the PVS at the moment of lookup, and
backfill_pvs_complexity_charge only fills BLANKS. Changing a rate card therefore
has no effect on visits already stamped - correct for invoiced visits, a trap
for un-invoiced Drafts, which keep the old price silently.
Found live: INV-000006 billed VITAS Sumter Moderate at 343 after the card said
323. Use reprice_draft_pvs for Draft, un-invoiced visits only.

PREMIUM STAMPS HAVE THE SAME TRAP AS COMPLEXITY
Premium fees (After_Hours_Fee, Super_Stat_Fee) are stamped onto the PVS the same
way as Complexity_Charge, and backfill_pvs_premium_fees only fills BLANKS, so a
wrong non-blank premium never self-corrects. Premium rates are PER-PARTNER, so a
cross-partner value is a live risk (the same error class as the complexity stamp
above). Found live: the July run stamped Empath Super STAT at $200, which is
AccentCare's rate, instead of Empath's $400 on four visits, under-billing $800.
RULE: correcting a stamped premium needs a repricing pass (a reprice_draft_pvs
equivalent for premiums), then void-and-rebill for invoiced visits;
backfill_pvs_premium_fees will not do it. See context/30 section 2.

PROCESS NOTE - READ THIS FILE FIRST
The "cancel submit takes no message" rule was already documented in this file in
two places and was still gotten wrong on 2026-08-05. Read context/05 before
writing any Deluge, not after the parse error.

phonenumber FIELDS REJECT VALUES A FUNCTION WROTE IN LOCAL FORMAT
A phonenumber field with no allowedcountries setting rejects values a function
wrote in local format. Patient_Phone and Facility_Phone declare
allowedcountries={us} and get normalized to E.164 on import; Partner_POC_Phone
did not, and its raw "(352) 237-6979" values made all 200 imported PVS records
unsaveable from the form, surfacing only the generic "Invalid entries found"
popup because the offending field was disabled and showed no error of its own.
RULE: any value a function writes into a format-constrained field must be
normalized first.

HIDING A FIELD DOES NOT CLEAR IT
Hiding a field does not clear it. Unticking Additional Charges hid
Equipment_Charge_Amount but left the value in place, and
create_invoice_from_selection billed it. Always clear the value when hiding an
optional charge field.

--------------------------------------------------------------------------------
SESSION 29 (2026-08-08) - ZOHO FORMS, BOOKS API, .ds STALENESS
--------------------------------------------------------------------------------

ZOHO FORMS FIELD RULES ARE LIVE; ONLY PAGE RULES OFFER AN ELSE
A field rule reverts its action on its own when the condition stops matching,
so no Else branch is needed and none is offered. Else exists only on Page
Rules. Do not build paired show/hide rules to undo each other.

ZOHO FORMS: ONE RULE PER TARGET QUESTION - GROUP RULES BY CONDITION
A rule's action list can target many fields, but a given field should appear
in only one rule. When two branches need to hide the same field, do NOT write
one rule per branch; write one rule whose condition is the OR of both. Group
rules by CONDITION, not by outcome. Use Add Group with the OR operator so the
expression reads ( A1 OR A2 ) - a sub-group inside one group ANDs instead and
will never match.

ZOHO FORMS PAGE SKIP-TO ONLY JUMPS FORWARD
Any page that every branch needs must sit either before the branch point or
after all branches. A skip rule also belongs on the page immediately BEFORE
the page being skipped, not on the page where the deciding question lives -
skipping from page 1 jumps over everything in between.

ZOHO FORMS: NOTE ELEMENTS ARE NOT TARGETABLE BY RULES
The rule action list only offers fields that accept input. A conditional
message must live in a real input field (read-only Multi Line), not a Note.
Better still, have the API return the message text itself so no rule is
needed at all - the field either has a message or it does not.

ZOHO FORMS PREFILL MAPPING CACHES THE RESPONSE SHAPE
A newly added response key will not appear in the Prefill Mapping dropdown
until step 2 Test & Verify is re-run. Save the Creator function first, then
re-run Test & Verify, then map.

CROSS-ORIGIN: NOTHING ON THE HOST PAGE CAN REACH INSIDE THE FORM
The Zoho form renders in an iframe from forms.zohopublic.com. No CSS or JS
from WordPress or from a Creator portal page can style or script anything
inside it; !important does not help because the rule is never delivered to
that document. Custom CSS is unavailable on the current Forms plan, so
anything inside the form can only be changed through Themes.

ZOHO FORMS HTML/CSS EXPORT DROPS ALL LOGIC
Exporting the form as HTML/CSS gives full styling control but does not
support hidden fields, field rules, page rules, or captcha. For any form with
branching it is not a usable option.

CREATOR'S PAGE-BUILDER HTML ELEMENT STRIPS SCRIPT TAGS
Embeds placed in a Creator page must be a bare iframe with no JavaScript.

THE ZOHO FORMS -> CREATOR FIELD MAP CANNOT BE EDITED
Changing any mapped field requires deleting the integration and re-selecting
every field by hand. Budget for this before renaming or removing fields on
Referrals_Main.

ZOHO BOOKS: to_mail_ids TAKES RAW EMAIL ADDRESSES
POST /invoices/{invoice_id}/email accepts to_mail_ids as a list of email
addresses, not contact-person IDs, and they go in the request BODY (in the
URL yields error 1038). This means an in-app approval dashboard can send an
invoice to any recipient list assembled in Creator without populating Books
contact persons at all. Error 7008 ("no contact persons associated with this
invoice") means to_mail_ids was omitted or misplaced.

THE CREATOR INVOICE PAYLOAD SENDS NO payment_terms
create_invoice_from_selection posts customer_id, date, reference_number and
line_items only. Books therefore falls back to the customer record's terms.
All customers were Due on Receipt until set to Net 30 by hand on 2026-08-08.
If terms need to be per-invoice, add payment_terms to the payload.

EMAIL MATCHING IS CASE-SENSITIVE EVERYWHERE, NOT JUST IN THE UPSERT
The same defect that broke 20 referral imports (context/28) was present in
get_partner_referral_contact, the prefill lookup: an exact-match fetch on
Partner_POC_Email silently returned nothing when the stored address differed
only in case. Both now carry a lowercase fallback scan. Assume any Deluge
criteria match on an email field needs one.

THE v19 .ds IS STALE - DO NOT TRUST IT FOR FUNCTION BODIES
As of 2026-08-08 the committed .ds predates a growing set of live changes.
Its copy of run_invoice_batch has neither the p_maxTotal cap nor the
Visit Cancelled skip. reset_invoice, get_partner_referral_contact, and the
backfill/repair functions written since do not appear in it at all. Re-export
before relying on it to read any function body.

INTEGRATION-INSERTED RECORDS FIRE ON SUCCESS BUT NEVER ON USER INPUT
A record created by a native Zoho Forms -> Creator integration (or any API
insert) triggers On Success workflows but does NOT trigger On User Input
workflows, because no human typed into a field. Any formatter, generator, or
ID mint built as On User Input silently skips every form-submitted record.
Consolidate that logic into one On Success workflow. This is what drove the
Referrals_Main master-workflow rebuild.

CREATOR DOES NOT GUARANTEE ORDER BETWEEN TWO ON SUCCESS WORKFLOWS
Two On Success workflows on the same form have no defined execution order
relative to each other. If step B depends on a value step A wrote, they cannot
be two separate workflows. Any sequence-dependent chain must live inside a
single script.

ZOHO FORMS THREE-BOX PHONE FIELDS CANNOT PARSE A DASHED STRING
A phone field split into area / prefix / line boxes will not accept a prefill
value like 813-513-1925; the dashes break the split. A prefill webhook feeding
one of these must return digits only.

SENDGRID HANDLEBARS: ROW-LEVEL CONDITIONALS INSIDE A TABLE GET HOISTED
An {{#if}} wrapped around a <tr> (or <td>) inside a <table> is pulled ABOVE the
table by the HTML parser before the template renders, so the conditional row
lands in the wrong place. Conditionals must wrap a whole <table>, not rows
inside one. Build one full table per conditional block.

ZEBRA STRIPING BREAKS WHEN CONDITIONAL ROWS ARE HIDDEN
Alternating row-background striping assumes every row renders. When some rows
are conditional and drop out, the stripe pattern misaligns. On any table that
contains conditional content, use cell/row borders instead of background
striping.

ATTACHMENTS_SELECT:UI.ADD(LIST) DOES POPULATE A MULTI-SELECT AT RUNTIME
Confirmed live 2026-08-20. A multi-select field's choices CAN be built at runtime:
    <field>:ui.clear();
    <field>:ui.add(v_list);
THIS CORRECTS AN EARLIER CLAIM IN THIS REPO THAT IT WAS IMPOSSIBLE. It is not.
Valid in On Load and On User Input ONLY. It does NOT work in On Validate, On
Success, or a standalone function, because those run with no form UI attached.
Used by the PVS Fax Review On Load to build the attachment picker from the PVS
file-upload fields.

A FORM CANNOT BE TOGGLED TO STATELESS AFTER IT EXISTS
"Data will be stored in Zoho Creator" is set at creation and is not editable
afterward. To make an existing form stateless:
  Open Form Builder > More > Duplicate, with "Data will be stored in Zoho
  Creator" UNCHECKED, then delete the original and rename the duplicate.
Everything bound to the original name (workflows, report references, page
links) has to be repointed after the rename. Confirmed 2026-08-20 building
PVS_Fax_Review.

CREATOR V6 KEEPS THE REPORT URL STATIC, SO A RECORD ID CANNOT BE READ FROM THE
ADDRESS BAR
When a record detail or edit view opens from a report, the address bar stays on
#Report:<ReportName>. The record ID never appears in the URL. Any flow that needs
to hand a record ID to another form or page must get it from somewhere else: add
the System ID field as a REPORT COLUMN and read it from there. Confirmed
2026-08-20 wiring the PVS report to PVS_Fax_Review.

STANDALONE FUNCTION .DG FILES ARE BODY-ONLY
Per repo convention a standalone function's .dg holds the body without the
declaration line, so it round-trips as the Creator function editor expects.
Consequence when pasting OUT of the repo INTO Creator: the declaration line has
to be re-added by hand, with the correct return type, name and parameter list.
The signature is recorded in MANIFEST.tsv and in the function's own docs.

CREATOR PHONE FIELDS CANNOT RESOLVE A COUNTRY FROM A ZOHO FORMS "(813) 300-2086"
Confirmed live 2026-08-20. A Creator phone field configured
allowedcountries={us} / defaultcountry="us" stores digits UNFORMATTED. Zoho Forms
sends the display format "(813) 300-2086" with NO country code. Creator cannot
resolve a country from that string, so it:
  - renders the wrong country flag on the field, and
  - marks the field INVALID as soon as the record is opened,
which blocks a save on a record nobody actually edited.
The value is not corrupt, it is unresolvable. Creator needs the country, and
neither the parentheses-and-space format nor a bare ten digits supplies it.
FIX IS TWO PARTS, neither started:
  1. Normalize to +1 plus ten digits AT THE POINT THE REFERRAL IS WRITTEN, so
     nothing new arrives unresolvable.
  2. A one-time backfill over existing rows.
Part 1 without part 2 leaves every existing record broken; part 2 without part 1
re-breaks on the next intake. Tracked in context/23_task_list.md.
RELATED, ALREADY IN THIS FILE: "PHONENUMBER FIELDS REJECT AN EMPTY STRING" and
the Referrals_Main text vs Encounter_PatientVisit phonenumber type mismatch. Same
family of problem, different trigger.

INSERT INTO DOES NOT FIRE THE TARGET FORM'S ON VALIDATE OR ON SUCCESS
A Deluge `insert into <Form>` writes the row directly. The target form's On
Validate and On Success workflows do NOT run. Anything those workflows would
have done (ID stamping, derived fields, downstream calls) has to be done
explicitly by the inserting code. Confirmed 2026-09-03 (Session 40) building the
Referral_Files intake block.

A WHOLE ADDRESS FIELD CAN BE ASSIGNED FROM ANOTHER ADDRESS FIELD IN INSERT INTO
The composite Address type assigns as a unit inside `insert into`:
Patient_Address = input.Patient_Address. No per-component (street/city/state/zip)
copying is needed. Confirmed 2026-09-03 (Session 40).

FIELD:UI.ADD(LIST) REPLACES A DROPDOWN'S CHOICES AT RUNTIME
`<Field>:ui.add(<list>)` swaps a dropdown's available choices while the form is
open. Available in On Load and On User Input workflows ONLY - not in On Validate,
On Success, or a standalone function. Confirmed 2026-09-03 (Session 40) on
Assignment Visit Status choices.

CREATOR FUNCTION ARGUMENTS HAVE NO FILE TYPE
There is no file/attachment argument type for a Creator function. The entry
"Referral Files" in the argument type picker is the FORM object of that name, not
a file. Consequence: file bytes cannot be handed into Deluge as a parameter, which
is what killed the Zoho Forms webhook -> Custom API route. Fetch the file inside
the function instead. Confirmed 2026-09-03 (Session 40).

INVOKEURL BODY ACCEPTS A FILE OBJECT FOR RAW BINARY
Assigning a FILE object to an invokeurl `body` sends it as a raw binary body.
Default content type is application/octet-stream; override it with an explicit
header when the endpoint demands something else. Confirmed 2026-09-03 (Session 40)
POSTing to the ZeptoMail /v1.1/files cache endpoint.

URL-ENCODE IS ZOHO.ENCRYPTION.URLENCODE(TEXT) - THERE IS NO .ENCODEURL()
The string method `.encodeUrl()` does not exist in this build. Use
zoho.encryption.urlEncode(<text>). Confirmed 2026-09-03 (Session 40) encoding
attachment filenames into a query string.

THE CREATOR FUNCTION EDITOR SHOWS THE SIGNATURE LINE
Unlike the repo convention (standalone function .dg files are body-only - see
"STANDALONE FUNCTION .DG FILES ARE BODY-ONLY" above), the Creator function editor
displays and expects the declaration line. When replacing a function's contents,
paste the FULL editor contents including `string fn(string p) { ... }`. Confirmed
2026-09-03 (Session 40).

ADDRESS (30) COMPOSITE FIELDS ARE TESTED VIA .address_line_1, NEVER BY
STRINGIFYING THE COMPOSITE
An Address field is a composite of address_line_1, address_line_2, district_city,
state_province, postal_Code, country, latitude, longitude. Stringifying the whole
field and comparing to "" does not reliably detect an empty address, so an
emptiness check written that way silently never fires. Test the subfield:
  if(ifnull(v_Rec.Patient_Address.address_line_1,"").toString().trim() == "")
Confirmed 2026-09-08 (Session 41). compute_data_issues was the only place in the
repo that got this wrong; the master workflow already read .address_line_1.
Consequence there: "Missing Patient Address" could never appear in Data_Issues.

WHY NOT Patient_Full_Address: it is a Single Line field WRITTEN BY Referrals Main
On Create - Master, on the same Created / On Success event that Referral Data
Issues Check fires on. Reading it inside compute_data_issues would be an
execution-order race - the same trap that put the Data_Issues upload checks on
the URL textareas (Files_3008_URLs, Imaging_Orders_URLs) instead of the multi-file
upload fields, which the master workflow populates later via REST.
GENERAL RULE: a data-quality check must read a field the record ARRIVES with, not
one another workflow derives on the same event.

DISTINGUISH ABSENT FROM INVALID
A guard that only tests for empty will pass malformed data straight through.
Where a value is parsed before use, the check must cover three states: absent,
present but unparseable, and valid.
Confirmed 2026-09-08 (Session 41). compute_data_issues originally flagged a DOB
only when Patient_DOB1 and Patient_DOB were BOTH empty. An unparseable value in
Patient_DOB1 leaves Patient_DOB null while Patient_DOB1 is non-empty, so the
both-empty test never fired and two live referrals (REF-1133, REF-1137) sat
unflagged. The check now emits "Missing Patient DOB" for absent and "Invalid
Patient DOB" for present-but-unparseable.

CALL GRAPH: compute_data_issues CALLS parse_patient_dob
The validity test is NOT re-implemented inside compute_data_issues - it calls
parse_patient_dob and treats a null return as invalid, so the guard and the
parser cannot disagree about what counts as a valid date. Recorded here because
MANIFEST.tsv, which carries the calls column, is generated from a .ds export and
none of the Session 41 functions appear in it yet. This entry retires once a
fresh .ds is synced.

PARSING LIVES IN ONE FUNCTION
Any text-to-typed-value conversion used by more than one workflow goes in a
shared function, never copy-pasted. The DOB parse was duplicated across Referrals
Main On Create - Master and Referral DOB Sync On Edit and had already drifted on
numeric conversion and the year cap before it was caught. Same failure mode as
the data-quality rule set before compute_data_issues.
Collapsed 2026-09-08 (Session 41) into parse_patient_dob(string) -> Date, which
returns null for anything it cannot parse. Three callers: the two workflows above
and compute_data_issues.
Reconciled differences between the two former copies, for the record:
  - master used .toLong(), edit sync used .toNumber() - kept .toNumber()
  - master capped the year at 2100, edit sync at zoho.currentdate.getYear() -
    kept the current year, since a DOB cannot be in the future
  - the edit sync's v_Valid flag pattern is replaced by early returns

CREATOR APP AND PORTAL LESSONS - SESSION 42 (2026-09-09)
Moved here from context/24 on 2026-09-09; context/24 is the Zoho Forms config
doc and these are Creator app / portal behaviours.

ZOHO.LOGINUSERID RESOLVES DIFFERENTLY BY SESSION TYPE
zoho.loginuserid returns the PORTAL login email in a portal session, and the WORK
email in a licensed session. Verified both ways in Session 42 with a temporary
On Load diagnostic (Diag_Session_Identity, now inactive - there is deliberately
no .dg for it).
  Portal session:   zoho.loginuserid = portal email, portal email matched,
                    username neilheird3
  Licensed session: zoho.loginuserid = work email, both portal tasks empty
Consequence: any identity resolution must match a user on BOTH addresses. This is
why Provider_Identity_Stamp resolves Employees by Employee_Email OR
Employee_Portal_Email, and why backfill_provider_login_email keys its map on both.
Related portal calls, all EMPTY in a licensed session, none callable from a
report or permission filter:
  thisapp.portal.loginUserEmailid()   returns a LIST
  thisapp.portal.loginUserName()      returns text
  thisapp.portal.isUserInProfile()    returns boolean

REPORT FILTERS ACCEPT STATIC VALUES ONLY
A report filter cannot reference a runtime value. Field == zoho.loginuserid is not
expressible as a report filter.

PERMISSIONS OFFER NO CRITERIA OPTION
Only "View" (records the user added) and "View all". There is no criteria-based
permission, for app users or portal users. Record-level scoping has to come from
somewhere else.

PAGE VARIABLES REACH AN EMBEDDED REPORT'S FILTER
A page variable (Variables tab, plus the page script) is referenced in an embedded
report's filter as ${variable_name}. This is the supported route to a per-user
filtered report, and is what the Provider Dashboard uses: page variable
v_login_email (Text), page script v_login_email = zoho.loginuserid;, then a Report
element filtered on Provider Login Email is ${v_login_email}.
One page script per page, and it is read-only.

SNIPPET SYNTAX
  <%{ deluge %> html <% }%>
with <%=var%> interpolation. There is NO return statement in a snippet.

DESIGN CONSTRAINT CARRIED FORWARD
The provider portal profile must expose only the PAGE, never PVS_Report as its own
component - otherwise a provider can reach the report unfiltered.

IMPORT BLOCKERS FOUND IN THE AUGUST 2026 PVS IMPORT (Session 42, 2026-09-09)
Three separate failures, each of which rejected rows outright. Check all three
BEFORE starting any import.

CAPTCHA ON THE TARGET FORM FAILS EVERY IMPORTED ROW
The New PVS form had CAPTCHA enabled. All 192 rows failed with zc_captcha_txt
"Please enter verification code". The import wizard has no way to satisfy it.
FIX, before the import: form builder, Properties icon, Form Properties, Restrict
Form Entries, uncheck Enable Captcha.

"EXECUTE FORM WORKFLOWS" LETS ON VALIDATE GATES REJECT IMPORTED ROWS
Extends "IMPORTS DO NOT FIRE ON USER INPUT" above, which records that the
checkbox covers On Add, On Success and On Validate. The practical consequence:
every On Validate gate runs against every imported row and blocks the ones it
does not like. Complexity_Charge_Required, PVS_Required_Fields and
Billing_Branch_Required each blocked the August PVS import.
FIX: uncheck "Execute form workflows" in the wizard, import, then run the
backfills that would have done the same work. Result was 191 of 192 rows in.

PHONE-TYPE FIELDS REJECT A +1 COUNTRY CODE PREFIX
One row was rejected for Patient_Phone "+18352709156" as an invalid country code.
Strip the +1 before import. See also the phonenumber notes above: Referrals_Main
phone fields are plain text while Encounter_PatientVisit phone fields are
phonenumber, so the same value is not legal on both sides.


================================================================================
SESSION 45 LEARNINGS  (2026-09-11)
================================================================================

FORM WORKFLOWS RUN IN A TRANSACTION; AN EXTERNAL CALL DOES NOT ROLL BACK
A form workflow runs in a transaction. Any later error rolls back every record
write made in that script. An external call already made does NOT roll back: a
ZeptoMail send is gone the moment it leaves. This produces the worst failure
shape available, an email delivered describing a record that no longer exists in
that state.
RULE: no record write that can throw may follow an external send. Order the
script so every throwable write happens first, the send happens last, and the
only thing after the send is a revert.
This supersedes an earlier version of this entry that said to stamp the
already-handled marker AFTER the send. That wording was too absolute and would,
if followed, turn working code into a double-send bug. Ruled 2026-09-12.
process_new_referral stamps Referral_Date and Notified_Time BEFORE its three
sends and reverts both only if all three fail. That is correct and deliberate:
  - every write that could throw, including the Assignments insert that caused
    the Session 45 regression, now runs before any send, so a rollback after
    mail has gone cannot happen
  - the only write after the send is a revert to null, which cannot throw
  - stamping first claims the row against sweep_unnotified_referrals, which
    selects on Notified_Time == null. Stamping after the send would let a sweep
    running mid-flight send the same referral a second time
All three notifiers go to SOS staff only, never to partners, so the cost of a
duplicate is an internal email while the cost of an unclaimed row is a real
double send.
This is the root cause of the Session 45 On Create notification regression. See
the maxchar entry directly below for what threw the error.

WRITING PAST A FIELD'S maxchar TERMINATES THE INSERT AND ROLLS BACK THE SCRIPT
Writing a value longer than the destination field's maxchar does not truncate
and does not warn. It terminates the insert and rolls back the whole script.
Check destination field TYPE and LENGTH before writing, especially when writing
a date into a text field.
Assignments.Patient_DOB is text with maxchar 11 and takes MM/dd/yyyy (10 chars).
Verified in v45. A full date-time or an ISO string with a time component
overflows it and takes the entire transaction down with it.
Note the same trap on Referrals_Main: Patient_DOB1 is text maxchar 11 while
Patient_DOB is a real date field. They are easy to swap and only one of them
will accept a string.

MAP KEY TEST IS containKey, WITH NO S
containsKey does not exist in Creator Deluge. The correct call is containKey.

getHour() ON A DATE-TIME RETURNS 24 HOUR FORMAT IN THE APP TIMEZONE
No AM/PM handling is needed, and the value is app timezone, not UTC.

toDate() ACCEPTS A DATE-TIME VALUE DIRECTLY
No string round trip is required to drop the time component.

CREATOR v2.1 META APIs DO NOT COVER WORKFLOWS, FUNCTIONS OR DELUGE
The v2.1 meta APIs cover applications, sections, forms, reports, pages and
fields only. There is no endpoint for workflows, functions or Deluge source.
Consequence: code cannot be pulled programmatically. The .ds export from
Settings > Application IDE > Export remains the only machine-readable source of
Deluge, which is why this repo is driven off dated .ds files rather than an API
sync.

Referral_Added_Time IS NOT A SYSTEM FIELD
Referral_Added_Time is an ordinary datetime field on Referrals_Main, populated
by backfill_referral_added_time using a non persisting bare assignment. It is
not Creator's system timestamp and must not be trusted as one.
RULE: read Creator's Added_Time directly. See the DATA PROVENANCE section in
context/01, which derives Referral_Date from Added_Time and only for form origin
records carrying a non blank Form_Token.

Referral_ID HAS TWO FORMATS IN THE DATA
Legacy rows are REF-MMDDYY-NNNN (for example REF-073126-1499). Current rows are
REF-NNNN (for example REF-1463). Both are live in the table simultaneously.
RULE: any numeric parse must use a strict pattern such as ^REF-[0-9]{4}$.
A loose parse reads the legacy form as its date segment and returns a number in
the hundreds of thousands, silently corrupting any max, sort or sequence
calculation that consumes it.

Sequence_Tracker.Object_Sequence IS THE NEXT NUMBER TO ISSUE, NOT THE LAST USED
Increment it BEFORE stamping the record, so a failure after the increment cannot
reissue the same number. Stamping first and incrementing second means any error
between the two hands the next caller a duplicate ID.
The cost of the safe order is a gap in the sequence when a run fails. Gaps are
harmless. Duplicate referral IDs are not.

================================================================================
SESSION 45 EOD ADDENDUM  (2026-09-11)
================================================================================

THE TWO Patient_Phone FIELDS ARE DIFFERENT TYPES; CROSS WRITES NEED toString()
Encounter_PatientVisit.Patient_Phone is type phonenumber.
Referrals_Main.Patient_Phone is plain text.
Verified in v45. Writing one into the other without .toString() is a type
mismatch, and the PVS side additionally rejects a +1 country code prefix (see
the import note earlier in this file). Any push back or pull through that moves
a phone between these two forms converts explicitly.

BOTH Patient_Address FIELDS SHARE THE SAME SUBFIELD NAMES
Both Referrals_Main.Patient_Address and Encounter_PatientVisit.Patient_Address
are type address, and both expose the same five subfields:

    address_line_1
    address_line_2
    district_city
    state_province
    postal_Code

Note the capital C in postal_Code. It is the only one of the five that is not
all lowercase, and it is the one that gets mistyped. Verified in v45.
Because the subfield names match on both sides, an address copies across form to
form subfield by subfield with no renaming.

FACILITY ROOM NUMBER IS INTENTIONALLY NOT REQUIRED ON THE PVS
The required-field check for Facility_Room_Number was removed from
OnValidate PVS_Required_Fields on 2026-09-11. This is deliberate, not an
oversight and not collateral from the duplicated-tail cleanup that happened in
the same file on the same day. Do not "restore" it.


================================================================================
SESSION 50 LEARNINGS  (2026-09-22, PVS fax system build)
================================================================================
Source: context/handoff/SOS_Code_Session_Log_2026-09-22_Session50_EOD.md.
Also recorded in docs/fax/SOS_PVS_Fax_System_Design.md section 14.

THREE-ARGUMENT replaceAll IS LITERAL, NOT REGEX (RECURRENCE)
The third argument switches replaceAll to literal matching.
    v_raw.replaceAll("[^0-9]","",true)   returns "+19418062117"
    v_raw.replaceAll("[^0-9]","")        returns "19418062117"
This was already in this file (2026-07-23) and still shipped in send_pvs_fax and
the PVS Fax Review On Load, which would have posted a malformed E.164 like
++19418062117 on every fax. RULE: any regex strip uses the two-argument form.
The three-argument form is correct only for literal search strings; the seven
other three-argument calls in the app are literal and fine.

alert IS NOT AVAILABLE IN A REPORT ACTION
Error: "'ALERT' task can be used only in on load, on validate and on change
actions". Confirmed with a throwaway ZZ test button.

info IS VISIBLE TO THE USER IN A REPORT ACTION
It renders in a "log messages" dialog. Do not assume info output is invisible
there; do not info anything a user should not see.

openUrl WITH "popup window" WORKS FROM A REPORT BUTTON
It opens a Creator form as a true modal. The per-row control is a Button COLUMN
on the report; the report action item alone renders nothing on the row.

openUrl("#Script:dialog.close","same window") CLOSES A STATELESS POPUP
Confirmed 2026-09-22. This contradicts the community thread that said it only
refreshes.

openUrl IS TERMINAL
Placed in an On Success workflow it would kill whatever On Success jobs had not
yet run, including the draft invoice. This is why the PVS save does not redirect
to the fax form.

A STATELESS FORM HAS FOUR EVENTS ONLY
Field rules, On Load, On User Input, Click of a button. No On Validate, no On
Success.

try/catch IS SUPPORTED IN CUSTOM FUNCTIONS, AND invokeurl NEEDS IT
invokeurl THROWS on a 503 instead of returning a body. Unwrapped, that aborted
send_pvs_fax and stranded the Fax_Log row at Building. Wrap every external POST
in try/catch and write the failure state in the catch.

left(n) THROWS WHEN THE STRING IS SHORTER THAN n
left(250) on a short error string threw, hiding the real RingCentral error
behind a second failure. Guard every truncation on length first.

A SELF-LOOKUP REJECTS 0; SET OPTIONAL LOOKUPS AFTER THE INSERT
Passing 0 to Fax_Log.Original_Fax_Link killed the insert. Sent_By, an Employees
lookup, was being handed a login email. Set optional lookups after the insert,
and only when they resolve to a real record ID.

for each CANNOT ITERATE A STORED FETCH IN A STANDALONE FUNCTION
A variable holding a fetched record set cannot be the target of for each inside
a standalone function. Put the query inline in the loop.

zoho.file.convertToPDF OPTIONS ARGUMENT: UNRESOLVED
Collection() plus two-argument insert produced a LIST. A Map was rejected as the
wrong type. A key-value literal was also rejected. Zoho's doc says lowercase
collection() plus insert, which is what failed. The options argument was dropped
to get a send, so the fax running footer is currently missing. PARKED at Neil's
instruction; do not treat any of these three shapes as working.

A REPO FIX IS NOT A LIVE FIX
get_rc_token was documented as fixed (expires_in, five minute margin) in the
repo since 2026-08-19. The live function was still the old hardcoded 115 minute
version until 2026-09-22. Confirm a fix in a fresh .ds export before recording
it as live.

CRITERIA != DROPS NULLS
In a Creator criteria, Field != "value" does not match records where the field
is null; they are dropped silently. Test in the loop, not the criteria. Found
2026-09-24 (Session 53) when a diag reported 59 unfaxed notes against 402. Full
write-up and the list of remaining offenders:
context/25_creator_criteria_null_trap.md.

FUNCTION HEADERS: NO NAMESPACE PREFIX
In this app's .ds, a function in the Default namespace has NO prefix on its
first line. A header like "default.fn(...)" puts the function into a separate
namespace literally named "default", and thisapp.fn() then fails with "Not able
to find 'fn' function". Never prefix function headers. Session 54, 2026-09-25.

IDENTIFIERS IN FUNCTION SIGNATURES
A function that takes or returns a record identifier uses the SOS custom ID
(LOC-, REF-, PAR-), never the 19-digit record ID. Convert to the record ID only
at the point of assignment into a lookup. Session 54.

ON VALIDATE ASSIGNMENTS PERSIST
On Validate input.field assignments on Referrals_Main persist on save, including
lookups. Proven with REF-1556, Session 54.

ON USER INPUT NEVER WRITES ITS OWN TRIGGER
An on-user-input workflow must never write its own trigger field; it loops.
Second instance: first the fax override number, then Partner Contact Lookup
(Session 54), which spun, reset the phone and blocked Submit.

PRESENTATION RULES MISSED (Session 54)
The logic map and the full code go in the SAME response. The "Type:" line is
exactly New or Update Existing. Test instructions must be exact and read from
Creator, never invented.

STATEMENT LIMIT ON FULL-TABLE LOOPS
A function that loops every Referrals_Main record and calls thisapp functions
per record hits "Number of statement execution limit exceed" (backfill_partner_resolver
v1, Session 54). Batch with "sort by ID range from X to Y", cache lookup-table
results (e.g. partner_branch_values per location) once before the loop, and call
per-record helpers only when the cache misses.
A "sort by ID range from X to Y" fetch whose result is empty throws
"'<var>' is an empty set and values cannot be retrieved" instead of returning an
empty collection. On Encounter_PatientVisit it threw even for range 0 to 99
(Session 54). It then threw the same error on a plain criteria fetch assigned to
a variable and iterated with "for each v_P in v_Batch", most likely because the
set was empty. Iterate the fetch inline instead ("for each v_P in Form[criteria]"),
the pattern every working PVS backfill uses; an empty inline fetch just loops zero times.

REPO / GIT
Run git read commands from Cowork with GIT_OPTIONAL_LOCKS=0 (e.g.
GIT_OPTIONAL_LOCKS=0 git status) so they never leave .git/index.lock behind;
Cowork cannot delete files without an explicit permission grant. Session 54.

FOR EACH OVER AN EXPRESSION (2026-09-26, Session 55)
"for each v_X in ifnull(p_arg,"").toList(",")" fails to save with "Improper
Statement" at that line. Assign the collection to a variable first, then iterate
the variable. Criteria fetches (for each v_R in Form[criteria]) are the exception
and stay inline.

DATE-TIME DAY OFFSET IS subDay, NOT subDays (2026-09-27, Session 55)
zoho.currenttime.subDays(n) fails with "Not able to find 'subDays' function".
Use subDay(n) / addDay(n). Minute offsets are plural: subMinutes(n) works.

STATEMENT LIMIT, SECOND INSTANCE: FULL-HISTORY REPORT LOOPS (2026-10-01, Session 56)
send_activity_digest("weekly") looped every Encounter_PatientVisit (694) into a map,
then every Referrals_Main record (837) with per-row status math (3008 business days),
and failed with "Number of statement execution limit exceed" (Line 373). The previous
version, which had less work per row, ran under the limit, so the ceiling sits just above
that. Rule: never scan full history in a report or digest. Narrow both fetches with criteria
(a date floor or lookback window) before the loop, keep per-row work minimal, and check
05 for an existing limit pattern before writing any full-table loop.

CREATOR STRIPS PARENTHESES IN SCRIPT CONDITIONS (2026-10-02, Session 56)
Creator removes grouping parentheses from boolean expressions in script when it
saves (if conditions and assignments), e.g. A && (B || C) is stored as
A && B || C, which changes the meaning. Parentheses inside record criteria
(Form[...]) are kept. Found via v57: the Note Finalized Stamp workflow re-stamped
every Addendum save, and send_activity_digest admitted rows it should have
excluded. Rule: never mix && and || in one script expression. Compute each
or-group into its own variable (v_visitOk = a || b;) and combine with && only,
or use nested ifs.

BEFORE CHANGING A SEND/NOTIFY FUNCTION, READ EVERY CALLER (2026-10-04, Session 57)
Before changing a send/notify function, read every caller in the .ds; the intake flow calls send_referral_notification, send_3008_notification and send_imaging_notification together, so removing a type skip in one sender causes duplicate emails.

## Function argument order standard (NEIL RULING 2026-10-15)
All NEW functions declare arguments in this order:
1. p_mode (string) - first whenever the function writes.
2. Dates - p_from, then p_to.
3. ID lists / keys (string) - e.g. p_pvsIds, p_refIds.
4. Values / pairs (string) - e.g. p_type, p_pairs.
5. Numbers (int) - e.g. p_limit, p_chars - always last.
Existing functions keep their current order unless Neil says otherwise.
Every run instruction lists the input boxes in the function's declared order.

================================================================================
ZOHO BOOKS + CREATOR FINDINGS (2026-11-16, Session 65b - remit close-out)
================================================================================
- Books customer payments have no draft state. A payment created through the API
  applies to its invoices immediately; review must happen in Creator before posting.
- The bank match lookup GET /banktransactions/uncategorized/{id}/match with
  reference_number returns the posted customer payments as type customer_payment.
  Their match transaction IDs differ from the payment IDs returned at creation; use
  the IDs from the lookup in POST .../match (transactions_to_be_matched).
- The bank transactions list date filter did not narrow results reliably; re-check
  date and amount inside the loop.
- openUrl as the last line of an On Success workflow did not redirect when the form
  was opened from the app menu; it worked when the form was opened with + Add on the
  report. Upload remits via + Add on All Intakes.
- getReportMetadata (Creator API) lists a report's custom actions, criteria flag and
  confirmation config; use it to verify a report button is attached.
- No Duplicate Values does not block blank entries (Zoho doc: a blank field does not
  fail submission).

================================================================================
ZOHO BOOKS + CREATOR FINDINGS (2026-12-06, Session 66 - November billing close)
================================================================================
- The Books invoice API rejects < and > anywhere in a line description (error code
  18). Clean Reason_for_Referral, patient name and MRN before batching.
- The Books line description limit is 6,000 characters (error code 15). An InnoVage
  3008 visit block is about 112 characters, so one line holds about 53 visits at most.
- A form-based schedule fires once per record, not once per run. A schedule meant to
  run once must not be attached to a form whose rows multiply.
- A failed Books post leaves the PVS at Invoice_Status Final with an invoice link
  whose Books number is blank. reset_invoice_by_id RESET returns them to Draft.
- The Creator connector can filter on fields a report read does not return. Example:
  criteria on Employee_Portal_Email works against All_Employees even though the read
  does not return that field.

S66 EOD
- Referral notification emails carry attachments that the API reports do not expose.
  Check them before calling a patient field missing.
- API_Referrals_All does not expose the system Added_Time. Notified_Time is the only
  usable timestamp on most September 2026 referrals.
- MPU_Export and MPU_Export_Referrals are small enough to search by patient across all
  months. API_PVS_All and API_Referrals_All overflow and must be split by date.
- Creating an Assignments record through the connector skips the On User Input
  pre-fill, and the notification workflow is gated by is_portal_admin. Assign in the app.
