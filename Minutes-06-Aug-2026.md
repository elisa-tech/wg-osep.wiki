**Host:** Paul Albertella

**Participants:**  Oscar Slotosch, Igor Stoppa

**Agenda**

- Write up our presented 'position statement' in the OSEP docs portal

**Notes**

Reviewing [https://github.com/elisa-tech/wg-osep/pull/59](https://github.com/elisa-tech/wg-osep/pull/59)

Discussion re: Gab’s first comment

Igor: Safer to start from the assumption that Linux is not safe, and focus on how to argue and provide evidence that your use of it is safe.

Oscar: Difference between ‘safe’ and ‘compliant’. We provide evidence to show that we have applied measures compliant with a safety standard in order to  make a case that our product is acceptably safe (safety case). This does not need to start from scratch: if you have evidence relating to aspects of Linux that can be reused for this purpose that is perfectly acceptable. 

Paul: So the problem is that the evidence we have available from the Linux project  (and other other open source communities engaged with Linux)  is incomplete and does not qualify as applicable evidence by the terms of the standards.

- update text to extend “Linux open source project provides” to include other open source / public domain sources

Igor: We should try to qualify what is applicable and relevant for evidence. Unless you publish the information about how to reproduce your results (or that you used to arrive at your conclusions) alongside the source code, then the evidence is not complete.

Paul: Yes, the source (and build and test) code does not capture all of the relevant evidence that is necessary. 

Igor: Also, without specific mechanisms that you can point to that are responsible for enforcing safety with relation to other components, you need to provide safety-related evidence for all of the components. 

Paul: So an architectural framing is necessary to justify this kind of claim.

Oscar: The problem with Linux is that the standards’ approach to pre-existing software was envisaging re-use of libraries, but ISO 26262 3rd edition will improve this to be better applicable to complex components. Three different classes of components are distinguished, as in ISO PAS 8926\.

Igor: But simply having a way to frame a compliance case for a product involving Linux is not the same as making a technical safety case for the system design, and the role that Linux fulfils in it. 

Oscar: Risk reduction is the basis of the safety standards: they list  recommended measures that should be used in the development and verification of the software to achieve a reasonable level of risk. e.g. Statement coverage vs MC/DC coverage in unit testing, depending on the risk associated with the system/function involved.

Igor: But what if your risk assessment approach or evidence is flawed? How can you account for the possible consequences of this in your system design?

Oscar: This is accounted for by measuring the operation of safety mechanisms in the field and using concepts like Safety Performance Indicators.

Igor: Also: what is the error margin for my mitigation? If you have a watchdog that you rely on as a last resort, then you need that to have a much higher level of integrity.

Oscar: Maybe SOTIF can be used here to justify the possibility of  “unknown unknowns” in your design space, and include the  possibility of updates.