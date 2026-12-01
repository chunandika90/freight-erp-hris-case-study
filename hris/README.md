# HRIS

HR and payroll system for the same cargo company, about 30 staff (28 in the bundled sample list). One web app covers attendance by GPS and selfie, leave and permission requests, reimbursement, salary components written as formulas, monthly payroll and PDF payslips. The code is private; this page describes it.

![Payroll run for December 2026, demo data](screenshots/payroll.png)

## At a glance

- **What it is:** HR and payroll system for a company with about 30 staff, replacing a hosted payroll service: GPS and selfie attendance, leave, reimbursement, formula-based salary components, payroll and PDF payslips.
- **Stack:** plain JavaScript (one source file, Python bundle step), PHP 8 with strict types and PDO, SQLite (WAL) or MySQL, Leaflet, SheetJS, face-api.js, Node, PHP and shell test suites, Playwright, GitHub Actions.
- **My role:** built alone: requirements with HR and finance, payroll rules, code, tests, rollout.
- **How it was built:** 372 of 482 commits were made with Claude Code and carry its co-author tag; 94 are automated CI builds. I set the requirements, then reviewed, tested and shipped each change.
- **Period:** Sep – Nov 2026. It started on 29 Sep 2026 as a clickable prototype of 57 screens; the master branch had 257 commits by 30 Nov 2026.

## Why it replaced the hosted payroll service

The pitch on the prototype's own login page names the problem: attendance had to be exported and matched to salaries with spreadsheet lookups every month, and salary rules lived in cell formulas. Payroll ran on a hosted payroll service, separate from where attendance and requests lived.

The HRIS puts attendance, requests and salary rules in one database:

- Attendance becomes payroll input directly. No export, no lookup step.
- Salary rules are formulas over named variables that HR can read and change, each with its own test cases.
- Every amount on the payroll preview shows which variables and days produced it, and the payslip keeps the formula and variable values used.
- The company's own rules fit: attendance radius per work location, strict or loose attendance groups, approval chains from the org chart, a closing period from the 25th to the 24th, team bonuses, partial closing per employee.
- It runs on the hosting account the company already had.

## Modules

Three roles see three different menus: employee, supervisor and HR admin, plus a finance role and a super admin. In a local run the HR admin sidebar has 27 entries.

**People and organisation**
- Employee master: identity, contract type (fixed-term, permanent, probation, daily), fixed allowances, social security enrolment per programme, bank account, documents, photo. Identity fields left empty are counted as "incomplete data" instead of being guessed.
- Import and export of the whole employee list as `.xlsx` with an in-house reader and writer, and a preview step that marks bad rows before anything is saved.
- Departments, positions, an org chart built from each employee's "reports to" field, and an asset register.
- Employees propose changes to their own personal data; HR approves them on a side-by-side screen.

**Attendance (GPS and selfie)**
- Work locations with a map picker: drag the pin, the radius circle and the coordinates follow.
- Attendance groups with three modes: strict (reject outside the radius), loose (accept and flag), free (always accept). Distance uses the haversine formula, in the browser and again on the server.
- The recorded time is the server clock. The phone clock is stored only to flag drift.
- A selfie on check-in is matched against an enrolled reference photo with face-api.js in the browser. Rejected attempts are logged in their own table.
- A "suspicious attendance" report with 17 flag types, for example GPS accuracy worse than 1 km, coordinates identical to the office pin or to three earlier check-ins, moving faster than 150 km/h between check-ins, a GPS fix older than 10 minutes, phone clock more than 5 minutes off, and face mismatch.
- Import of the office fingerprint machine's monthly Excel report into the same attendance table.
- Work calendar with national holidays, office and remote schedules, and field-visit logging with start and end coordinates.

**Requests and leave**
- Leave, permission, sick leave, attendance correction, business trip, overtime and reimbursement, each with its own form rules.
- Approval chains of one or two levels taken from the org chart. Duplicate requests for the same day are refused.
- Leave balance kept as a ledger with year-end closing. Entitlement starts after one full year of service.
- Approved reimbursements go to finance as a disbursement batch with proof of payment.

