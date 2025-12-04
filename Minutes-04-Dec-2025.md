**Host:** Paul Albertella

**Participants:**  Igor Stoppa, Pete Brink, Naga (Timesys), Victor Lu

**Agenda**

- Examples of testing and engineering hypothesis

- How can we more effectively share the outcomes of our discussions to  the wider community?

**Notes**

Example for discussion:

[https://www.codethink.co.uk/articles/externally-verifying-linux/](https://www.codethink.co.uk/articles/externally-verifying-linux/)

Igor: Did you develop these tests because you didn’t trust the upstream tests, or because they didn’t cover your test cases?

- Paul: Both. Or rather, we didn’t want to rely on the upstream tests as sufficient evidence, and we had some specific system-level test cases that are not covered

Pete: Some documentation on system testing would be useful as a starting point for this kind of exercise, but a lot of it is from the 80s

“Getting the ideas out there”

- Need people with credibility in the community  
- Need these people to understand and accept the message that we want to communicate  
  - e.g. Gab advocating for requirements in the kernel  
- Paul: Would also like to be able to be able to publish material as a starting point  
- Igor: In my case, needed to communicate the ideas independently because not always aligned with ‘ELISA’ position  
- Paul: Two layers: achieving some level of coherence in understanding within ELISA, and then being able to take that out to other communities  
  - Requires some level of willingness to engage, and patient continuous effort  
- Igor: Can we point at some tangible evidence that the efforts with Zephyr that made it more safe?  
  - Paul: Or that had some clear benefit?  
- Paul: My goal is to make it possible for people to use Linux in safety contexts, and part of that involves encouraging people to apply some engineering practices that help with that *and* are generally helpful or useful anyway  
- Igor: Danger that we (individually) talk about the parts we know or can address  
  - Paul \- when actually the solutions are a combination?  
  - Igor: More that advocating for your solution (e.g. applying requirements rigour in the kernel) isn’t necessarily a good idea   
- Pete: One problem with Linux is that it is built upon a maintainership model that is focussed on individual domain expertise \- and there is a barrier to entry as a result  
  - Understanding it sufficiently to make claims about it  
- Igor: That assumes that you want to enable a safety expert to analyse Linux, when it would probably better to have a Linux expert do the analysis  
- Victor: Could using something like [https://capec.mitre.org/](https://capec.mitre.org/) to collect software safety failure modes be useful?  
- Pete: The SWECOM [https://ieeecs-media.computer.org/media/education/swebok/swecom.pdf](https://ieeecs-media.computer.org/media/education/swebok/swecom.pdf) describes processes that are intended to prevent systematic failures  
- Paul: But this describes how to avoid errors that lead to problems, not descriptions of problems to avoid / prevent  
- Igor: My [document](https://github.com/elisa-tech/wg-osep/blob/main/Contributions/Interference_Scenarios_for_an_ARM64_Linux_System.pdf) describes some of the expected failure modes for Linux systems  
- Victor: If we could have machine-readable form of this kind of information