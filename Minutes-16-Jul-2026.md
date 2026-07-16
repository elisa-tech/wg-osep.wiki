**Host:** Paul Albertella

**Participants:**  Daniel Krippner, Oscar Slotosch, Pete Brink, Vivith Parlattaya, Victor Lu

**Agenda**

\- Write up our presented 'position statement' in the OSEP docs portal

**Notes**

Reviewing [https://github.com/elisa-tech/wg-osep/pull/59](https://github.com/elisa-tech/wg-osep/pull/59)

Lighthouse WG Feedback from Gab:

- Who does ‘we’ refer to in the first title?  
- Should be more specific about what ‘approaches’ are covered  
- Clarify where ‘Linux’ means ‘vanilla upstream Linux’ rather than ‘any Linux-based OS’

Paul: Should we be trying to make a statement as a working group, or as ELISA?

Pete: Some of the statements are not subjective

Oscar: Compliance with safety standards is the equivalent of having a driving license. It’s something that you can measure, but it doesn’t guarantee safety.

Paul: It’s difficult to argue this for Linux, because it is not developed with compliance in mind, and does not have the same kind of systematic approach.

Oscar: It may be easier to do this using ISO PAS 8926, which allows Linux to be used in safety critical applications if the risks of doing so are analysed properly. You can potentially reduce the scope of what you need to qualify by showing which parts of the software are on the critical path (using call tree analysis). It distinguishes between two risk classes of pre-existing software: simple ones that can be qualified using the existing ISO 2662 8.12 approach, and more complex ones that require a different approach. This is expected to become part of version 3 of ISO 26262\.

- This is applied in the context of a particular safety-critical use case  
- Using the call tree analysis to identify which parts of the code are involved is a technique, but it is not sufficient because there are e.g. macros, common memory structures, etc  
- Developing or identifying tooling for understanding these inter-dependencies would be valuable 

Pete: Risk reduction measures come in many varieties \- the most straightforward being that the software is developed according to a standard. But we can apply risk reduction measures in other contexts \- additional mechanisms to your system, additional measures in the processes applied in the integration and validation of the system. 

- Post hoc risk reduction measures are potentially problematic because they cannot realistically address fundamental design flaws  
- The standards are predicated on following a fundamental engineering process, that is no different to what would be applied at a system of hardware level  
- These can be iterative

[https://github.com/elisa-tech/wg-osep/tree/main/Contributions](https://github.com/elisa-tech/wg-osep/tree/main/Contributions) 

 

Redrafted introductory text for PR:

---

Our starting position in this working group is that the resources that the Linux open source project provides are not sufficient by themselves to support safety claims about its use as part of an operating system in a safety-critical role.  This is for the simple reason that it has not been designed, implemented or verified with this purpose in mind.

---