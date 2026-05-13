## What overall approach to enabling Linux in safety applications can we recommend?

### Session proposal

What can we conclude from several years of discussions in the OSEP working group?  

* Are the well-established uses of Linux in other contexts and domains relevant when making claims about it in safety applications?  
* Can safety projects make claims based on the processes followed by the Linux project and other open source communities?  
* Can ELISA encourage the Linux kernel community to adopt more rigorous processes that might strengthen such claims?  
* Can ELISA create specific resources, such as minimal Linux configurations, which projects can use as a starting point for making claims about Linux in safety applications?

OSEP are writing up our conclusions from considering these and other questions and possible approaches, and from observing the outcomes of applying or investigating these. 

We will present the results of this and describe the approach(es) that we would recommend. The intention is for this to be followed by a discussion, to gather opinions and suggestions from the other working groups and the wider ELISA community. To facilitate this, we also aim to publish a draft of our conclusions and recommendations in advance of the workshop.

### Draft presentation content

***How did we get here?***

- People don’t want to pay for software  
- Linux is used everywhere else, why can’t we use it here?  
- The model we have for ‘what good (safe) looks like’ does not fit open source projects  
  - No formal quality management  
  - Prioritising time-to-market over certainty  
- These flaws are also present in product software development, but open source software doesn’t even pretend to follow the processes  
  - Licenses explicitly state that no claim is made that the software is fit for purpose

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
  - (See Igor’s presentation from Amsterdam)  
- Can a hypervisor make it safe?  
  - For some aspects, maybe, but not all  
  - Where device is provided as a passthrough, hypervisor adds little 

***What needs to be monitored?***

All of the strategies rely on us identifying what we need to monitor. Many of these will be system- and application-dependent. 

Some common system properties that we can monitor include:

- Memory utilisation  
- Interrupt rate  
- CPU utilisation  
- Scheduling behaviour  
- Disk space  
- Communication bandwidth / performance  
- Hardware properties  
  - CPU temperature  
  - Memory faults