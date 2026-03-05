**Host:** Paul Albertella

**Participants:**  Pete Brink, Victor Lu, Igor Stoppa, Dana Vede

**Agenda**

Continue drafting 'orientation' material based on our previous discussions:

- What do we mean by 'quality' in the context of software engineering?  
- What do we mean by an “Open Source Engineering Process”?  
- What conclusions / consensus have we arrived at in OSEP / ELISA

**Notes**

## Pete: The topic here is on *engineering* process. This doesn’t limit it to software \- these are processes that can apply to systems as well \- as well as e.g. construction. The common factor is that we need to have established some parameters and goals in advance. These are conventionally translated into (formal) requirements.

## Igor: Are test cases a type of requirement? Is there a required sequence?

## Paul: There are hierarchies that are useful, and where a given input requirement should sit in that hierarchy is always obvious.

Pete: The engineering model for (modern)software is different to other engineering models because it is iterative. 

Igor: The waterfall model was in part about managing cost: changes to design and earlier stages of the process become more expensive later in the process. 

Igor: If you have a qualified compiler, you don’t need to keep checking that the output of the compiler is correct.

Pete: But you still do some additional checks. Testing the binaries also confirms that the output is good.

Igor: But that isn’t repeating the qualification. At some point you have to decide to start using the tool. Assuming that you are using the tool according to the terms of the qualification, you don’t have to repeat this.

Pete: But the objective of tool qualification is to detect errors in the tool. If you added some processes e.g. checking tool outputs.

These additional detection measures are what gives us confidence in **our use** of the tools.

Paul: This highlights that having layers of protection in our processes is what gives us confidence. And in many cases the measure that you apply may be in later process stages than where you use the tool.

Paul: Key thing: when we change the version of a tool we are using, or the way we are using it, or the environment we are using it in, we may need to re-check our confidence level, and whether we need to add new detection measures.

Pete: Expectations about tool qualification in safety standards are that it was developed in accordance with the standard, or that your use of it was qualified.

MISRA is an example of learned measures we can use to avoid or detect known failure modes of C. “What not to do”.

Next time:

- Paul: Is what we need to write a FAQ?
- Pete: A presentation to introduce it and explain the background.
- Igor: AI-generated code is a threat and an opportunity for Open Source - for discussion next time! 