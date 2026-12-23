# Hospital software: test report

Date: 23 December 2026. Tested on this PC (Windows 11, MariaDB 10.11, Python 3.13).
Code: GitHub version `65bdab7`, plus three fixes that are only on this PC.
Based on `Hospital-Software-Guide.pdf` and `Hospital-Software-Report.pdf`.

## Summary

- **Daily hospital work runs well.** A patient can go from registration or emergency to discharge.
- **It is not ready for real patients or real money.** There are 13 open bugs. Six of them are serious.
- **The worst new finding:** following the Guide's own order (final bill, then discharge) charges the bed days twice.
- **Three bugs are fixed** on this PC. They are not on GitHub yet.
- Testing used a separate copy with invented patients. Your own data was not changed by the tests.

## Test results

| Test | Passed | What failed |
|---|---|---|
| The project's automated tests (7 test files) | 237 of 237 | |
| Comparison of numbers and dates with PHP | all match | |
| Guide steps 1 to 13: registration to discharge | 64 of 65 | Advance is not deducted by itself |
| Guide Part 3: emergency, theatre, ICU, blood bank | 46 of 46 | |
| Guide pages 13 and 14: setup, roles, patient booking | 34 of 35 | Bug 5 |
| Report: privacy, security, money rules, speed | 22 of 22 | Missing controls are listed below |
| HR, insurance, purchasing, pharmacy returns, documents | 49 of 52 | Bugs 6 and 7 |
| Automatic actions | 40 of 43 | Bugs 3 and 4, and no critical result alert |
| Bed billing order and repeated refund | 1 of 3 | Bugs 1 and 3 |   
| Backup and restore | 1 of 3 | Bug 2 |
| Data links between modules (your database) | 46 of 47, and 27 of 27 extra links | One unused field is empty in demo data |
| Every kind of link on the screens, 12 roles | 2 of 12 roles with no refused link | Bug 11. No page crashed or was missing |
| Remove demo data | passed | Hand-entered patients were kept |

## Open bugs

### Serious

**1. Bed days are charged twice.**
If the final bill is raised before anyone presses "Post bed charges" or tries to discharge, the bill holds one "Bed charges" line. Discharge then adds the same days again and asks for the money a second time (1,000 paid, 1,000 asked again).
*Fix:* post the bed days before showing the bill form, and remove the old single line. File: `hospital/services/billing.py`, `unbilled_items()`.
*Until then:* open the admission, Account tab, press "Post bed charges to today", then make the bill.

**2. The app's Backup file cannot be restored.**
The restore stops with error 1906, and bed charges are lost if the error is ignored.
*Fix:* leave calculated columns out of the backup. File: `hospital/views/admin/backup.py`.
*Until then:* use `mysqldump`.

**3. The same payment or refund can be recorded several times.**
When several people press the button at the same moment, one bill took the same payment 2 to 4 times, and one refund was given up to 4 times.
*Fix:* lock the bill and check the amount again before saving. File: `hospital/services/billing.py`, `record_payment()` and `record_refund()`.

**4. The same stock can be sold several times.**
The last 10 tablets were sold 3 to 4 times when pressed at the same moment. Stock shows 0, so the error stays hidden.
*Fix:* lock the batch and check it inside the sale. File: `hospital/services/pharmacy.py`, `dispense()`.

**5. Adding staff fails if Employee ID is left blank.**
The screen says to leave it blank.
*Fix:* start the number counter after the staff that setup creates. File: `hospital/management/commands/setup_local.py`.
*Until then:* type an ID.

**6. Returned medicines are still charged.**
With "Pay later", stock comes back but the bill still asks the full price, even when everything is returned.
*Fix:* take returns off the amount to bill. File: `hospital/services/billing.py`.

### Other

**7. Patients can be booked on a doctor's approved leave.** HR leave and the booking screen are not connected: booking reads a list that nothing fills.

**8. New installs from GitHub stop with a database error** on MariaDB 10.11 (error 1901, `migrations/0002_critical_care.py`). I worked around it on this PC.

**9. An advance is not deducted by itself,** though the Guide says it is. Press "Adjust from advance" on the bill.

**10. A patient in and out of ICU on the same day** pays only the last bed's price.

**11. Some links lead to a "no permission" page:** the bill's Open button for doctors and nurses, "Full day" on Reception for several roles, and the admission link for the laboratory. Some demo notifications do this too.