**Payroll**
- Salary components written as formulas (next section).
- Payroll per closing period: proration, tiered late penalties, social security employee and employer parts, income tax (PPh 21) with the effective-rate table, team bonuses, partial closing per employee.
- A bank transfer file in the bank's import format and a detailed payroll export.
- Payslips as password-protected PDF, generated in plain PHP without a library, sent by email or WhatsApp. The email body never contains the amount.
- Income tax report.

**System**
- Audit log for every change, user and role management, "log in as" for HR with its own audit trail, module on/off switches, forced password change.

| Salary components as formulas | Work locations with map and radius |
|---|---|
| ![Salary components](screenshots/salary-components.png) | ![Work locations](screenshots/work-locations.png) |

| Employee view on a phone: face enrolment before the first check-in |
|---|
| <img src="screenshots/mobile-face-enrolment.png" width="320" alt="Face enrolment on mobile"> |

Screenshots come from a local run with SQLite. Employee names were replaced with made-up names before the screenshots were taken, and every salary figure is fictional. Map coordinates are the sample defaults (central Jakarta and a city in China), not office addresses. The company name under the logo and one job title were painted over for this repository.

## Formula-based salary components

Each component is a line on the payslip with a formula over named variables. HR writes it in a small expression language with Indonesian function names, as the UI uses them. The shape, with placeholder values:

```text
Base salary       = BASE_SALARY * PRORATE_FACTOR
Daily wage        = DAILY_RATE * DAYS_PRESENT
Attendance bonus  = IF(DAYS_ABSENT = 0 AND DAYS_LATE = 0; <fixed amount>; 0)
Overtime meal     = IF(OVERTIME_HOURS >= <n>; <fixed amount>; 0)
Position allowance = TABLE("Position allowance"; GRADE_ID)
Sales incentive   = TIERED_RATE(DAYS_PRESENT; "Incentive table")
```

- Functions include minimum, maximum, rounding, if, clamp, table lookup and tiered rate. Table lookup replaces the spreadsheet lookup HR used before.
- Per-person amounts (base salary, fixed allowances, social security bases) live in the employee record; the formula reads them.
- Each component carries test cases ("late twice gives 0"). They rerun whenever a formula changes. A failing component is computed as 0 and flagged on the payroll screen before closing.
- The payslip stores the formula and the variable values at the time of calculation, so any number can be traced later.

## Payroll flow

```mermaid
flowchart LR
    ATT[Attendance<br/>GPS, selfie, fingerprint import] --> VAR[Variables per employee<br/>days present, absent, late, overtime]
    REQ[Approved requests<br/>leave, sick, overtime, trips] --> VAR
    EMP[Employee master<br/>base salary, allowances, social security] --> VAR
    VAR --> ENG[Formula engine<br/>components + test cases]
    ENG --> PRE[Payroll preview<br/>each amount traceable]
    PRE --> CLOSE[Closing<br/>full or per employee]
    CLOSE --> BANK[Bank transfer file]
    CLOSE --> SLIP[PDF payslip<br/>email or WhatsApp]
    CLOSE --> TAX[Income tax report]
```

## Architecture

```mermaid
flowchart LR
    subgraph repo["Repository"]
        SRC["One source file<br/>UI, rules, sample data"]
        BUILD["Python build script"]
        SRC --> BUILD
    end
    BUILD --> BUNDLE["Committed JS + CSS bundle<br/>CSP script-src 'self'"]
    subgraph browser["Browser / phone"]
        SPA["Single-page app<br/>payroll engine, xlsx reader/writer,<br/>map, face matching"]
    end
    BUNDLE --> SPA
    subgraph server["PHP 8 on shared hosting"]
        API["One JSON entry point"]
        MOD["Modules: attendance, requests,<br/>leave, personal data, face, payslip, WhatsApp"]
        FILTER["Salary filter<br/>strips salary and bank fields<br/>for non-admin roles"]
        CORE["Core: config, PDO, auto schema"]
    end
    SPA -- "HTTPS + session" --> API
    API --> FILTER
    API --> MOD
    MOD --> CORE
    CORE --> DB[("SQLite (WAL) outside webroot<br/>or MySQL")]
    MOD -- "PDF payslip" --> MAIL["Email / WhatsApp"]
```

