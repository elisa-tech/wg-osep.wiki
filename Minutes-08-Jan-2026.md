**Host:** Paul Albertella

**Participants:**  Peter Brink, Victor Lu, Igor Stoppa

**Agenda**

- Report on talks of interest from OSS & Linux Plumbers in Japan

- What topics / activities would we like to focus on this year?

- How can we more effectively share the outcomes of our discussions to  the wider community?

**Notes**

Victor: Can we continue the discussion of formal verification in open source from the TSC?

- How do we decide what approach / language to use?  
- e.g. https://lean-lang.org/

Pete: The safety standards do not require the use of formal languages like this, but it does describe some of the objectives of requirements management

- Focus is on defining the process and methodology that should be followed

Paul: Formal verification is not (always) a requirement, but it is one of the recommended methods that the standards recognise for software at higher safety integrity levels

Pete: Semi-formal and informal methods are other options that are described

**Talks of interest**

Igor: There were informal discussions that were of interest. For example, a conversation with a maintainer about encoding ASIL ratings of devices in the device tree. 

- e.g. NVIDIA’s approach is based on controlling access to resources (including peripherals) based on the ASIL level of the executing code

More details on NVIDIA’s approach ([Igor’s talk at Linux Plumbers](https://lpc.events/event/19/contributions/2132/))

- Introducing multiple memory maps within the kernel that are associated with different categories of code  
- Provides a solution to spatial interference, which can be built upon to address other potential categories of interference  
- e.g. You can prevent QM code from accidentally disabling the interrupts from a device with a safety role  
- If safety properties associated with a device could be encoded in the device tree, then this would make it possible to implement this

Pete: So the premise of this is still based upon the kernel as the entity making decisions about which processes and devices belong to different categories?

- Igor: Yes, but the code associated with this is small enough to be formally verified   
- Paul: And you hope to have the code making this possible accepted by the upstream kernel community?  
- Igor: Yes, but the timeline for this isn’t clear, and we are prepared to e.g. publish and maintain it as a fork

Pete: This sounds valuable for more than safety e.g. for security

- Igor: Yes, we are currently making memory write protected, but it could also make it read-protected. 

Igor: So thread is given a capability (e.g. ASIL-B) that dictates which memory maps it can access, which is granted when it is created

- Paul: What would prevent QM code from claiming a capability that it doesn’t merit  
- Igor: This is a build-time feature (tag) with a supporting compiler feature. This results in switches between capability on transition between functions of different integrity within the kernel.  
- Paul: What grants the capability to the thread or userspace process?  
- Igor: This is granted by the kernel when a process is created. i.s. a process / thread would need to be created (forked) from a process that already has the required capability; it can’t be claimed by a process that is created by a process that doesn’t.

Paul: Is this feature dependent on a particular compiler?

- Igor: No, it is a compiler plug-in

Igor: Also discussed with glibc maintainer some possibilities for applying similar thinking to data in userspace

Igor: This approach does not cover registers \- only memory-mapped data, but this can be protected using a hypervisor

Next time:

- What other features / approaches should we encourage the kernel to adopt?  
- Further discussion of the approach described by Igor