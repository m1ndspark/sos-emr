# Unresolved references

References that could not be matched to a known form, field, function, report or page, plus string-built or dynamic references. None of these are guessed. Location is the item, its .ds start line, and the line within its body.

Total: 77

| Kind | Reference | Location | Body line | Snippet |
|---|---|---|---|---|
| dynamic: invokeUrl | v_url | function admin_set_field (.ds line 9221) | 13 | v_find = invokeurl |
| dynamic: invokeUrl | "https://www.zohoapis.com/creator/v2.1/data" + zoho.appuri + "report/" + p_report + "/" + v_id | function admin_set_field (.ds line 9221) | 49 | v_upd = invokeurl |
| dynamic: invokeUrl | "https://platform.ringcentral.com/restapi/v1.0/account/~/extension/~/fax" | function api_fax_send_console (.ds line 9446) | 177 | v_resp = invokeurl |
| dynamic: invokeUrl | "https://platform.ringcentral.com/restapi/v1.0/account/~/extension/~/fax" | function api_fax_send_console (.ds line 9446) | 211 | v_resp = invokeurl |
| dynamic: invokeUrl | "https://workdrive.zoho.com/api/v1/download/" + v_ResId | function backfill_referral_uploads (.ds line 14842) | 144 | v_File = invokeurl |
| dynamic: invokeUrl | "https://www.zohoapis.com/creator/v2.1/data" + zoho.appuri + "report/Referrals_Main_Report/" + v_Rec | function backfill_referral_uploads (.ds line 14842) | 174 | v_Resp = invokeurl |
| dynamic: invokeUrl | "https://www.zohoapis.com/creator/v2.1/data" + zoho.appuri + "report/Referrals_Main_Report/" + p_rec | function build_creator_attachments (.ds line 15444) | 64 | v_file = invokeurl |
| dynamic: invokeUrl | "https://api.zeptomail.com/v1.1/files?name=" + zoho.encryption.urlEncode(v_name.toString()) | function build_creator_attachments (.ds line 15444) | 73 | v_resp = invokeurl |
| dynamic: invokeUrl | "https://workdrive.zoho.com/api/v1/download/" + v_ResId | function build_zepto_attachments (.ds line 16355) | 29 | v_File = invokeurl |
| dynamic: invokeUrl | "https://api.zeptomail.com/v1.1/files?name=" + zoho.encryption.urlEncode(v_name) | function build_zepto_attachments (.ds line 16355) | 43 | v_resp = invokeurl |
| dynamic: invokeUrl | "https://www.zohoapis.com/books/v3/contacts?organization_id=911048634" | function create_books_customers (.ds line 17171) | 58 | v_resp = invokeurl |
| dynamic: invokeUrl | "https://www.zohoapis.com/books/v3/invoices?organization_id=911048634" | function create_invoice_from_selection (.ds line 17261) | 235 | v_resp = invokeurl |
| dynamic: invokeUrl | "https://platform.ringcentral.com/restapi/v1.0/account/~/extension/~/message-store/" + v_mid | function diag_fax_repair_errors (.ds line 20710) | 16 | v_resp = invokeurl |
| dynamic: invokeUrl | baseUrl + "/forms" | function diag_form_fields (.ds line 20874) | 28 | formsResp = invokeurl |
| dynamic: invokeUrl | baseUrl + "/form/" + p_formLink + "/fields" | function diag_form_fields (.ds line 20874) | 52 | fieldsResp = invokeurl |
| dynamic: invokeUrl | "https://platform.ringcentral.com/restapi/v1.0/account/~/extension/~/message-store?messageType=Fax&d | function diag_rc_fax_history (.ds line 24225) | 19 | v_resp = invokeurl |
| dynamic: invokeUrl | "https://platform.ringcentral.com/restapi/v1.0/account/~/extension/~" | function diag_rc_token (.ds line 24324) | 18 | v_chk = invokeurl |
| dynamic: invokeUrl | v_url | function diag_remit_deposit (.ds line 25352) | 18 | v_list = invokeurl |
| dynamic: invokeUrl | v_urls.get(v_label) | function diag_remit_deposit (.ds line 25352) | 49 | v_m = invokeurl |
| dynamic: invokeUrl | "https://platform.ringcentral.com/restapi/v1.0/account/~/extension/~/message-store/" + v_mid | function diag_stuck_faxes (.ds line 25659) | 23 | v_resp = invokeurl |
| dynamic: invokeUrl | "https://workdrive.zoho.com/api/v1/download/" + v_ResId | function diag_upload_probe (.ds line 26118) | 37 | v_File = invokeurl |
| dynamic: invokeUrl | "https://www.zohoapis.com/creator/v2.1/data" + zoho.appuri + "report/Referrals_Main_Report/" + v_Rec | function diag_upload_probe (.ds line 26118) | 47 | v_Resp = invokeurl |
| dynamic: invokeUrl | "https://workdrive.zoho.com/api/v1/download/" + p_resId.trim() | function diag_workdrive_download (.ds line 26184) | 4 | v_resp = invokeurl |
| dynamic: invokeUrl | "https://www.zohoapis.com/creator/v2.1/data" + zoho.appuri + "report/PVS_Report/" + pPvsID.toString( | function get_pvs_fax_files (.ds line 26703) | 79 | v_file = invokeurl |
| dynamic: invokeUrl | "https://platform.ringcentral.com/restapi/oauth/token" | function get_rc_token (.ds line 26807) | 17 | v_resp = invokeurl |
| dynamic: invokeUrl | "https://platform.ringcentral.com/restapi/v1.0/account/~/extension/~/message-store/" + v_row.RC_Mess | function poll_fax_status (.ds line 27341) | 30 | v_resp = invokeurl |
| dynamic: invokeUrl | "https://workdrive.zoho.com/api/v1/download/" + v_ResId | function process_new_referral (.ds line 27787) | 347 | v_File = invokeurl |
| dynamic: invokeUrl | "https://www.zohoapis.com/creator/v2.1/data" + zoho.appuri + "report/Referrals_Main_Report/" + v_Rec | function process_new_referral (.ds line 27787) | 368 | v_UpResp = invokeurl |
| dynamic: invokeUrl | "https://workdrive.zoho.com/api/v1/download/" + v_ResId | function process_new_referral (.ds line 27787) | 381 | v_File2 = invokeurl |
| dynamic: invokeUrl | v_base + "customerpayments?organization_id=" + v_org + "&reference_number=" + zoho.encryption.urlEnc | function remit_build_allocation (.ds line 28607) | 15 | v_pr = invokeurl |
| dynamic: invokeUrl | v_base + "invoices?organization_id=" + v_org + "&invoice_number=" + zoho.encryption.urlEncode(v_num) | function remit_build_allocation (.ds line 28607) | 55 | v_ir = invokeurl |
| dynamic: invokeUrl | v_base + "invoices?organization_id=" + v_org + "&customer_id=" + v_cid + "&filter_by=Status.Unpaid&s | function remit_build_allocation (.ds line 28607) | 129 | v_or = invokeurl |
| dynamic: invokeUrl | v_url | function remit_match_deposit (.ds line 28847) | 39 | v_list = invokeurl |
| dynamic: invokeUrl | v_base + "banktransactions/uncategorized/" + v_tid + "/match?organization_id=" + v_org + "&reference | function remit_match_deposit (.ds line 28847) | 74 | v_m = invokeurl |
| dynamic: invokeUrl | v_base + "banktransactions/uncategorized/" + v_dep + "/match?organization_id=" + v_org + "&account_i | function remit_match_deposit (.ds line 28847) | 148 | v_resp = invokeurl |
| dynamic: invokeUrl | v_base + "customerpayments?organization_id=" + v_org + "&reference_number=" + zoho.encryption.urlEnc | function remit_post_payments (.ds line 29035) | 53 | v_pr = invokeurl |
| dynamic: invokeUrl | v_base + "invoices/" + v_iid + "?organization_id=" + v_org | function remit_post_payments (.ds line 29035) | 95 | v_gr = invokeurl |
| dynamic: invokeUrl | v_base + "customerpayments?organization_id=" + v_org | function remit_post_payments (.ds line 29035) | 187 | v_resp = invokeurl |
| dynamic: invokeUrl | "https://platform.ringcentral.com/restapi/v1.0/account/~/extension/~/message-store/" + v_mid | function repair_fax_log_status (.ds line 29271) | 30 | v_resp = invokeurl |
| dynamic: invokeUrl | "https://api.zeptomail.com/v1.1/email" | function resend_referral_notifications (.ds line 30294) | 123 | v_resp = invokeurl |
| dynamic: invokeUrl | "https://www.zohoapis.com/books/v3/invoices/" + v_inv.Books_Invoice_ID + "/status/void?organization_ | function reset_invoice (.ds line 30452) | 51 | v_voidResp = invokeurl |
| dynamic: invokeUrl | "https://www.zohoapis.com/books/v3/invoices/" + v_Bid + "/status/void?organization_id=911048634" | function reset_invoice_by_id (.ds line 30534) | 93 | v_VoidResp = invokeurl |
| dynamic: invokeUrl | baseUrl + "/forms" | function run_schema_monitor (.ds line 32726) | 31 | formsResp = invokeurl |
| dynamic: invokeUrl | baseUrl + "/form/" + formLink + "/fields" | function run_schema_monitor (.ds line 32726) | 47 | fieldsResp = invokeurl |
| dynamic: invokeUrl | "https://api.github.com/repos/" + repoOwner + "/" + repoName + "/contents/" + bPath + "?ref=" + bran | function run_schema_monitor (.ds line 32726) | 194 | bGet = invokeurl |
| dynamic: invokeUrl | "https://api.github.com/repos/" + repoOwner + "/" + repoName + "/contents/" + bPath | function run_schema_monitor (.ds line 32726) | 204 | invokeurl |
| dynamic: invokeUrl | "https://api.github.com/repos/" + repoOwner + "/" + repoName + "/contents/" + tPath + "?ref=" + bran | function run_schema_monitor (.ds line 32726) | 386 | tGet = invokeurl |
| dynamic: invokeUrl | "https://api.github.com/repos/" + repoOwner + "/" + repoName + "/contents/" + tPath | function run_schema_monitor (.ds line 32726) | 396 | invokeurl |
| dynamic: invokeUrl | "https://api.github.com/repos/" + repoOwner + "/" + repoName + "/contents/" + cPath + "?ref=" + bran | function run_schema_monitor (.ds line 32726) | 421 | cGet = invokeurl |
| dynamic: invokeUrl | "https://api.github.com/repos/" + repoOwner + "/" + repoName + "/contents/" + cPath | function run_schema_monitor (.ds line 32726) | 431 | cPut = invokeurl |
| dynamic: invokeUrl | baseUrl + "/forms" | function seed_schema_to_github (.ds line 33236) | 31 | formsResp = invokeurl |
| dynamic: invokeUrl | baseUrl + "/form/" + formLink + "/fields" | function seed_schema_to_github (.ds line 33236) | 53 | fieldsResp = invokeurl |
| dynamic: invokeUrl | "https://api.github.com/repos/" + repoOwner + "/" + repoName + "/contents/" + filePath + "?ref=" + b | function seed_schema_to_github (.ds line 33236) | 150 | getResp = invokeurl |
| dynamic: invokeUrl | "https://api.github.com/repos/" + repoOwner + "/" + repoName + "/contents/" + filePath | function seed_schema_to_github (.ds line 33236) | 160 | putResp = invokeurl |
| dynamic: invokeUrl | "https://api.zeptomail.com/v1.1/email" | function send_3008_notification (.ds line 33432) | 68 | v_resp = invokeurl |
| dynamic: invokeUrl | "https://workdrive.zoho.com/api/v1/download/oizckb2ee8535c42c4b609ea87fc165baa36d" | function send_3008_status (.ds line 33515) | 394 | v_tpl = invokeurl |
| dynamic: invokeUrl | "https://api.zeptomail.com/v1.1/files?name=" + zoho.encryption.urlEncode(v_attName) | function send_3008_status (.ds line 33515) | 403 | v_up = invokeurl |
| dynamic: invokeUrl | "https://api.zeptomail.com/v1.1/email" | function send_3008_status (.ds line 33515) | 461 | v_resp = invokeurl |
| dynamic: invokeUrl | "https://api.zeptomail.com/v1.1/email" | function send_activity_digest (.ds line 34030) | 975 | v_resp = invokeurl |
| dynamic: invokeUrl | "https://api.zeptomail.com/v1.1/email" | function send_assignment_notification (.ds line 35027) | 225 | v_Resp = invokeurl |
| dynamic: invokeUrl | "https://api.zeptomail.com/v1.1/email" | function send_fax_digest (.ds line 35288) | 158 | v_resp = invokeurl |
| dynamic: invokeUrl | "https://api.zeptomail.com/v1.1/email" | function send_imaging_notification (.ds line 35464) | 77 | v_resp = invokeurl |
| dynamic: invokeUrl | "https://platform.ringcentral.com/restapi/v1.0/account/~/extension/~/fax" | function send_pvs_fax (.ds line 35556) | 131 | v_resp = invokeurl |
| dynamic: invokeUrl | "https://platform.ringcentral.com/restapi/v1.0/account/~/extension/~/fax" | function send_pvs_fax (.ds line 35556) | 165 | v_resp = invokeurl |
| dynamic: invokeUrl | "https://api.zeptomail.com/v1.1/email" | function send_referral_confirmation (.ds line 35776) | 71 | v_resp = invokeurl |
| dynamic: invokeUrl | "https://api.zeptomail.com/v1.1/email" | function send_referral_notification (.ds line 35865) | 77 | v_resp = invokeurl |
| dynamic: invokeUrl | "https://api.sendgrid.com/v3/mail/send" | function send_via_sendgrid (.ds line 35957) | 22 | sgResponse = invokeurl |
| dynamic: invokeUrl | "https://api.github.com/repos/" + repoOwner + "/" + repoName + "/contents/" + filePath + "?ref=" + b | function test_github_commit (.ds line 38017) | 11 | getResp = invokeurl |
| dynamic: invokeUrl | "https://api.github.com/repos/" + repoOwner + "/" + repoName + "/contents/" + filePath | function test_github_commit (.ds line 38017) | 21 | putResp = invokeurl |
| dynamic: invokeUrl | "https://www.zohoapis.com/creator/v2.1/meta/sosmmc/sos-referrals-app/form/Partners/fields" | function test_schema_connection (.ds line 38048) | 1 | response = invokeurl |
| thisapp call to unknown function | portal.profileForUser | workflow Employees/Portal_Access_By_Status (.ds line 40787) | 27 | v_Existing = ifnull(thisapp.portal.profileForUser(v_Email),"").toString().trim(); |
| thisapp call to unknown function | portal.assignUserInProfile | workflow Employees/Portal_Access_By_Status (.ds line 40787) | 34 | thisapp.portal.assignUserInProfile(v_Email,v_Target); |
| thisapp call to unknown function | portal.loginUserEmailid | workflow Encounter_PatientVisit/Diag_Session_Identity (.ds line 42318) | 6 | v_portalEmail = thisapp.portal.loginUserEmailid().toString(); |
| thisapp call to unknown function | portal.loginUserName | workflow Encounter_PatientVisit/Diag_Session_Identity (.ds line 42318) | 13 | v_portalName = thisapp.portal.loginUserName().toString(); |
| update target not resolvable to a form | v_T | function run_import_backfills (.ds line 31590) | 617 | update v_T |
| update target not resolvable to a form | v_target | function set_pvs_equipment_charge (.ds line 36470) | 38 | update v_target |
| update target not resolvable to a form | v_target | function set_pvs_equipment_charge (.ds line 36470) | 45 | update v_target |

## By kind

- dynamic: invokeUrl: 70
- thisapp call to unknown function: 4
- update target not resolvable to a form: 3