Deploy path: a push to the main branch triggers a GitHub Actions workflow that writes the web root plus a version file to a linear deploy branch. The hosting panel pulls that branch. The first request after the bundle changes makes the server copy the database to a backup folder, keeping the 10 newest copies.

## Data model

Tables are created and extended by the server on first use; there are no migration files. Most master data (employees, locations, components, calendar, payroll runs) lives in one JSON document saved with an optimistic lock. Records that grow every day have their own tables.

```mermaid
erDiagram
    accounts ||--o{ attendance : "check-ins"
    accounts ||--o{ attendance_rejected : "failed attempts"
    accounts ||--o{ requests : files
    requests ||--o| disbursements : "paid in"
    accounts ||--o{ leave_ledger : "balance"
    accounts ||--o{ data_change_proposals : proposes
    accounts ||--o{ field_visits : logs
    accounts ||--o{ team_bonus : earns
    accounts ||--o{ audit_log : "acts in"
    settings {
        string key PK "state = employees, masters, payroll runs (JSON)"
        text value
    }
    accounts {
        string username PK
        string employee
        string role "admin, supervisor, employee, finance, director, superadmin"
    }
    attendance {
        int id PK
        string type "in / out"
        float lat
        float lng
        float distance_m
        string decision
        string flags
    }
    requests {
        int id PK
        string kind "leave, permission, reimbursement ..."
        string status
        string approval_chain
    }
    leave_ledger {
        int id PK
        int year
        float days "+ entitlement / - usage"
    }
```

Table and column names are translated to English here; the real ones are Indonesian.

## Integrations

| Integration | What it does |
|---|---|
| face-api.js (in the browser) | Matches the check-in selfie against the enrolled photo on the phone. The shared host cannot run the model, so matching happens client-side and the server stores the result and the photo. |
| Leaflet + OpenStreetMap | Map picker for work locations and radius. |
| SheetJS | Reads the fingerprint machine's Excel report. |
| Email and WhatsApp sending gateway | Payslip PDFs. The WhatsApp token is stored in the database and is write-only on screen. |

## Technical decisions and why

- **One source file, built into a CSP-safe bundle.** The server sends `script-src 'self'`. The build moves all JS out of the HTML and rewrites inline `onclick=` handlers into data attributes handled by one delegated listener. It refuses to run if it finds an inline handler it cannot map. Libraries are served from the app's own folder for the same reason.
- **Salary filtering on the server.** Other people's salary and bank fields are removed before the JSON leaves the server, for every role except HR admin. Because the client saves the whole state back, saves from non-admins get those fields restored from the stored copy, so an employee cannot wipe everyone's salary.
- **Server time is the attendance time.** The phone clock is recorded only to flag drift.
- **Payroll as data.** Components are formulas with their own test cases, so HR can change a rule without a code change and see at once which component broke.
- **Leave balance as a ledger.** Remaining leave is computed from ledger entries, after a bug where the form read a stale counter.
- **Payslip PDF without a library.** The host has no Composer and a payslip is one A5 page, so the server writes the PDF objects directly.
- **Zero-ops schema and backups.** Missing tables and columns are created on first use, and the database is copied before a new version serves its first request.

## What I decided, what the agent did

Five moments from commit messages and the repository's status notes. Employee names are removed. How the problems were found is in [PROBLEM-DISCOVERY.md](../PROBLEM-DISCOVERY.md).

**9 Oct 2026: 45 menus cut to 28 for phase 1 (scope cut).**
- Decision: switch 17 screens off for phase 1, among them loans, performance review, warning letters, announcements and anomaly detection. Switch them off, do not delete them.
- Why: with every screen visible, people could not tell which ones were finished and opened each one to check. Switched-off screens keep running where payroll needs them (overtime rules), so phase 2 only needs the boxes ticked again.
- Agent: built the "Active menus" settings screen with the reason under each menu. Testing showed that the phase 1 default turned off the settings screen itself, the only way back in, so that screen is now always on.
- Source: commit 2026-10-09.

