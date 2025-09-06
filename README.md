# Demo Medical Call Assistant

A medical practice call assistant that answers FAQs, books appointments to a calendar, logs call summaries, and can hand off to a human, built with Vapi.ai for the voice agent and Make.com for automation.

## Objectives

- Inbound call to a Vapi number answers with a clinical greeting (and emergency disclaimer).
- Agent can: answer common questions; propose 3 appointment time options; book to Google Calendar; log a lead to Google Sheets; text a confirmation; escalate to front desk if needed; and produce a call summary saved to a sheet.
- Make Scenarios:
  - “Vapi Tool Router” to handle tool calls (availability, booking, info, lead).
  - “Vapi Call Events” to ingest end‑of‑call report and save the summary.

## Part 1 - Setup Make.com

- Scenario A: Vapi Tool Router (Custom webhook trigger)
