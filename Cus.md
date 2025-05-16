# Loan Officer Conditions Tab
This section is dedicated to tracking conditions set by the Loan Officer.

## 🔸 Section: Add & Track Conditions
Buttons:

Add Condition(s): Opens a modal or UI to add conditions manually.

Mass Update: Likely bulk updates statuses or assignment of conditions.

Send Conditions Email: Sends email to involved parties listing conditions.

## 🔸 Filter Options
Filter dropdowns like:

Filter by Assigned (User or Role)

Filters for condition status: New, Requested, Review

## 🔸 Data Grid (Empty State Shown)
Fields:

Name (Condition name)

Status (e.g., New, Requested, Cleared)

Created (Date)

Requested (Boolean or date)

ETA (Estimated time of resolution)

Assigned To (User/Role)

Action (Buttons like Edit/Delete/Reassign)

Currently, "No records found", indicating no conditions created yet.

📥 Ready for Lender Conditions
Subsection under "Loan Officer Conditions"

Meant for conditions that are ready to be submitted to the Lender.

Has button: Download Submission Document (likely aggregates condition details into a downloadable format).

✅ Cleared Conditions
Final stage of condition lifecycle.

Shows conditions that have been satisfied and closed.

📊 Right Panel: Data Tracker
Tracks all relevant expiration dates and date milestones.

🗓️ Expirations
Examples:

Appraisal Expiration Date

Credit Expiration Date

Income Expiration Date

WOE Expiration Date

These fields help avoid processing delays.

📅 Date Tracking
Critical process dates:

Application Date

Lock Date

Underwriting Submission

Commitment Dates

Docs Ordered/Received

CTC (Clear to Close), Funding, Closing Dates

All these are likely custom fields on the Opportunity or Loan object, editable inline from here.

🧠 Functional Purpose
This component enables Loan Officers and Processors to:

Add and manage conditions required to move the loan forward.

Track who is responsible for each condition and its progress.

Monitor loan timeline milestones to avoid expiration or delays.

Facilitate communication (via "Send Conditions Email") to ensure stakeholders are informed.

Visual workflow control, supporting multiple condition types (Loan Officer, Operations, Lender).