**Host:** Paul Albertella

**Participants:**  Pete Brink, Naga (Timesys/Lynx), Victor Lu, Daniel Krippner, Dana Vede

**Agenda**

Draft some material on the following topics, based on our previous discussions:

\- What do we mean by 'quality' in the context of software engineering

  \- Why is this so important for functional safety?

\- What do we mean by an “Open Source Engineering Process”? And should this focus on processes that we:

  \- would like open source projects to apply?  
  \- can apply when using open source software in our projects?  
  \- should be applying in our work within ELISA?

\- What conclusions / consensus have we arrived at in OSEP?

  \- And also in the wider ELISA community

**Notes**

Pete: If I give a description of software engineering, it will be a textbook definition, and how it is undertaken in practice will vary. The safety standards take a similar approach, but allow you to tailor their ‘model’, provided that you don’t leave anything out.

Paul: Or if you do leave things out, then you must justify this by describing how the things that you do include can achieve the same objectives.

And there are also non-safety standards (ISO 9001, ASPICE, ISO 12207, etc) that the safety standards would accept as sufficient baseline for these purposes.

Open source projects do not generally try to comply with such standards, unless they have a specific safety focus. 

Paul: But we may be able to take the results of processes that they *do* apply and use them as part of processes that we apply when using open source software in a safety project

Pete: But only if we can actually identify a clearly-defined and consistently-applied process

Pete: So Igor’s solution is to add a technical solution to a limitation in the Linux kernel, which is developed in compliance with a standard.

Paul: However this assumes that ‘trusted’ portions of the kernel can be shown to have the required level of safety integrity, and I am not clear yet how this is accomplished. And for me, designating parts of the kernel as ‘ASIL’ remains difficult both technically and philosophically.

- Technically because of the degree of interdependence in the kernel  
- Philosophically because this based on the ‘ASIL decomposition model’ and it only addressed a part of the problem

Daniel: So it is a way to potentially reduce the scope of the technical focus, but that doesn’t remove the need for an engineering process argument.

Paul: The concept of a ‘monitor’ or similar module within the kernel has been talked about before, to provide a ‘safe’ island of functionality within the kernel, which can provide some assurance that the kernel is doing what we need it to do.

This is an example of an engineering strategy that could be used to address an identified limitation or risk. 

Projects such as Eclipse SDV ( [https://github.com/eclipse-score](https://github.com/eclipse-score) ; [https://eclipse.dev/score/](https://eclipse.dev/score/)) are taking a different approach: developing and applying a standards-compliant process to the development of open source software, but this does not provide a solution for existing open source projects. Zephyr and Xen are also trying to apply standards.

For other projects that do not have this motivation, there is no clear incentive to apply such processes, because there are no obvious or immediate benefits. 

Therefore, our focus should be on supporting safety-focused open source projects and organisations making safety-related products by describing how they can use Linux safely as part of their systems.

Dana: What is the point of the standards if they are not accessible to or digestible by typical engineers? Or if ‘process specialists’ who don’t understand the technical challenges try to tell engineers how to do their job?

Pete: This is why people like us are needed, to provide a bridge between these two camps.

Daniel: And some of the process is focused on solving legalistic or commercial liability issues rather than the technical ones. These are not (usually) open source problems.