---
name: outlook-meeting-scheduler
description: 'Find a free meeting slot on the user''s Outlook/Microsoft 365 calendar and present 2-3 options, ready for the user to enter into their own calendar. Use this whenever the user wants to schedule, book, or find time for a meeting, asks "when am I free", "find me a slot with X", "מצא לי זמן לפגישה", "תבדוק מתי אני פנוי", "קבע לי פגישה", or gives a rough time window (e.g. "tomorrow afternoon", "next week in the morning", "השבוע הבא בבוקר") and wants a meeting placed there. Always use this skill for these requests even if the user doesn''t mention Outlook or calendars by name -- any request to coordinate a meeting time with one or more people should trigger it. Important: the connected Microsoft 365/Outlook connector is permanently read-only (a fixed Anthropic security policy, not a togglable setting), so this skill only checks availability and prepares options -- the user enters the chosen meeting into Outlook themselves.'
---

# Outlook Meeting Scheduler

Helps the user go from "I need a meeting with someone" to a short list of confirmed-available time options, so they can drop the meeting straight into Outlook themselves.

## Why this workflow, not auto-booking

The Microsoft 365 connector Claude has access to is read-only by design — it can search calendars and check availability, but it cannot create, edit, or delete events. This is a fixed platform limitation, not a permission that can be granted. Never call a create/update-event tool against the Outlook connector, and never tell the user a meeting has been "booked" or "created" — the user is the one who puts it in their calendar. Your job is the prep and the availability check, then hand them a clean set of options.

## Step 1: Gather what's needed

The user will typically give you this directly (per their own preferred flow) — don't over-ask if they already told you:

1. **Who** the meeting is with (name/email). If only a name is given, don't immediately ask the user for the email — search `outlook_email_search` for that name first (e.g. query the person's full name). Colleagues and regular contacts almost always show up in past correspondence, and the sender/recipient address in those results gives you what you need. Only ask the user directly if the search comes back empty or ambiguous (e.g. multiple different people with a similar name). This matters because the user often has several colleagues whose calendars are already visible to them in Outlook (shared or org-wide free/busy) — you don't need the user to explicitly "share" anything, you just need the right email address to query.
2. **How long** the meeting should run (e.g. "30 minutes", "an hour").
3. **Rough timing** if given (e.g. "this week", "next Tuesday morning") — otherwise default to searching the next 5 working days.

Defaults when unspecified:
- Working hours: 09:00–17:00, Sunday–Thursday (Israeli work week)
- Timezone: Asia/Jerusalem
- Search window: next 5 working days from today

## Step 2: Check availability

Use `mcp__bbcaef70-fef4-42e5-ab0a-0d7ad5920391__outlook_find_available_time` (or `find_meeting_availability`, whichever is loaded) with:
- `participants`: the email address(es) gathered in step 1
- `afterDateTime` / `beforeDateTime`: UTC bounds of the search window
- `durationMinutes`: from step 1

Both tools return a `nowDateTime`/`nowDateTimeLocalized` field with the authoritative current time. If that differs meaningfully from what you assumed "today" to be, redo the date-range calculation before interpreting relative phrases like "tomorrow" — don't silently use a stale date.

Slots come back as `{dateTime, timeZone}` pairs already in wall-clock form for the user's mailbox zone — present them as-is, don't apply an extra UTC conversion.

**Watch out for the working-hours trap**: these tools are not restricted to working hours and return the nearest chronological free slots first. If you pass a wide multi-day range in one call, the results tend to fill up with late-night/early-morning slots (both parties are "free" at 2am) before ever reaching a clean business-hours slot on day 2 or 3 — even with a high `maxCandidates`. To avoid burning several calls chasing this, convert the desired working-hour window (default 09:00–17:00 Asia/Jerusalem) to UTC yourself (e.g. 06:00–14:00Z in Israeli summer time, 07:00–15:00Z in winter) and either query day-by-day with those tight bounds, or pull one wider multi-day batch and then manually filter the results to slots that fall inside business hours on a valid workday (Sunday–Thursday) — don't just take the first N results at face value.

If useful for context, `outlook_calendar_search` can show what's already on the calendar around a candidate slot.

## Step 3: Confirm meeting format

Before finalizing the options, ask the user whether this should be an in-person meeting or a Teams call (unless they already said so). This affects how they'll want to set up the event, so confirm it explicitly rather than assuming.

## Step 4: Present 2-3 options

Give the user 2-3 concrete candidate slots where everyone is free, in plain local-time language, e.g.:

```
1. Wednesday, July 8, 14:00–15:00 (Asia/Jerusalem)
2. Thursday, July 9, 10:00–11:00 (Asia/Jerusalem)
3. Thursday, July 9, 15:00–16:00 (Asia/Jerusalem)

Format: [Teams / in-person, per step 3]
```

Keep it short — this is meant to be copied straight into a calendar entry, not a report. Don't add a "draft event" block unless the user asks for one; they just want the checked, ready options.

## Edge cases

- **No slot works for everyone**: say so plainly and offer to widen the search window (later hours, more days) rather than forcing a bad suggestion.
- **User only wants their own free time, no meeting yet**: skip the "who's the meeting with" question, search only the user's own calendar, and just report free windows.
- **User asks you to actually create the event**: remind them briefly that Outlook creation isn't available through Claude, and that they'll need to add it themselves — don't repeat this every time, just once per conversation.
