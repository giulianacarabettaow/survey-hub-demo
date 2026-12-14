# survey-hub-demo

Survey Hub (demo)

A tracking dashboard and communications hub for an annual survey. This is a demo with fictitious data; the original runs on Google Sheets and Apps Script.

What it does
Salesforce sync: pulls the alumni list from a Salesforce report on a schedule (or from a CSV export), refreshing contact data without touching outreach statuses or notes.
123FormBuilder sync: reads survey responses through the Google Sheets integration, a webhook or a CSV export, and marks people as completed automatically, matching by email or ID.
Overview: live completion rate, progress toward a goal, pace and projection, and breakdowns by cohort, program and response history.
Alumni: searchable list with status, notes, contact history and flags for records that need updating in Salesforce.
Outreach: build a segment, preview the message, test it, and send by email or WhatsApp. Reminders can run automatically with limits on frequency and daily volume.
Why it matters

Survey follow-up was manual and spread across several tools. This connects the CRM, the survey and the messaging in one place, so the team can see who still needs a follow-up and avoid duplicate or missed contacts.

How it was built

I built the original with Claude, defining the requirements, directing the work and reviewing the results. The stack is Google Sheets, Apps Script, Salesforce reports and 123FormBuilder. This demo replaces the backend with in-memory fictitious data. Nothing here connects to a real system.
