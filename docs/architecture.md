# Architecture

Visitor -> Landing page -> Chat view -> Agent -> Calendar connector -> Booking card

## Screens
1. **Landing page.** Full-screen slow-fading background, headline, four
   shortcut chips, chat bar with a mic icon. A chip or a typed message opens
   the chat view.
2. **Chat view.** Header (back, sound, start over), 4-step progress bar,
   centered conversation, and a "Your plan" panel (goal, downtime tolerance,
   timing, past treatments, safety check, shortlist).

## Agent layers
- **Persona and scope:** a single, warm assistant limited to one business.
- **Knowledge:** one published fact set, treated as the only source of truth.
- **Rules:** price rule, safety rule, one-question rule, scope rule.
- **Tools:** three calendar tools (current time, find free slots, create
  event). Web search, browsing and delete tools are disabled.
- **State:** goal, step and plan fields update live from what the visitor says.

## Booking path
Treatment -> safety check -> real free slots -> first name -> read-back ->
confirm -> event created -> confirmation card with handoff buttons.

## Voice
Browser text-to-speech for replies and browser speech recognition for the mic.
Only text travels over the chat connection.
