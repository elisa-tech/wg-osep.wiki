**Host:** Paul Albertella

**Participants:**  Igor Stoppa, Pete Brink, Victor Lu

**Agenda**

- What overall approach to using Linux in safety applications can we recommend?

**Notes**

Igor’s proposal:

If we start from the assumption that we cannot make an argument about **consistent** quality (let alone quality) of the upstream Linux project, then an argument about ‘Linux in safety applications’ must focus on aspects of the system that we build **around** the Linux inputs. Some of these aspects might be deployed **within** the software components associated with Linux, but only if we can make a defensible independence claim about these, or we qualify the specific subsets of code provided by Linux that we must necessarily depend upon.

This approach is necessary because there is not a will within the Linux project as a whole to implement the kind of safety-focussed processes that are being attempted by e.g. Zephyr.

If you depend upon a given part of the kernel then you ‘own’ it in terms of having the responsibility to show that your independence claims are supported, and your safety and/or quality claims about it can be sustained.

Paul: My only concerns about this relate to declaring software elements as ASIL x out of context, and the implication that this makes it universally ‘safe’.

Pete: But the SEooC model specifies the context within which the element is integrated and the assumptions made about this.

Victor: Would it help to use an ontology to help us to be more aligned on the terminology we use, and use formal logic to help us to defend it? I find AI tools can be useful for this.

First goal:

- Write a clear (relatively short) statement about the ‘state of engineering’ in Linux and our conclusion: it is pointless to try to ‘fix’ this to enable Linux to be used in safety applications; instead we should describe how to cope with that.

Igor will produce a draft for us to discuss / review 