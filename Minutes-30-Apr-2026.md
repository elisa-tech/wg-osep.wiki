**Host:** Paul Albertella

**Participants:**  Igor Stoppa, Pete Brink, Pawel Wodnicki, Daniel Krippner

**Agenda**

- What approach can we take / describe?

**Notes**

***How did we get here?***

- People don’t want to pay for software  
- Linux is used everywhere else, why can’t we use it here?  
- The model we have for ‘what good (safe) looks like’ does not fit open source projects  
  - No formal quality management  
  - Prioritising time-to-market over certainty  
- These flaws are also present in product software development, but open source software doesn’t even pretend to follow the processes  
  - The licenses explicitly state that make no claim that it is fit for purpose

***What would good look like?***

- Can we use a ‘proven in use’ argument?  
  - No (explain why)  
- Surely the Linux development development process counts for something?  
  - Yes, but…

***What approaches are being tried?***

- Using a qualified hypervisor with a monitor running in a separate trusted partition side-by-side with the kernel  
  - Monitor needs to have visibility of key application, OS or system properties  
  - What it needs to observe depends on requirements of a given safety function or functions  
- Use a qualified set of components within the kernel, with proven freedom from interference, to perform the monitoring function  
  - With support from a hypervisor and/or hardware  
    - Exploiting MMU functions to isolate kernel threads (in ARM 64\)  
    - (Intel Management Engine is based on similar principles)  
  - Gives unconstrained access to everything in the kernel, but you need to build a ‘cage’ to provide the necessary independence from the failure modes of the function being monitored  
- Use a component in userspace to do to the monitoring  
  - Use it as a ‘canary’ that allows you to detect a problem, with an external supervisor (e.g. a hardware watchdog)  
  - Could use feature like SGX to detect interference (from a security perspective)  
- All of these rely on an external mitigation at the system level  
  - Inoperable while e.g. the OS is rebooting  
- How can we detect the problems before the system is no longer viable? 

***So what can we do?***

- We can’t use Linux as it is, or without some additional system component, and expect it to be ‘safe enough’  
  - See [Igor’s presentation at OSS EU 2025](https://osseu2025.sched.com/event/25VsB/identifying-safety-weaknesses-and-fault-propagation-in-the-linux-kernel-igor-stoppa-nvidia)
(read presentation [here](https://static.sched.com/hosted_files/osseu2025/5f/Identifying%20Safety%20Weaknesses%20and%20Fault%20Propagation%20in%20the%20Linux%20Kernel%20-%20Igor%20Stoppa%20-%20OS%20Summit%20Europe%202025%20.pdf) or watch talk [here](https://www.youtube.com/watch?v=gW0W9YPnsjI))
- Can a hypervisor make it safe?  
  - For some aspects, maybe, but not all  
  - Where device is provided as a passthrough, hypervisor adds little 

All of the strategies rely on us identifying what we need to monitor. 

- Many of these will be system- and application-dependent

Some common system properties that we can monitor 

- Memory utilisation  
- Interrupt rate  
- CPU utilisation  
- Scheduling behaviour  
- Disk space  
- Communication bandwidth / performance  
- Hardware properties  
  - CPU temperature  
  - Memory faults