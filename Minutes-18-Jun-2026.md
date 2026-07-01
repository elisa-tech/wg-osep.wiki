**Host:** Paul Albertella

**Participants:**  Pete Brink, Daniel Krippner, Vivith Parlattya

**Agenda**

- New (or resurfaced) topics for OSEP from workshop
- Write up our presented 'position statement' in the OSEP docs portal?
- How to progress 'publishing' content in docs portal
- Pick up 'lost' WG actions & topics identified in previous meetings
- Is it time for a fresh approach for this WG?

**Notes**

Pete: What was the feedback from the audience on our presentation?

Paul: Some pushback on whether or not ELISA can provide resources that safety application developers can directly use in their projects or products.

- ELISA is not creating a distro  
- We might document a process / procedure that they adopt

Vivith: Have ELISA surveyed participants to understand what they understand by safety? What are their safety requirements?

Paul: We haven’t done that specifically, but this is something that the vertical WGS (Automotive, Aerospace, Medical, Rail) are expected to provide.

- The Systems WG also describes some possible system architectures involving Linux e.g. running as a guest in a hypervisor, with an RTOS executing on a separate microcontroller.

Our provisional conclusion in this working group is that Linux is not viable as a safety-critical operating system in its own right. This means that *Enabling Linux in Safety Applications* means understanding the risks that using Linux entails, and designing system architectures that can manage those risks, with or without the involvement of Linux itself.

- It might be possible to make an argument for Linux in a safety-critical role for a lower safety integrity application by subjecting it to appropriate engineering process measures e.g. defining requirements, documenting design, etc  
- However the effort associated with this is always going to be vast, because the Linux codebase is so large and its set of functionality is so broad

Pete: There is often a stated belief that this can be achieved by doing enough testing, but there is always a question about ‘testing what, and why?’ 

- Safety requirements necessarily derive from a system context and the intended purpose of the system and its associated risks.  
- A set of requirements for an operating system with safety applications in mind might be possible, and might be easier with a discrete set of functions.  
- The most fundamental requirements for an OS in these contexts are measures / mechanisms to manage or detect interference between elements of the system, from spatial (memory) and temporal (scheduling) perspectives, and data communication between elements and with other systems. 

Paul: I’d like to write this up as a ‘position statement’ for OSEP, with some appropriate supporting evidence / argumentation.

- Propose it as a hypothesis and invite others to knock it down   
- Document our our reasoning for this

Vivith: Another important item that came up was the Safety Manual / Integration Manual concept. Integration Manual might be a more suitable concept for Linux. 

- Pete: This might be viable provided that the document clearly identifies the safety-specific parts

Paul: I was also interested in the Lighthouse SIG 

Action: Paul to write up notes from today as a GitHub PR