**12. Lab and X-ray reports do not print the hospital's registration number.**

**13. Emergency patients get a UHID but no registration fee is raised.** The hospital must decide if it should be.

## Fixed on this PC

| Bug | Now |
|---|---|
| Reception's Confirm button did not work for online requests | The button is now **Approve** and works |
| ICU day could be charged at the ward price | Moving to ICU charges that day at the ICU price. A day already on a bill is left alone and staff are told |
| Unpaid registration fee was never followed up | It is on the bill form, on the waiting list and due before discharge. Paying it gives the UHID |

A new test file, `tests/test_fee_beds_reception.py`, checks these 18 ways.

## Automation

### Works by itself

- UHID after the registration fee is paid
- Lab results marked low, high or critical
- Stock goes down on a sale and up on a delivery or return
- Expired medicine is not offered
- Purchase orders show part received, then close
- Bed goes to cleaning after discharge or a move
- Planned operations and requests are cancelled at discharge
- Insurance money lands on the bill
- Approved leave fills the attendance sheet, and leave balance goes down
- Payroll is worked out, and a paid month cannot be run again
- Patient messages: token, call, prescription, charge, bill, reports, X-ray time, admission, discharge
- Emergency alerts to staff, and low stock on the dashboard
- Queue screen updates without reloading
- Password reset link, which works once
- Account locks after 5 wrong passwords
- Online payment confirmations from Razorpay, Cashfree and PayU, tested with made-up keys. Forged ones are refused
- Eight tokens at once all get different numbers, and one bed goes to only one patient

### Broken or missing

- Doctor alert for a critical lab result
- Safe handling of repeated payments, refunds and sales (bugs 3 and 4)
- Doctor leave blocking bookings (bug 7)
- Anything that runs on a clock: no nightly backup, reminders or daily summary exist in the code

## Risks named in the Report

| Risk | Today |
|---|---|
| Live site passwords | Not tested. This is the old PHP site. Change them now |
| One patient opening another's documents | Fixed in this version |
| Critical lab results | Still open |
| Allergies when dispensing | Still open |
| Discount limits | Still open |
| Second person for refunds | Still open |
| Daily cash closing | Still open |
| Automatic backup | Still open |

### The Report's own finish tests

- **Phase 1, safety and control: not met.** No critical alert, no discount approval, and the backup does not restore.
- **Phase 2, critical care: met.** One patient went through emergency, theatre, ICU, ward and discharge with one record and one bill.

## What to do next

1. Fix bugs 1 to 6 before anyone uses it for real money or patients.
2. Add the critical result alert and the allergy warning. These protect patients.
3. Add discount limits, refund approval and cash closing.
4. Change every password on the live PHP site.

## Not tested

- The live PHP site, and a page-by-page comparison with it
- Real payments, real email, HTTPS and a real server with many users
- Copying the live data across
- Modules that are not built

## All 123 requirements in the Report

"Works" and "Fails" were tested. "Partly" and "Not built" come from testing or from reading the code.

| Status | All | "Must" only |
|---|---|---|
| Works | 12 | 10 |
| Partly | 24 | 11 |
| Fails | 6 | 5 |
| Not built | 78 | 25 |
| Hospital task | 3 | 1 |
| **Total** | **123** | **52** |

