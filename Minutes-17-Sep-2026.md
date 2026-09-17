**Host:** Paul Albertella

**Participants:**  Pete Brink, Igor Stoppa

**Agenda**

- Write up our presented 'position statement' in the OSEP docs portal
- AOB

**Notes**

1) Position statement

I made some small updates to the introductory section, but have not found the time to make any more substantial changes. I suggest that we review the text and decide what remaining changes or additions are needed to land this PR.

2) AOB

Igor: I attempted to approach the kernel community with my memory solution in a different way:

[https://lore.kernel.org/ksummit/aqC1\_EGWSkFTQzM3@mit.edu/T/\#m4b388d96c226bfa68819c29772a477b2aacf82b3](https://lore.kernel.org/ksummit/aqC1_EGWSkFTQzM3@mit.edu/T/#m4b388d96c226bfa68819c29772a477b2aacf82b3)

Make it about security and integrity instead of safety.

Response was to suggest a BoF in the Safety track at Plumber, but the general impression was that it should be kept in a fork (“fork off”).

Pete: This is a pattern that has been seen in other industries (see [Innovator's Dilemma](https://en.wikipedia.org/wiki/The_Innovator%27s_Dilemma)). The kernel community is incentivised to keep the technology as it is because the maintainers’ expertise (and hence livelihood) is based on this.

Igor: Similar pattern with Rust in the kernel: maintainers don't want to have to learn a new language.

Paul: But Rust (and the realtime pre-empt functionality) show that change _is_ possible: it just takes a long time. But is the problem here that this is about a system-level issue? It attempts to address limitations in the design, which might not be of perceived value to the majority of users, but which potentially impact a lot of different areas.

Igor: The heritage of Linux in the 386 world may also be an obstacle: relatively independent components of a comparatively simple system. Systemic thinking is not natural (for all contributors), and not supported in the organisation into maintainerships. 

Igor: The basic idea is about “sustained qualifiability”: can we have checks like regression tests, but about preserving some critical *design* characteristics? These might be performance criteria rather than discrete, testable behaviours; you might not be able to ‘fix’ them, but you can (hopefully) monitor them and understand what impacts them, and what they impact. However, you then need to have evidence that your monitor can be trusted...

Paul: Yes, if we can identify things that we really care about, and have way to know when they may have been compromised, then we need to have faith in that monitoring mechanism.

Can we frame this in a way that makes people better able to understand it? Make the need for systematic process less broad: apply it to a smaller, critical part.