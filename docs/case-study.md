# Case study: Receptly AI Voice Receptionist

**A voice receptionist for salons and clinics that answers calls, books, moves and cancels Google Calendar appointments, and hands off to a person when needed.**

Portfolio project · designed and built by Hamza Alam Khan with an AI-assisted workflow (Claude Code) · Nov–Dec 2026 · [README](../README.md) · [Evaluation](../eval/results.md) · [Decisions](DECISIONS.md)

## The problem

Small appointment businesses miss calls while staff are busy or closed, and every missed call can be a lost booking. A voice bot that invents free slots or double-books is worse than voicemail.

## What I built

A speech-to-speech agent (LiveKit Agents with Gemini Live) reachable by phone number or a web button, backed by a FastAPI service that owns every business rule: opening hours, each staff member's schedule, service durations, buffers, holidays and a waitlist. It confirms by text and email, sends reminders, records a transcript and summary for each call, and reports in a Next.js dashboard what bookings it made and which calls came in after hours.

## Key decisions

- **"Never invent a slot" is enforced by the server, not the prompt.** Booking and rescheduling accept only slot ids that availability returned in the same call. A model can ignore a prompt; it can't get past a database check.
- **Read-back before booking**: a booking requires an explicit caller confirmation flag, and reschedule and cancel return a dry-run first.
- **Outcomes come from records, not the model.** Booked, cancelled and transferred are facts in the database; the LLM writes only the summary text.
- **Calendar events instead of free/busy**, because free/busy can't tell which stylist an event blocks on a shared calendar.
- **The agent is thin.** The API builds the instructions from the business settings, so changes apply on the next call without redeploying the agent.

## Challenges

- **Latency and wrong tool arguments with one voice model.** Live tests measured 0.5–0.7 s to first audio with the newer model against 1.2–1.3 s, and the older one sent the wrong argument names, so the default changed.
- **The recording notice was being dropped** when it came after "How can I help?"; it now sits mid-greeting and is repeated as the first rule.
- **Retired and overloaded models**: a fallback chain for summaries, no retries on 4xx errors, and a rule-based summary if every model fails.
- **Double booking under load**: a unique index covers both booked and rescheduled appointments.

## Results

From `make eval` in tools mode (30 scripted scenarios replayed against the real API and Postgres, run in CI on every push):

- 100% task success and 100% correct tool calls
- 0% invented slots (2 deliberate attempts refused)
- 0 double bookings, including 20 simultaneous attempts on one slot
- 100% handoff accuracy and guardrail pass rate (a wrong caller can't see or cancel a booking)

These replay ideal tool sequences, so they prove the server's guarantees. Conversation quality from free speech is measured by a separate LLM mode that needs API keys.

## Stack

Python, FastAPI, Pydantic, PostgreSQL with a job queue, LiveKit Agents and Cloud, Gemini Live, Google Calendar API, Twilio, Next.js with shadcn/ui, pytest and Playwright, Azure Container Apps (Bicep).

## Limits and next steps

Not deployed publicly yet; one business per deployment; Google Calendar only (Microsoft 365 is next); call recordings are off by design.
