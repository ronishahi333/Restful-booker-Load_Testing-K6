---
name: excel-formatter
description: Build a security audit report as a formatted Excel workbook (.xlsx) with four sheets — Summary dashboard, Findings, Rejected Candidates, Checked – Clean. Use WHENEVER the user wants to create, fill, convert, restyle or update a security audit workbook, pentest/vulnerability findings tracker, remediation tracker or security review spreadsheet, including turning notes, CSV or pasted findings into it, or making a blank template — even if they just say "audit Excel" or "put these findings in the audit workbook".
---

# Security Audit Workbook

Build the workbook with openpyxl, following the xlsx skill (/mnt/skills/public/xlsx/SKILL.md). Main rule: keep technical evidence separate from business impact, so developers and managers can both use the report.

## Sheets (in this order)

**1. Summary** (blue tab). The page management reads.
- Title "SECURITY AUDIT REPORT": navy band, white bold text.
- Audit info block on light grey: project, scope, audit date, auditor, report status.
- KPI cards: Total, Open, In progress, Fixed.
- Severity cards (Critical, High, Medium, Low, Info) and priority cards (Critical, High, Medium, Low).
- Status doughnut chart and severity bar chart.
- Small legend explaining priority and severity.
- Every number is a COUNTIF/COUNTA formula on the Findings sheet. Never type a count in.
- Hide gridlines. Set it to print on one landscape A4 page.

**2. Findings** (red tab). Columns, in this order:
Audit ID (SEC-01), Title, Priority, Severity, Change Risk, Who Could Exploit It, Location, Problem, Steps To Reproduce, What To Build, Suggested Fix, Blast Radius, Acceptance Criteria.
- Location is `file:line`, or just the file when there is no line.
- Priority, Severity, Change Risk and Status get dropdowns.
- The font color should be black for the rows of Priority, Severity and make it bold. 
- Do not the leave the fields blank in the Severity column, even if severity is 'Info' it should show. 

**3. Rejected Candidates** (orange tab). Columns:
Candidate ID, Area / Location, Potential Issue, Audit Observation, Reason for Rejection, Final Assessment (Rejected / Not a vulnerability).
- Final Assessment is a green label.

**4. Checked – Clean** (green tab). Columns:
Check ID, Area Checked, What Was Checked, Expected Result, Actual Observation, Final Result (Clean / Passed).
- Final Result is a green label.

## Allowed values
- Priority: Critical, High, Medium, Low
- Severity: Critical, High, Medium, Low, Info
- Change Risk: High, Medium-High, Medium, Low
- Status: Open, In progress, Fixed, Accepted risk, Won't fix

## Formatting (all sheets)
- Font: Calibri. Main title 18–22 pt bold, section headings 12–14 pt, headers and body 10–11 pt.
- Table header row: navy #17365D, white bold text.
- Alternate rows: light blue-grey #EAF0F6. Borders: thin light grey #D9D9D9.
- Text wrapped and top-aligned. Dates DD-MMM-YYYY. Zoom 90%.
- Freeze the header row and turn on filters on the three table sheets.
- Label colors, applied with conditional formatting so they change when a value is edited:
  - Severity: Critical #C00000, High #ED7D31, Medium #FFC000 (dark text), Low #4472C4, Info #A6A6A6.
  - Priority: Critical red, High orange, Medium yellow, Low blue.
  - Status: Open red, In progress orange, Fixed green #548235, Accepted risk grey, Won't fix dark grey.
- Set row heights from the text length. Excel does not auto-fit rows that a script wrote.

## Output 
- Save the excel file inside of the security-docs folder. If the security-docs folder doesn't exists create it on your own

## Writing the content
- **Title:** short and understandable, imperative, under 70 characters.
- **Change Risk:** how risky the FIX is to ship. This is not the severity of the problem.
  **Location** show the path of the file where it is affecting
- **Who Could Exploit It:** the principal who could actually abuse this, in a few words.
- **Problem:** what is wrong and why it is exploitable, naming the setting, default or call that causes it.
- **Steps To Reproduce:** numbered steps, one action each. Leave blank rather than inventing a host, URL or credential.
- **What To Build:** the end-to-end behaviour once the hole is closed, from the user's perspective, not a layer-by-layer implementation list.
- **Suggested Fix:** concrete changes, smallest effective first, each starting with a verb.
- **Blast Radius:** what the fix touches: which users, flows and surfaces.
- **Acceptance Criteria:** verifiable checks, at least one that fails today and passes once fixed.
- **Severity** set severity as Critical, High, Medium, Low, Info
- **If only severity is given,** set priority as Critical → High →, Medium, Low, and tell the user.
- **Bullet Points** If there are multiple sentences or issues break down using the bullet to make it easier to read in every columns
- **Status** To be skipped from the findings sheet

## Finish
Run `python /mnt/skills/public/xlsx/scripts/recalc.py <file>` and confirm it reports `success`. Check that the Summary counts match the findings, then present the file.