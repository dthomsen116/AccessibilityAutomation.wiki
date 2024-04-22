# What does this mean?

The POC aims to demonstrate the feasibility of automating accessible desktop environments within a real-world workplace setting. It showcases the foundational principles and mechanics that enable this level of integration for accessibility. Essentially, this showcases that this is possible and can continue to be developed into a full build within a workspace.

## What would the full build include?

There are many things that I had wanted to include that simply were not able to be done due to time constraints or hardware constraints or both. 

  1. I would have liked to include support for other operating systems, however, this would have to be an entirely different process, as this version was built around windows. I believe that recreating this project in a Linux/Unix Environment would be much easier than Windows. With this said, I believe recreating this application for MacOS would be even more difficult, due to availability/budget for this project as MacOS is extremely hard (and questionably legal) to emulate and clone using virtual machines.
  2. I would have also liked to dive into additional applications, however this also starts a rabbit hole of all the possible applications and full functionality within this application. Again, as much as I would like to explore this, this was out of scope for the project. 

  So what WAS in scope that simply did not get added?

  1. Multiple Windows Ease Of Access features simply did not want to work properly when I was been working with registry keys. This covered multiple settings that were in the original plans, but had not made it into the final application.
  - Captions: This one was the most frustrating setting that I was unable to solve. In many of the sources I had found, they had all pointed to a specific registry key that dealt with the captions and the caption settings. When I went to change these settings in my own VM, the setting was completely absent. I was unable to find a resolution for this and I believe it was due to the Windows box being virtualized.  
  - Cortana: Unfortunately HAS to be turned on manually.
  - Sticky Keys & High Contrast: Both of these fall into the same group. These are both _technically_ possible to implement, but with much trial and error within the registry, I was unable to get these to consistently work.

  2. A GUI was meant to be implemented, but due to timing, this was not possible and a TUI was decided on. This would have been possible to implement had there not been so many hurdles with the Hypervisor. 

  3. Active Directory support was planned originally, however was not implemented due to time requirements. I had planned to include User Creation, Domain Joining, DNS record Addition, GPO management, and a few other additions, but had not been able to implement this fully. I believe that this one also could have been completed had I not had so many issues in the beginning. 

# What would a full build in a working environment look like?

In a fully implemented working environment, the automated accessibility solution would be seamlessly integrated into the onboarding process for new employees. Upon candidate selection, individuals would be prompted to complete a form detailing their specific accessibility requirements. Subsequently, the desktop environment would be configured automatically based on these preferences, providing each employee with a personalized workspace tailored to their needs. This comprehensive approach ensures that accessibility is ingrained into the workplace culture, fostering inclusivity and productivity for all employees.

# Why build a Proof of Concept?

Building a proof of concept serves several crucial purposes:

- Validation of Concept: It validates the technical feasibility and viability of automating accessibility in workplace desktop environments.
- Risk Mitigation: It allows for early identification and mitigation of potential challenges and obstacles before full-scale implementation.
- Stakeholder Engagement: It provides a tangible demonstration of the benefits and value proposition of the proposed solution, garnering support from stakeholders and decision-makers.
- Iterative Development: It serves as a foundation for iterative development and refinement, enabling continuous improvement based on feedback and insights gathered during the POC phase.