| No. | Requirement | Priority | Status | Note |
|---|---|---|---|---|
| PAT-01 | Merge two records of the same patient without losing visits, bills or documents | Must | Not built | No merge screen |
| PAT-02 | Consent forms: ready templates for treatment, surgery and anaesthesia, with signature,... | Must | Not built | Upload only, no forms |
| PAT-03 | Print a patient ID card and wristband with a barcode or QR code | Should | Not built | No card or barcode |
| PAT-04 | Link family members, so one phone number can manage several patients | Should | Not built | No family links |
| PAT-05 | Follow-up list of patients due today, overdue or missed, with call notes | Should | Not built | No follow-up list |
| PAT-06 | Referrals in and out, with the referring doctor or hospital | Should | Not built | No referral screen |
| PAT-07 | Visitor passes with name, patient, time in and time out | Should | Not built |  |
| PAT-08 | Self check-in by QR code or kiosk | Later | Not built |  |
| CLN-01 | Printed discharge summary with diagnosis, treatment, medicines and follow-up date, signed... | Must | Not built | Summary is saved but cannot be printed |
| CLN-02 | Discharge checklist: doctor, nursing, pharmacy, billing and insurance each clear their part | Must | Partly | Only money and a running operation block discharge |
| CLN-03 | Nursing shift handover for each patient, given and received by name | Must | Not built | Nurses can write notes only |
| CLN-04 | Bed cleaning list after each discharge, with the time taken to make the bed ready | Should | Partly | Bed goes to "cleaning" by itself, time is not measured |
| CLN-05 | Screens to record doctor leave, so patients cannot be booked on those days | Should | Fails | Approved doctor leave does not block booking (bug 7) |
| CLN-06 | Special forms for eye, dental, children, heart, bone and other departments | Should | Not built |  |
| CLN-07 | Daily doctor round notes and nursing care plans for in-patients | Should | Partly | Nursing notes only, no doctor round notes |
| CLN-08 | Video consultation with a secure link and online payment | Later | Not built |  |
| DIA-01 | Alert the ordering doctor and ward at once when a result is critical, and record who saw it... | Must | Fails | Tested: no alert is sent |
| DIA-02 | Limits for critical results that a senior doctor approves for each test | Must | Not built | One fixed rule for every test, nobody approves it |
| DIA-03 | Sample barcodes, and recording of rejected samples with the reason | Should | Partly | Results can be sent back for repeat, no barcode or reason list |
| DIA-04 | Expected report time for each test, with a list of late reports | Should | Partly | Expected hours are stored, no late list |
| DIA-05 | Register for tests sent to outside laboratories | Should | Not built |  |
| DIA-06 | Attach and view scan images with the report | Should | Partly | A PDF or image can be attached, no scan viewer |
| DIA-07 | Register and form for pregnancy ultrasound (PCPNDT), if the hospital does these scans | Must | Not built | Required by law if the hospital does these scans |
| DIA-08 | Direct connection to lab machines and to the X-ray, CT and MRI image system | Later | Not built |  |
| SUP-01 | Show allergies on the dispensing screen and warn if a medicine matches one | Must | Fails | Tested: allergy is not shown when dispensing |
| SUP-02 | Register for controlled medicines with balance, prescription and two signatures | Must | Not built |  |
| SUP-03 | Warn about medicines that should not be taken together or are repeated | Should | Not built |  |
| SUP-04 | Wards request stock, stores approve and issue it, and wards confirm receipt | Should | Not built | Stores can issue, wards cannot request |
| SUP-05 | Automatic purchase suggestions for low stock | Should | Partly | Low stock is shown, no purchase suggestion |
| SUP-06 | Physical stock count with approval of differences | Should | Partly | Adjustments possible, no count or approval |
| SUP-07 | Add and edit item categories | Should | Not built |  |
| SUP-08 | Barcode scanning at sale and at goods receipt | Later | Not built |  |
| FIN-01 | Discount limit for each role | Must | Fails | Tested: 600 off a 650 bill was accepted |
| FIN-02 | A refund is requested by one person and approved by another | Must | Fails | Tested: one person did it alone |
| FIN-03 | Daily cash closing for each cashier: expected, counted, difference, handed over to | Must | Not built |  |
| FIN-04 | Refund an unused advance from the screen | Must | Not built | The code exists but has no button |
| FIN-05 | Treatment packages, such as delivery or cataract surgery, with what is included and what is... | Should | Not built |  |
| FIN-06 | Cost estimate before admission | Should | Not built |  |
| FIN-07 | Insurance pre-approval: request, documents, amount approved, extra requests and expiry | Should | Not built |  |
| FIN-08 | Document checklist for each claim, with reasons for rejection | Should | Not built |  |
| FIN-09 | Different price lists for insurers, companies and government schemes | Should | Not built |  |
| HRP-01 | Add and edit holidays, leave types and yearly leave balance | Must | Not built | Lists exist but have no screen |
| HRP-02 | Register of doctor, nurse and other licences, with a warning before expiry | Must | Not built |  |
| HRP-03 | Doctor payment by share or fixed fee, calculated from completed work | Should | Not built |  |
| HRP-04 | Staff training record, including fire safety and infection control | Should | Not built |  |
| HRP-05 | Yearly performance review form | Should | Partly | Targets and performance only, no review form |
| HRP-06 | Attendance from a fingerprint or face machine | Later | Not built |  |
| EMR-01 | Register an unknown or unconscious patient in seconds and complete the details later | Must | Works | Tested |
| EMR-02 | Sort patients by urgency using a standard scale approved by a senior doctor, with waiting time | Must | Works | Tested |
| EMR-03 | Record police (medico-legal) cases with a number, police details and injury notes that... | Must | Works | Tested. Changes are kept in the activity log |
| EMR-04 | Move the patient to a ward, theatre, ICU or home without entering the details again | Must | Works | Tested |
| OTM-01 | Book theatre, surgeon, anaesthetist and time, and block double booking | Must | Works | Tested, double booking refused |
| OTM-02 | Surgical safety checklist before anaesthesia, before the first cut and before leaving theatre | Must | Works | Tested, every point is needed |
| OTM-03 | Consent, pre-surgery fitness, anaesthesia record, surgery notes and recovery notes | Must | Partly | Surgery note works. No consent form, fitness or anaesthesia record |
| OTM-04 | Record implants and items used, and send them to stock and billing | Should | Partly | Items go to stock and bill. No implant record |
| ICU-01 | Hourly chart of vitals, fluids, drips and urine output | Must | Works | Tested |
| ICU-02 | Ventilator settings, lines and tubes, with the number of days in place | Must | Partly | Ventilator settings yes, days for lines and tubes no |
| ICU-03 | Standard severity scores and warnings when a patient gets worse | Should | Partly | Coma score and warnings only |
| ICU-04 | Readings taken directly from bedside monitors | Later | Not built |  |
| BLD-01 | Stock by blood group and component, with expiry date for each bag | Must | Works | Tested |
| BLD-02 | Block any bag that has not passed all required tests | Must | Works | Tested |
| BLD-03 | Request, sample check, cross-match and issue, with a second person confirming | Must | Partly | Matching works. The second person is only a tick box |
| BLD-04 | Record the transfusion and any reaction on the patient’s record | Must | Works | Tested |
| BLD-05 | Donor register with fitness check and next donation date | Should | Partly | Age and donation gap checked, no fitness form |
| MAT-01 | Pregnancy record with due date, visits, risks and tests | Must | Not built | Module marked "Soon" |
| MAT-02 | Labour and delivery record, and a newborn record linked to the mother | Must | Not built | Module marked "Soon" |
| MAT-03 | Birth details passed to the birth certificate | Should | Not built | Module marked "Soon" |
| DIL-01 | Book machine, chair and shift, with infection status kept separate | Must | Not built | Module marked "Soon" |
| DIL-02 | Session record: weight before and after, blood pressure, problems | Must | Not built | Module marked "Soon" |
| DIL-03 | Session packages linked to billing | Should | Not built | Module marked "Soon" |
| PHY-01 | Treatment plan with number of sessions, goals and progress notes | Should | Not built | Module marked "Soon" |
| PHY-02 | Session booking and billing | Should | Not built | Module marked "Soon" |
| VAC-01 | Schedule by age, doses given with batch number, and next due date | Should | Not built | Module marked "Soon" |
| VAC-02 | Due and overdue list with reminders, and a printed card | Should | Not built | Module marked "Soon" |
| AMB-01 | Request, assign vehicle and driver, record trip times and charge | Should | Not built | Module marked "Soon" |
| AMB-02 | Vehicle papers, servicing and emergency kit checks | Should | Not built | Module marked "Soon" |
| DIE-01 | Meal plan for each in-patient, showing allergies and medical limits | Should | Not built | Module marked "Soon" |
| DIE-02 | Kitchen list by ward and meal, marked when delivered | Should | Not built | Module marked "Soon" |
| HKP-01 | Cleaning tasks for beds and rooms, with start and finish time | Should | Not built | Module marked "Soon" |
| HKP-02 | Count of linen sent and returned | Later | Not built | Module marked "Soon" |
| CSD-01 | Track each instrument set through cleaning, sterilising, issue and use | Must | Not built | Module marked "Soon" |
| CSD-02 | Record the result of each cycle, and find which patients a failed set was used on | Must | Not built | Module marked "Soon" |
| EQP-01 | Machine list with location, warranty and service contract | Should | Not built | Module marked "Soon" |
| EQP-02 | Service and calibration dates, breakdown reports and downtime | Should | Not built | Module marked "Soon" |
| WST-01 | Daily weight by colour category, and the collection record with bag barcode | Must | Not built | Module marked "Soon" |
| WST-02 | Monthly and yearly report in the required format | Should | Not built | Module marked "Soon" |
| MOR-01 | Receipt, storage place, belongings and release with identity check | Should | Not built | Module marked "Soon" |
| MOR-02 | Block release of police cases until clearance is recorded | Should | Not built | Module marked "Soon" |
| ACC-01 | Record expenses with bill copy and approval | Must | Not built | Module marked "Soon" |
| ACC-02 | Supplier dues and payments, linked to purchase orders | Must | Not built | Module marked "Soon" |
| ACC-03 | GST summary, and profit and loss by month and department | Should | Not built | Module marked "Soon" |
| ACC-04 | Export to accounting software such as Tally | Should | Not built | Module marked "Soon" |
| CER-01 | Birth and death details in the form required for registration | Must | Not built | Module marked "Soon" |
| CER-02 | Medical and fitness certificates with a serial number and a doctor’s signature | Should | Not built | Module marked "Soon" |
| QLT-01 | Report an incident or near miss, with investigation and action taken | Must | Not built | Module marked "Soon" |
| QLT-02 | Track hospital infections, falls, bed sores and medicine errors | Should | Not built | Module marked "Soon" |
| QLT-03 | Audit checklists with a responsible person and due date | Should | Not built | Module marked "Soon" |
| FBK-01 | Complaint with owner, due date and reply | Should | Not built | Module marked "Soon" |
| MSG-01 | Automatic appointment, report-ready, payment and follow-up messages | Should | Not built | Messages inside the app work, no SMS or WhatsApp |
| MSG-02 | Approved message templates, delivery status and patient opt-out | Should | Not built | Messages inside the app work, no SMS or WhatsApp |
| REP-01 | Director’s dashboard with today, this month and last month side by side | Must | Not built |  |
| REP-02 | Every report can be filtered by date and department, and downloaded to Excel or PDF | Must | Partly | Date filter and CSV download, no department filter or PDF |
| REP-03 | A daily summary sent to management at a fixed time | Should | Not built |  |
| REP-04 | Clicking any total opens the records behind it | Should | Not built |  |
| SEC-01 | Unique login for every person, with strong passwords | Must | Partly | Own logins work. Demo logins must be switched off on a live site |
| SEC-02 | Two-step login for administrators, accounts and anyone working from outside the hospital | Must | Not built |  |
| SEC-03 | Secure connection (HTTPS) for all use | Must | Partly | Supported in settings, needs a real server to test |
| SEC-04 | Log of who viewed, changed, printed or exported patient information | Must | Partly | Viewing, changes and exports are logged and cannot be edited on screen. Printing is not logged separately |
| SEC-05 | Access removed on the day a staff member leaves | Must | Partly | Switching off an account ends access at once, but someone must do it |
| SEC-06 | Security check by an independent expert before going live, and then every year | Should | Hospital task |  |
| OPS-01 | Automatic backup every night, with an encrypted copy in another location | Must | Not built |  |
| OPS-02 | Restore test at least every three months, with the result written down | Must | Fails | Tested: the app's own backup cannot be restored (bug 2) |
| OPS-03 | Paper forms ready for emergency, medicine and billing, for use when the system is down | Must | Hospital task |  |
| OPS-04 | Battery backup and a second internet line for important counters | Should | Hospital task |  |
| OPS-05 | Monitoring that warns the IT person when the system is slow or stops | Should | Not built |  |
| USE-01 | Common pages open within two seconds on the hospital network | Should | Works | Tested on this PC: all 73 menu pages in under 0.1 seconds |
| USE-02 | Works on computer, tablet and phone, with clear text for older staff | Should | Works | Tested: 15 main screens fit a phone |
| USE-03 | Printouts carry the hospital’s logo, address and registration number | Should | Partly | Lab and X-ray reports miss the registration number. No logo on any |
| USE-04 | Hindi and the local language for patients and support staff | Later | Not built |  |
| DAT-01 | Move all live records from the old system, and compare totals before and after | Must | Partly | A copy tool exists. Not tested, it needs the PHP database |
| DAT-02 | Medical and money records are cancelled with a reason and never deleted | Must | Partly | Bills are cancelled, not deleted, but no reason is asked |
| DAT-03 | Keep records for the period the law requires, then archive them | Should | Not built |  |
| DAT-04 | Support for the ABHA health ID and standard health data exchange | Later | Partly | An ABHA number can be stored, no data exchange |
