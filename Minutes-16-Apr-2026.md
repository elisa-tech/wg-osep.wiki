**Host:** Paul Albertella

**Participants:**  Igor Stoppa, Daniel Krippner, Victor Lu

**Agenda**

- What approach can we take / describe?

**Notes**

Drafting a 'position statement' based on a draft written by Igor.

---

Observations from several years of ELISA activity:

### 1. Classification of attempts done as ELISA:

* Arguing that the quality, if not safety is already there  
* Trying to come up with configurations that are "safety friendly/compliant"  
* Trying to improve the quality of the kernel, influencing upstream processes

### 2. Outcomes

* Not enough evidence based on arguing from a “proven in use”, because no "one Linux": each version and configuration and application is a story of its own  
* Minimal configurations in reality are minimally specified, they just fall back on the defaults, which are usually not really good for safety  
* Upstream has turned out to be resistant to attempts to influence it in changing its processes toward formalized quality criteria.

### 3. Conclusions (based on the above)

* Despite having its own good processes, upstream is not aligned with formal definition of quality, let alone safety  
* Due to a lack of interest, and goals alignment, it is not reasonable to expect upstream to change its ways.

### 4. Questions

* Where to go next?  
* Shall we accept that these approaches are not fruitful?  
* Can we come up with other approaches that are compatible with formal qualification?

### 5. Proposed way forward

* Can we instead find a way to use what is available from upstream as-it-is? Leaving upstream ‘unsafe’ (as in not safety-qualified by design).  
* Can we take ownership of defining an objectively measurable approach that relies on something other than upstream code?  
* Can this ‘something else’ carry the burden of being safe, and thus act as a monitor/controller of the unsafe upstream code?  
* This ‘something else’ needs to address the ‘process gap’ as well as any technical gaps. 

---

Examples: both Elektrobit and NVIDIA’s publicly announced solutions

Involve solutions both inside and outside the kernel, which protect themselves from interference that can compromise the objectives or integrity of the solution. This essentially means having a monitoring function that is: 

* not exposed to the interference that it is trying to detect or prevent, or such interference can itself be detected  
* sufficiently decoupled from the kernel to avoid wholesale qualification of the kernel

What this means depends on:

* The classes of interference that we need to protect against  
* The function being protected and how interference needs to be mitigated  
* The degree of integration with the kernel needed to detect or mitigate interference  
* The resources within the kernel that are required to achieve detection or mitigation

By developing all elements of the ‘something else’ solution (inside and outside the kernel) in compliance with some suitably rigorous process, and demonstrating that they are sufficiently decoupled and/or independent of the kernel, it should be possible to qualify a solution without having to qualify (all of) the kernel.  

Paul: If the ‘inside’ part was accepted upstream, there might be a challenge to maintain the solution in a qualifiable form. Would it be possible to define a ‘contract’ defining what the  upstream community would need to do to maintain it in this state.

Igor: The ‘contract’ idea would need a suitable ‘carrot’ to make the upstream community inclined to accept the work involved in maintenance. Mutual advantage.

Daniel: This means that the work involved in maintenance needs to be scalable and manageable for ‘regular’ contributors.

Next: 

- Paul to ask Pete for review on this
- Is this something that we could present at the ELISA workshop?