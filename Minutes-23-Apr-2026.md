**Host:** Paul Albertella

**Participants:**  Igor Stoppa, Pete Brink, Igor Stoppa, Pawel Wodnicki, Victor Lu

**Agenda**

- What overall approach to using Linux in safety applications can  we recommend?

**Notes**

Paul gave a brief recap of the notes we took last time. 

Victor suggested that adding some examples of the things we have tried (or seen tried) to illustrate the points.

Paul: Persuading the Linux development community at large to make generalised changes for our (the safety-focused community) benefit

Igor: Yes, but having hard evidence of a benefit to a large enough user base can help to convince people.

Pete: The examples of the ‘something else’ are effectively sidelining Linux in the safety argument. The claim is based upon something outside of Linux. Nothing is relying on Linux.

Igor: Also the value of Linux is the speed with which it is developed, and adopts new technologies, has some proven performance / success, and the fact that it is free.  

Paul: I think we should be clear that Linux has some established benefits in a number of contexts and domains, but that it isn’t **always** the best choice. The fact that it is free isn’t a sufficient argument.

Pawel: The availability of developers, the support for it with hardware \- or ease of adapting it to new hardware \- is also a reason why smaller developers turn to Linux.

- Also a tendency to delegate the ‘safety’ to other micro-controllers   
- Tended to strip down the Linux distros to a minimum

Igor: In some use cases there are technical motivations \- e.g. application developers needing to use e.g. CUDA to interact with a GPU (and use a GPU\!) that are not supported by less heavyweight devices and operating systems.

Paul: Also worth noting that the technical strategies that have been used to develop safe software on micro-controllers will not necessarily be useful or viable on Linux. 

Pawel: But having multiple cores available on embedded devices can mean that you can dedicate specific cores to safety processes.

Igor: But this kind of design concept can make people believe that they can deploy ‘safe applications’ on a Linux system like a cloud application. But this disregards the potential for interference because the kernel is involved in everything. And separate cores may also share memory, or have other coupling. 

Paul: So what are we recommending?

Pete: Rather than try to change Linux, make it easier for people to use Linux, and to understand how to avoid assigning safety responsibilities to Linux while still being able to use it as required for *their use case*.

Igor: And for a given use case or product, there isn’t always a clear winner. And there may not be one Linux (or approach to using Linux) that is suitable for all safety use cases. 

Next time?

- Pete: Draw up an agenda for the workshop and assign people  
- Igor: Write up our thinking and conclusions in an abstract (based on agenda)