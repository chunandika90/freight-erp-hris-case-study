# Problem discovery

How the problems behind the ERP and the HRIS were found, which ones came first, and what was left out. Everything here comes from the private repositories: planning documents, the shared work journal, status notes and commit messages. The sources hold no interview notes. Requirements arrived as a flow diagram drawn by the company, chat notes, screenshots from staff, and a revision document. Where the sources do not say how something was found, this page says so or leaves it out.

## Starting point

- **ERP.** On 28 Aug 2026 the company approved a plan to move off spreadsheets. The repository starts on 31 Aug 2026 from an empty folder and a clickable prototype. The other developer made the first commits; I joined on 9 Sep 2026.
- **HRIS.** It starts on 29 Sep 2026 as a 57-screen clickable prototype in its own repository, kept apart from the ERP so the two histories do not mix.

## What the teams did by hand (ERP)

- The China warehouse admin updated a shared container sheet every day. Of its 36 columns, only 7 came from the warehouse agent's export; the rest were typed by hand or calculated.
- Customer service checked that sheet and coloured a marking code red in a daily report to mark a deal as closed.
- The packing list admin collected item lists from customers and posted product photos in WhatsApp groups for the import admin.
- Billing messages often went out by WhatsApp from a phone. The ERP's "sent" dates had to stay editable by hand for that reason.

## Where the spreadsheets broke

- Guessing the customer by cutting the agent's prefix off a marking code was wrong in 3 of 15 rows tested. One agent typo had only ever been fixed by hand in the sheet.
- The agent portal's English export used machine-translated headers. Volumetric weight was labelled "total gross weight".
- In the old invoice log, 9 payment cells held two or three dates each, one per instalment. A delivery-note date column held the text "SJ Manual" or "Cancel" instead of a date in hundreds of rows.
- When finance found a wrong CBM or weight, they overwrote the warehouse figure. The original number was gone if the customer disputed the bill, and the warehouse never learned the number had changed.

## Problems found after go-live

- A local delivery fee was recorded on 4 of 15 delivery notes in production. None of it had ever been billed. (Journal, 1 Oct 2026.)
- WhatsApp messages had stopped going out on 16 Sep 2026. Nobody noticed for two weeks: by 30 Sep, 89 had failed and 16 were waiting.
- One customer had six different freight prices in 30 days, so a fixed price per customer would have billed wrong amounts.

## What the HR side did by hand (HRIS)

- Every month attendance was exported and matched to salaries with spreadsheet lookups. Salary rules lived in cell formulas, and payroll ran on a hosted service apart from attendance.
- The office fingerprint machine produced a monthly Excel report.
- The first build showed the same gap again. Payroll read a stored days-present number while GPS attendance wrote to its own log, so a person could attend 20 days and still be paid for 22. (Commit, 8 Oct 2026.)
- On 12 Nov 2026 I wrote a revision document listing what went wrong in daily use: approved attendance corrections missing from the report, work hours set to 08:00–17:00 while the late penalty started at 08:30, leave granted before one year of service, and the income tax base.
- On 16 Nov 2026 I checked the tax calculation against the payroll table the company already used and changed the rule to match it.

## What came first, and why

**ERP.** The plan approved on 28 Aug set the order: database and input forms, then invoices, then WhatsApp, then delivery notes. The customer portal was added as phase 5.

- The main operations sheet was live, with about half its rows still in progress. Replacing it meant a cut-over, not an archive copy, so it came first.
- The company's flow document called one rule "the most important": goods do not leave before finance approves payment for cash customers. Phase 1 shipped a temporary version of that check before the delivery-note module existed.
- Reading the real sheet (1,401 rows) changed the plan on day one. Goods category belongs to each shipment, not each customer (84 of 479 marking codes had more than one). Prices are negotiated and change over time.

**HRIS.** "Attendance becomes salary, with no export and no lookup every month" was one of three promises on the prototype's login page, and the 8 Oct fix made it true. Phase 1 was cut to 28 of 45 menus. On 10 Oct 2026 a phase 1 summary with the menu list and an approval box was prepared for the company's sign-off.

## What was not built or was put on hold

- **Full container load (FCL).** Requested on 14 Sep 2026, put on hold on 15 Sep before any code. The request did not say how FCL is billed, which documents it needs, or what "internal finance" meant. Four questions were written down instead, including a request for the sample sheets.
- **Payroll and attendance inside the ERP.** A 12 Sep 2026 note kept payroll, income tax and social security out of the ERP for good. It also kept attendance on the office machine, because an ERP login works from outside the office and makes buddy punching easy. The HRIS was built later as a separate app with GPS and selfie checks.
- **Pre-ERP receivables.** The import was cancelled on 9 Oct 2026 because the balances could not be reconciled from a PDF summary alone. Production data was never written.
- **Backfill of old delivery fees.** The 4 old delivery notes were left as they were. The new delivery-fee invoice applies only to notes completed after 1 Oct 2026.
- **The WhatsApp outage fix.** It was deferred on 30 Sep 2026 to be fixed while running. The notes warned that six delivery messages queued since 18 Sep would go out with their old dates.
- **HRIS phase 1 menus.** 17 screens were switched off, among them loans, performance review, warning letters, announcements and anomaly detection. On 4 Nov 2026 the screens that were still mock-ups were hidden for good. A regional minimum wage field was removed on 8 Oct, and pay grades and field duty were removed on 30 Oct.
- **Accepted for the trial period.** The default PIN is the employee's birth date. The commit that added it (10 Oct 2026) says colleagues know birth dates and that the PIN should be random before real salaries go in. The case study lists it as a known issue.
