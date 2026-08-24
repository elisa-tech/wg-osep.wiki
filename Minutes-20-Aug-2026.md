**Host:** Paul Albertella

**Participants:**  Oscar Slotosch, Igor Stoppa, Pete Brink, Ivan Perez, Arhit Suriyawongkul

**Agenda**

- Write up our presented 'position statement' in the OSEP docs portal

**Notes**

Igor: A statement is all well and good, but we need the evidence to back it.

Pete: ISO 8926 seems to be little more than a set of assertions about software, not proof.

Oscar: It is about classification of pre-existing software in relation to provenance and complexity.

Igor: Is there a danger of conflating provenance and equivalence? The onus should then be on the user to show that the use is equivalent

Oscar: Provenance in this case is about classification (P1, P2 or P3) relating to the processes that are applied in the development of the software. 

Paul: Yes, the vanilla Linux kernel might be classified as P3, but a specific integration (e.g. as part of a distro) might reasonably be classified as P2, based on a reasonable set of claims about the processes applied.

Igor: The process alone is not sufficient: we must also consider the target to which it is applied. Shouldn’t the complexity of the target affect our confidence in the effectiveness of the process? If we are talking about pre-existing software, we also need to consider its complexity, and how we are using it.

Oscar: Yes, the process expectations scale for different safety integrity levels. ISO 26262 has requirements on processes, but gives you flexibility about how they are applied and which tools you use. You then make an argument about whether your processes are compliant with the standard for a given ASIL expectation.

Pete: The fundamental overall process \- even for QM \- remains the same, and it is hard to argue that most open source projects follow an appropriate process.

Oscar: It is permitted to re-engineer pre-existing software to achieve the desired level of confidence. But this is relatively straightforward for a library, much more difficult and involved for a component like Linux.

Igor: Most of the tailoring I’ve seen tries to simplify the processes applied. But what if the ‘heavyweight’ processes described by the standard are not sufficient? If the standards were written with a relatively simple software component in mind, how can we be confident that they apply to Linux?

Ivan: We use some indicators collected from open source software projects to help characterise the risks in using it. Examples are frequency of contributions, how long it takes for a severe issue to be fixed.

Igor: These kinds of metrics are indirect \- how much love is this component getting \- which can be useful to know, but they don’t necessarily give you the information you need about the technical risks of using a component.

Oscar: Which standards are relevant in NASA?

Ivan: We use https://nodis3.gsfc.nasa.gov/displayDir.cfm?t=NPR\&c=7150\&s=2D 