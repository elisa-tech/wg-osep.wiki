**Host:** Paul Albertella

**Participants:**  Victor Lu, Yassine Cherni, Mikel Azkarate-askatsua, Igor Stoppa, Daniel Krippner

**Agenda**

- Write up our presented 'position statement' in the OSEP docs portal

**Notes**

https://github.com/elisa-tech/wg-osep/pull/59

Discussed the context for the document we are working on.  

Igor: Linux Features working group is working on a detailed description of the memory management subsystem. This makes plain the complexity of this (and other) subsystems, the challenge of testing it thoroughly enough, and the challenge of describing and defending the design. But because it is all open source we can identify where we depend on particular aspects / functionality and target this for targeted testing.  

An interesting aspect of memory management is that a memory page (or fragments or cached pages or fragments) allocated to a single CPU core is effectively protected from some classes of interference, while your process has the CPU. There are also different classes of memory (e.g. on contiguous pages) that are handled differently.

This means that the set of interacting algorithms involved in memory allocation and release, and the event-driven inputs that drive them, are so complex that predicting which memory will be used in any given process becomes almost impossible.

Add to this randomised offsets of memory space, which are designed to enhance security, and the additional factors associated with the linker that built the binaries, and we can reasonably argue that a Linux system is effectively non-deterministic. 

This means that an appropriate strategy for controlling the behaviour of a Linux system to achieve your specific goals, requires monitoring and proactive or reactive intervention as well as careful configuration and an understanding of the design. 

This is some important background to the point about testing: you cannot only rely on the ‘back box’ interfaces available when testing the kernel, because observing some of the internal states of the kernel will be essential to confirm the effectiveness of your testing. Unless you can correlate the internal states that you expect to result in a given scenario, based on your understanding of the design, then you cannot confirm that your expectations are valid. 

A hypervisor suffers from this kind of observability problem: it prevents information from escaping as well as undesired interactions.  

Igor: The ‘best efforts’ model that informs Linux (and other FOSS) development is a bad fit with the expectations of organisation that inform the standards. But also the scale of the technical challenges that working with Linux and multi-core, multi-node systems is much greater than with the microcontroller context that the writer of the standards expected. 

Paul questions I wanted to consider with the document:

- Do the sections that we have cover all the relevant topics?   
- Is the intent of the document clear?  
- Does this help newcomers to ELISA to understand the territory?

Igor: If we can clearly describe the starting point with Linux, then that will help people to understand the challenges, and what is or is not possible.  