**9 Oct 2026: no reference photo means flag, not reject (design changed).**
- Situation: the selfie check rejected any check-in without a reference photo to compare against. No employee had one yet.
- Decision: accept the check-in and mark it "needs review", with the reason and the fix (upload a reference photo) on the review screen. The other checks stay strict: a dark image, a blank frame and a check-in outside the radius are still rejected.
- Why: on the first day of the trial every person would have been blocked, and the trial would have tested nothing.
- Source: commit 2026-10-09.

**16 Oct 2026: an old browser tab overwrote production data (production bug).**
- What happened: a tab opened before an update kept saving the whole state with old code. It overwrote production data three times in one hour: an employee's change request twice and an attendance-group migration once.
- Decision: the server refuses any save that does not carry the version marker it was based on, until the page is reloaded.
- Why: the old code in that tab could not protect anything.
- Follow-up on 20 Nov 2026: a newly registered employee vanished from the list 27 minutes later, on a save that did not include them. The server now refuses any save that drops an existing employee, except through the archive path, and logs the refusal.
- Source: commits 2026-10-16 and 2026-11-20.

**12 and 16 Nov 2026: the income tax base (requirement written by me, then changed).**
- Requirement: my revision document of 12 Nov listed fixes from daily use. One was the PPh 21 base: gross pay plus the employer-paid part of social security. In chat I decided to leave the old-age savings and pension programmes (JHT and JP) out of it.
- First rule, 12 Nov: the agent asked whether absence and late deductions lower the tax base. They did not by default; a switch could turn it on.
- Change, 16 Nov: I compared the result with the payroll table the company already used and reversed the 12 Nov rule. Absence deductions now lower the base, as they do in that table. Holiday allowance and bonus are taxed. PPh 21 is computed last, after every other line. The new rule was checked against two rows of that table.
- Agent: fixed a reported bug in the same pass. A pay line added after the run was frozen never got taxed, because a tax line of zero was not kept. It added tests for the base and the tax report.
- Source: plan file 2026-11-12, status notes 2026-11-12 and 2026-11-16.

**16 Nov 2026: faked GPS on check-in (risk I raised).**
- My note: a check-in from outside the office area can be faked with the browser's GPS.
- Decision: I approved the agent's proposal to score the signs and flag, not reject. Flags include no accuracy value, accuracy worse than 1 km, coordinates within 2 m of the office pin, identical coordinates on three earlier check-ins, a jump faster than 150 km/h, a stale or future GPS timestamp, and an IP that is not the office's. An office Wi-Fi IP can be set per location, with an optional strict mode that rejects.
- Why: browser coordinates can be faked, so the server judges the signs instead of trusting the position. HR reviews a "suspicious attendance" report.
- Agent: wrote the server checks, the report and tests. It left a note to check which IP production actually records before turning on strict mode, because the host may show its proxy address.
- Source: status notes 2026-11-16.

## What I learned

- **Put the security boundary on the server.** Hiding salary columns in the UI was not enough when the client saves the whole state; the filter and the restore-on-save had to live in PHP.
- **Write business rules as data with tests.** Formula components with test cases moved most payroll changes from code changes to HR edits, and a broken rule shows up before closing instead of on a payslip.
- **Anti-cheat on cheap hosting is a set of signals.** No single check stops a fake check-in. Server time, distance computed twice, browser face matching and 17 flags together give HR something to review.
- **Convenient defaults can be weak defaults.** The first password, PIN and payslip password were derived from the employee's birth date, which colleagues can guess. It is now written down as a known issue in the private repository.

## Limitations

- The sample employee list in the private source holds real names and job titles, which is one reason the code stays private.
- The first password, PIN and payslip password follow a guessable pattern, and the payslip PDF uses 40-bit encryption.
- A backup password set in the server config opens every account.
- On an empty database the app opens without a login until the first account exists; a fresh install must not be reachable from the internet.
- The full test tier depends on a private copy of the production database; there is no anonymised fixture for it.
- UI text and identifiers are in Indonesian.
