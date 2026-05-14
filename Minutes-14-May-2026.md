**Host:** Paul Albertella

**Participants:**  Igor Stoppa, Pete Brink, Pawel Wodnicki

**Agenda**

\-  What overall approach to enabling Linux in safety applications can we recommend?

**Notes**

Extending what does good look like? 

Pete: The monitor approach is well-established

- EGAS: A well-established example of this, with a challenge-response between the monitored system and a watchdog

Igor: There is a similar mechanism in the kernel (IMA) used for remote attestation

Pete: Requires independence of the monitoring system for the monitored system

Igor: Also requires a trusted hardware element

Pete: EGAS also includes a hardware-checking aspect

What this model has in common with the solutions being offered for Linux is that the Linux-based system is not necessarily having its ‘safety’ qualifications enhanced, except insofar as it interacts with the external trusted component

- Some part of the Linux-based system might need to be enhanced (or have some way to justify confidence in) in order to support the interaction reliably  
- Applying the scientific method to identify, evaluate and (where possible) reduce the risks associated with using these parts of the Linux-based system for this purpose

These give use a set of first principles for using Linux safely

An alternative model uses a hypervisor to provide the necessary independence between the Linux-based system and a monitor.

- Igor: But the hypervisor also needs to have a watchdog 

This provides a backstop for detecting temporal interference: if the monitor doesn't pet (and respond correctly to challenges), then the watchdog is triggered

- But to ensure that specific tasks are running correctly, the monitor task needs information about their scheduling
- Paul: Approach we have explored is having realtime-scheduled tasks provide the monitor with data, but this adds an overhead

[EBPF](https://ebpf.io/) provides a way to monitor behaviour from within the kernel

- Runs in a privileged sandbox within the kernel, which limits behaviour and what can be accessed
- Has an defined instruction set, JIT compiler, and verification engine, allowing programs to be written for execution in this special environment  
- Can use this as a means to monitor e.g. tasks with realtime scheduling requirements  
- Problem: how would we know if the monitoring functionality is working?

Knowing when to stop with this process of incremental risk reduction by examining monitoring mechanisms (and similar) is about achieving ‘tolerable risk’ targets.

The probability targets in the standards are derived from actuarial tables ([https://www.ssa.gov/oact/STATS/table4c6.html](https://www.ssa.gov/oact/STATS/table4c6.html)), which are effectively attempting to reduce the risk of death associated with use of a product to equivalent to the general risk of death for ‘being a human’.

The complexity of the solutions is also a factor to consider. 

- A very complex monitor could add a new dimension of risk, but if this simplifies the risk profile of the system as a whole, this might be justified

Signpost the audience to a good discussion of risk

With this as our conclusion, how do we frame it in the presentation?

- Present it with the reasoning and background that led to it

Pawel: Risk tolerance is different between industries

- The environment and operator may also influence what constitutes tolerable risk 