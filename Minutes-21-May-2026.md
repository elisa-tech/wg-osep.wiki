**Host:** Paul Albertella

**Participants:**  Igor Stoppa, Pete Brink, Pawel Wodnicki, Vivith Parlattaya, Daniel Krippner, Naga (Timesys)

**Agenda**

\-  What overall approach to enabling Linux in safety applications can we recommend?

**Notes**

Igor: Making something safe (or safe to use) with Linux doesn’t only involve doing this once, or for one specific version of the kernel: we need to consider how our recommended approach deals with the ongoing evolution of Linux (and the components we use it with).

- What criteria can we use to preserve the relevance of solutions and judge that they are still effective for a given version, configuration and integration of Linux

Igor: LTS is “a problem happening more slowly”: it doesn’t solve the problem completely

- LTS will expire, which means that new critical patches will not be available   
- Even if you want to use LTS, you should be aware of what is coming from mainline

Hardware integration and requirements will also constrain which version(s) you can use. 

Pawel: Once you ship, though, you are not going to update the kernel version

Pete: The minimal life expectancy defined by the CRA is 5 years \- or the lifespan of the product.

Pawel: In other contexts the minimum is 15 years \- even longer for civil engineering

This is one of the important factors to consider when selecting an approach for using Linux

Part 7 of ISO 26262 covers production, operation and service

Paul: The standards state that software isn’t really *maintained*: it is *changed*.

Pete: They also state that software errors are considered to be *systematic* rather than random (which hardware errors can be). Software also does not age.

Igor: It may not age, but its defects can be revealed over time. This particularly applies for security vulnerabilities.

Random vs systematic can be a ‘nit-picking’ difference \- complex systems can make it increasingly difficult to predict (or understand) problems

Pete: But managing complexity is one of the goals of design

Vivith: Software can’t be expected to manage all of the problems, but it should take into account the ways that hardware can fail

Pete: Yes this is very much covered by the standards.

Pete: Looking to Linux as the *source* of safety is a mistake: systems engineering demands that we design the system from the outside in. Understanding how Linux can fail to prevent or cause problems that have safety implications is essential.

Igor: Even a minimal configuration of Linux is too complex to comprehend completely by inspection and analysis alone. Understanding how a type of failure or fault affects a system using software fault injection can also help. 

Pawel: Issues will always arise in the field

Vivith: So hardware always needs to be a factor we consider when talking about Linux and safety?

Paul: Yes, we need a systemic approach, which includes hardware as a factor that we must consider. 

In OSEP we have not been trying to specify a “Linux for safety”, because there are so many system-specific factors that need to be considered. Instead we concern ourselves with approaches (processes) for using Linux in safety applications, and what common risks all Linux-based systems need to consider in this respect.

Igor: You need to have a strategy for dealing with apparently random failures, even if they aren’t truly random. 

Pawel: Yes: “Unknown unknowns”

Paul: For next time, I’ll attempt to bring our discussions on this topic together into a coherent document or set of slides, which we can review.