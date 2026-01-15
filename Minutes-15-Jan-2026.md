**Host:** Paul Albertella

**Participants:**  Peter Brink, Igor Stoppa, Victor Lu

**Agenda**

- Further discussion of the approach described by Igor  
- Are there other approaches that we should encourage the kernel community to enable or adopt?

**Notes**

Pete: The feature that Igor has presented seems very promising. Are there any obstacles to adoption by the Linux kernel community? The fact that it seems equally valuable from a security perspective should make it interesting.

Igor: It may be less attractive because it is not a feature that is ‘exciting’ or ‘useful’ enough. It’s not ‘harmful’, but it still creates work… If you can prove that there is a significant userbase that a feature would appeal to, then it may be easier to convince people.

Pete: But wouldn’t a security argument make this more compelling? 

Igor: Only if you can show that it has a very wide impact. If it isn’t obviously applicable to a cloud server use case it’s hard to make a case.

Victor: Would the security implications of this already be covered by e.g. the security vulnerability categories identified by MITRE?

Igor: Yes, but that isn’t necessarily enough to convince the kernel community.

Paul: There isn’t an equivalent to MITRE for safety-related ‘threats’, but there is some level of engineering consensus about the categories of ‘interference’ that can be hazardous.

Igor: Also using this approach is not blocked by kernel adoption, because it can be made available in a fork.

Paul: What else would an adopter need to apply this approach?

Igor: Any 64-bit hardware design from ARM post 2018 should be able to support the feature, but you would also want that hardware to be ASIL-certified.

- It requires a 16-bit Address Space Identifier (ASID), which is used when making physical to logical address space translations  
- This is used for userspace and kernel tasks   
- Intel x86 only has an 8-bit ASID, which limits its ability to support this  
- With only one memory map, the SPECTRE exploit was possible, so there is an existing mitigation that uses the ASID \- this uses 1 bit. This approach uses an extra bit for each SI context, which would e.g. consume an extra bit for ASIL B, QM, ASIL D   
- With 16 bits there is no issue here; with 8 bits there may be

Victor: So this might be a good topic for collaboration with the RISC V community?

Igor: I understand that they have architecture that is already similar to ARM, and all they need is a 16-bit ASID.

Next time:

- Pete: Should we return to considering how to encourage the kernel community to adopt processes that have value from an engineering perspective?  
- Igor: Perhaps if we can devise objective test cases to show the kind of problem that might arise, it might be easier to persuade FOSS projects to pay attention