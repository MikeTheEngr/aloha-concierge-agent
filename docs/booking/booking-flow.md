# Booking flow

1. Booking intent detected -> goal set, step 1 complete.
2. One question: which treatment, or keep it general.
3. Safety check, once, in one message. Any flag ends the flow with a handoff.
4. Read the current date and time, then find free slots.
5. Offer 2 to 3 real 30-minute slots, Mon-Fri 9 AM-4:30 PM Central Time,
   never in the past.
6. Ask for a first name (contact detail optional, mentioned once).
7. Read back name, treatment, date and time; ask for confirmation.
8. Re-check the slot is free, then create the event on the booking calendar.
   No attendees, no notifications, no meeting link.
9. Show the confirmation card with: open the clinic's booking page, call,
   email the clinic (pre-filled, no health answers) and copy.

## Failure behavior
If the calendar lookup or event creation fails, the agent never claims a
booking. It says online booking is unavailable and shows the booking page and
call buttons.

## Permissions
Enabled: current time, find free slots, create event.
Disabled: delete, edit, calendar sharing, event retrieval.
