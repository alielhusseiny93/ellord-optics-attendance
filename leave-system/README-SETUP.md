# ELLORD OPTICS — Leave Registration System

## What's included
- `Code.gs`: Google Apps Script backend.
- `index.html`: Arabic employee-facing leave form, matching the attendance microsite style.
- `ellord-logo.jpg`: shared brand asset from the attendance repository.

## Important policy choices currently encoded
- Annual leave year is the calendar year (January–December).
- Allowance is 10 calendar days per employee per year.
- Both start and end dates count; weekends are included.
- A single leave request must remain within one calendar year.
- Requests are stored as `قيد المراجعة`; only manager approval deducts leave balance.
- Approved overlapping dates are rejected. The backend rechecks the balance on submission and approval.
- Existing historical form entries are retained as raw submissions and are NOT automatically deducted. This prevents missing end dates and duplicated requests from causing incorrect deductions. Admin should review and migrate valid historical leaves into `سجل الأجازات` as approved rows.

## Setup
1. Open the leave responses spreadsheet (`1bxmzku-yJjdgBa89-vvAvQ3WU_eSxAVY-0ZAKwwPyEg`).
2. Extensions → Apps Script. Create a separate Apps Script project (do not replace the attendance project).
3. Replace `Code.gs` with the supplied `Code.gs`.
4. In project settings, set timezone to `Africa/Cairo`.
5. Save, then run `setupLeaveSystem()` from the Apps Script editor. Authorize it. It creates `سجل الأجازات` and `إعدادات الموظفات`, seeds the roster, and generates unique leave PINs for staff not already registered. Read the execution log privately and communicate each PIN to its employee; do not share the log.
6. Run `setupLeaveAdmin()` from the same owner account to bind the manager account.
7. Deploy → New deployment → Web app. Execute as `Me`; access `Anyone`. Authorize and deploy. Copy the `/exec` URL.
8. In `index.html`, replace `ADD_LEAVE_APPS_SCRIPT_WEB_APP_URL_HERE` with that URL.
9. Copy `ellord-logo.jpg` from the attendance repository into the same folder as `index.html`.
10. Publish the new page from a separate GitHub repository or dedicated folder/site. Do not overwrite the current attendance `index.html`.

## Updating staff
Use the spreadsheet menu `ELLORD | إدارة الإجازات`. Adding, disabling, re-enabling, or rotating PINs updates the independent leave roster. Keep the `إعدادات الموظفات` sheet restricted to management.

## Manager approval
In `سجل الأجازات`, change a request by calling `reviewLeaveRequest(rowNumber, 'معتمدة', '...')` or `reviewLeaveRequest(rowNumber, 'مرفوضة', '...')` from Apps Script. The function rechecks overlaps and remaining annual days at approval time. Use the actual sheet row number (header is row 1). A later UI menu for approval can be added if needed.

## Historical leave migration
Before enforcing balance as live policy, determine which legacy requests should count. The source sheet has missing end dates for some 2025 rows and duplicate 2025 requests; therefore the script deliberately does not infer a debit from those rows. Migrate only validated dates to `سجل الأجازات`, setting status to `معتمدة`, and year to the calendar year. For 2026, the source contains 10 distinct dated leave days for Fatma, 14 for Habiba, and 2 for Nada, but these figures are based on recorded ranges—not confirmation of entitlement category or final approval. Validate before importing.