**Host:** Paul Albertella

**Participants:**  Pete Brink, Daniel Krippner, Florian Wuehr, Igor Stoppa, Naga (Timesys/Lynx)

**Agenda**

-  ‘Quality’: what does this mean in the context of safety?  
   (an update on this topic was requested in TSC)  
- What do we mean by “Open Source Engineering Process”?  
- Are there approaches that we should encourage the kernel community to enable or adopt?

**Notes**

Paul: We would like to define what we mean by quality in a safety context. 

Igor: There is a danger that when we have a broader scope for a topic under discussion, the value of that discussion and its outputs, will be reduced

Pete: There is a quality aspect to each and everything that we do in software engineering. The purpose of this is to drive out systematic error. The question is how do we achieve that? This is the goal of having a quality process. This should be looking at the sources of systematic error, and how we can prevent or detect them.

Igor: This framing doesn’t necessarily convey the need to minimise the burden of applying these processes as part of the design.

Paul: Quality is necessarily related to the objectives that you have in relation to your safety. These are firstly about what the software is intended to do (and not do), and secondly about the processes that are used in the development of the software. 

Pete: A systematic error means that there is something wrong in the design, implementation, or some other aspect of the software or how it is developed.

Defects can apply to requirements and design as well as the software. Some defects may not be covered by requirements.

Quality is not free, so an effective quality process also needs to be optimised. This means that a quality improvement process is also a necessary part of a quality process. The danger is that a quality process adds work without adding value.

Daniel: Quality processes can also become arduous because they have a ‘legalistic’ aspect (related to liability) as well as an engineering aspect. These considerations should be less relevant or less important for open source projects, because they are normally associated with products. However, where open source software is used in a commercial project, this becomes important.  

Igor: How does this translate into something actionable for Linux?

Igor: The problem comes if we advise someone to do something without having tried it ourselves, or having evidence that it has value. If you tried it and survived, and you’re ready to do it again, then that is a worthy recommendation.

Pete: This is why there’s a saying that the standards are ‘written in blood’. They are based on experience of applying processes.

Paul: However, there is a danger that the learned experience is formalised into a process that is no longer relevant or applicable in a new context.

Pete: But the fundamentals of software engineering remain. And the processes described in the standards are still applicable to modern software systems. This is why they allow for tailoring: describing how a particular process objective is achieved for a given project.

Next time: 

- Can we show the value of applying these processes to the kernel, as a way to encourage the Linux community to adopt them?  
- Can we show the value of applying these processes when we are using Linux in a project, which we can then provide upstream?