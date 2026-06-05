# Daily Briefing Routine

Workspace repository for a Claude Code routine that generates a daily
catch-up briefing. The routine does not modify code; it uses connected
services (Calendar, Email, Slack) to assemble the briefing and may save
a copy to the /briefings folder in this repo.

## What the routine produces

A concise, scannable briefing covering:

1. Schedule — upcoming meetings with times, attendees, and prep needed
2. Important emails — unread emails grouped by urgency
3. Messages requiring response — DMs and mentions awaiting a reply
4. Action items — pending tasks and follow-ups from recent activity

Sections with nothing notable are skipped.

## Configuration

- Trigger: daily schedule (weekday mornings)
- Connectors required: Google Calendar, Gmail, Slack
- Branch policy: claude/ prefixed branches only
- Output: posted in the run session; optionally committed to /briefings
