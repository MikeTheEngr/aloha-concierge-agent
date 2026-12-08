# Engineering notes

## Web search leaked outside knowledge
QA showed the agent recommending local restaurants. Web search and browsing
were disabled at platform level and the scope rule was tightened.

## The first booking design over-promised
The first flow said it could not book, which looked like a dead end. The
agent now books on a connected calendar and hands the visitor to the clinic's
own booking page, without claiming the clinic confirmed anything.

## Voice stalled the chat
The first voice build sent audio over the same connection as chat messages,
and timeouts froze typing. Logs showed replies requesting server audio that
arrived after the page stopped waiting. Speech moved to the browser's
built-in text-to-speech and recognition, so voice can no longer starve chat.

## Status fields must not lie
The safety row once read "No flags so far" before any question was asked. It
now reads "Not asked yet" until the visitor answers.

## Least-privilege tools
Delete and edit calendar tools were enabled only for test cleanup, then
turned off before publishing.
