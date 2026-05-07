**Host:** Paul Albertella

**Participants:**  Igor Stoppa, Pete Brink, Pawel Wodnicki, Daniel Krippner

**Agenda**

\-  What overall approach to enabling Linux in safety applications can we recommend?

**Notes**

Extending what does good look like? 

Igor: Problems with proposed solutions:

- Can you go all the way to the bitter end to prove that your solution is safe?

Paul: Monitoring solutions rely upon a means of detection to allow the system to respond to unacceptable behaviour (outside the specified parameters)

- If the detection mechanism is subject to the interference that it is intended to detect, does this compromise its effectiveness?

Pete: A monitor confirms that the nominal functionality (what the system is intended to do) is present, and triggers other functionality (mitigations) if nominal functionality is not present.

- Mitigations may be crude (reboot) or sophisticated (selectively restart processes)

Igor: What can you say with confidence about the observation?

- Graceful degradation and effective mitigation rely upon the availability of evidence about the failure \- both analysis of the failure at a design level, and quality or reliability of the observations \- and the effectiveness of the mitigation mechanism  
- A userspace monitor relies upon a number of other things, including but not limited to the kernel, so we would need to have a measure of trust in these dependencies as well as the monitor  
- The same thing applies to a monitor within the kernel, but userspace is harder (e.g. memory in the kernel is not swappable)

Pawel: It depends on what you are observing. 

Paul: What if we use kernel mechanisms like Electric Fence

- Igor: Some kernel features to help detect problems, then these may degrade the system performance.

Igor: What is our basis for trusting the kernel?

- We can only really trust parts to the extent that we have qualified them ourselves, and shown that our qualification holds in an integrated system  
- But ‘untrustworthy’ aspects of the kernel may be considered ‘contagious’, because they can interfere with the parts we want to trust, because the kernel is monolithic  
- Hence we need a mechanism outside the kernel to provide us with a basis for trust  
  - e.g. Use the MMU to enforce memory access within the kernel  
- This may still rely on trusting **part** of the kernel (e.g. the parts that correctly restores  the memory map for a task).