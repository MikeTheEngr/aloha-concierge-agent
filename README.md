<div align="center">

```
 █████╗ ██╗      ██████╗ ██╗  ██╗ █████╗      ██████╗ ██████╗ ███╗   ██╗ ██████╗██╗███████╗██████╗  ██████╗ ███████╗
██╔══██╗██║     ██╔═══██╗██║  ██║██╔══██╗    ██╔════╝██╔═══██╗████╗  ██║██╔════╝██║██╔════╝██╔══██╗██╔════╝ ██╔════╝
███████║██║     ██║   ██║███████║███████║    ██║     ██║   ██║██╔██╗ ██║██║     ██║█████╗  ██████╔╝██║  ███╗█████╗  
██╔══██║██║     ██║   ██║██╔══██║██╔══██║    ██║     ██║   ██║██║╚██╗██║██║     ██║██╔══╝  ██╔══██╗██║   ██║██╔══╝  
██║  ██║███████╗╚██████╔╝██║  ██║██║  ██║    ╚██████╗╚██████╔╝██║ ╚████║╚██████╗██║███████╗██║  ██║╚██████╔╝███████╗
╚═╝  ╚═╝╚══════╝ ╚═════╝ ╚═╝  ╚═╝╚═╝  ╚═╝     ╚═════╝ ╚═════╝ ╚═╝  ╚═══╝ ╚═════╝╚═╝╚══════╝╚═╝  ╚═╝ ╚═════╝ ╚══════╝
```

### AI Consultation Guide & Booking Assistant for Med Spas

**Safety-first · Never guesses · Books on a live calendar**

[Live agent](https://0mj5ac82vuai.run.agentplace.io) · [Demo video](PASTE_YOUR_LINKEDIN_LINK_HERE) · [Architecture](docs/architecture.md) · [QA plan](qa/qa-test-plan.md)

*Built in 72 hours for Agent Games: Main Street Edition (Agentplace)*

</div>

---

> Unofficial project built from the public website of Aloha Aesthetics
> (Austin, TX). Not affiliated with the business.

An AI consultation guide and booking assistant for a med spa, designed, tested
and shipped in 72 hours for **Agent Games: Main Street Edition** (Agentplace).
@Agentplace.io on linkendln.

> Unofficial project built from the public website of Aloha Aesthetics
> (Austin, TX). Not affiliated with the business.

**Live agent:** https://0mj5ac82vuai.run.agentplace.io/ (live until Jan 6, 2027)
**Demo video:** https://lnkd.in/p/e9Uydu2p 

## What it does
- Guides visitors to the right treatment one question at a time, with a live
  "Your plan" panel and a 4-step progress bar
- Runs a mandatory safety check before booking and hands anything medical to
  a licensed professional
- Checks live availability and books the consultation on a connected calendar
  (Mon-Fri, 9 AM-4:30 PM Central Time), with double-booking protection
- One-tap handoff: pre-filled email, call button and the clinic's own
  booking page
- Voice: read-aloud replies and a mic for spoken input

## Design principles
1. **Never guess.** It states only what the business publishes.
2. **Safety before booking.** Medical statements stop recommendations.
3. **Stay in scope.** No web search or browsing; off-topic questions are declined.
4. **Least privilege.** Calendar access is limited to three tools; delete and
   edit are disabled.

## Documentation
- [Architecture](docs/architecture.md)
- [Behavior spec](agent/behavior-spec.md)
- [Booking flow](booking/booking-flow.md)
- [QA test plan](qa/qa-test-plan.md)
- [Engineering notes](docs/engineering-notes.md)

## Note on the source
The agent's full instructions and knowledge base are not published. They
contain the clinic's own website content and the prompt design, which is the
core of this project.

## License
All rights reserved. Please contact the author before reusing any part.
