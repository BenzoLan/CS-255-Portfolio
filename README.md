# CS-255-Portfolio
CS 255 System Analysis and Design
Dylan Sterbenz · Southern New Hampshire University

This repository holds my portfolio work for CS 255, including the business requirements document and system design document for the DriverPass project.


Together, these documents show how I gathered requirements from a client and designed a system to meet them.

Reflection
Briefly summarize the DriverPass project. Who was the client? What type of system did they want you to design?

The client was DriverPass, a company that wanted to close a gap in driver training. Many students fail their DMV driving tests because they don't have good practice resources. DriverPass asked for a system that combines online learning with in-person driving lessons. The system needed to:

Give students online practice tests and classes, and track their progress
Let students, the secretary, and IT staff book, change, and cancel driving lessons, with each lesson tied to a time, a driver, and a car
Offer several lesson packages that the owner can turn on or off
Run in the cloud so users can reach it from any device, with reports they can download and use offline
Control access by role, so the IT admin can reset passwords and block accounts
Keep an activity log of who made, changed, or canceled each reservation
Stay up to date with DMV changes to rules, policies, and sample questions
What did you do particularly well?

I did well at turning the client interview into clear, organized requirements. I separated the functional requirements (what the system must do, such as booking lessons and tracking test progress) from the nonfunctional requirements (how it must perform, such as running in the cloud, being reachable from any device, and keeping data secure). I also think my UML diagrams were strong. The use case, activity, sequence, and class diagrams match the requirements in the BRD, so a reader can follow a need from the interview all the way through to the design.

If you could choose one part of your work on these documents to revise, what would you pick? How would you improve it?

I would revise the class diagram in the system design document. It shows the main classes and how they relate, but I would add more detail. That includes fuller attributes and methods, clearer multiplicity on the relationships, and classes for features like the activity log and lesson packages. I would also tie the security requirements more directly to the design. For example, I would show how role-based permissions and the password-reset flow are handled. A more complete class diagram would give developers a clearer plan to build from.

How did you interpret the user's needs and implement them into your system design? Why is it so important to consider the user's needs when designing?

I started by reading the interview carefully and listing every distinct user and what each one needed. That meant students, the secretary, the owner, and the IT admin. Each of those users became an actor in the use case diagram. Their key tasks, such as scheduling a lesson or taking a practice test, became activity and sequence diagrams showing step by step how the system responds. The information the system has to keep track of, such as students, appointments, packages, cars, and drivers, became the classes in the class diagram. Their different levels of access led to the role-based security requirements.

Considering the user's needs is important because the system exists to solve their problem. A design that is technically sound but doesn't fit how people actually work won't get used, and it will cost the client time and money. Catching a missed requirement during analysis is also far cheaper than fixing it after the system is built. Keeping the user at the center of the design is how you build the right system, not just a working one.

How do you approach designing software? What techniques or strategies would you use in the future to analyze and design a system?

I approach software design by understanding the problem before writing any code. I start by gathering and clarifying requirements with the stakeholders. Then I separate functional from nonfunctional requirements and model the system to check that the design covers everything the client asked for. In the future I would use these techniques:

Stakeholder interviews and user stories, to capture requirements in the users' own words
UML modeling (use case, activity, sequence, and class diagrams), to see the system and catch gaps early
Iterative, Agile-style development, so the client can review progress often and adjust priorities as needs change
Gantt charts and timeline planning, to keep the project on schedule and make dependencies clear
Requirements traceability, to make sure every requirement is covered in the design and later tested
Skills Demonstrated
Requirements gathering and analysis
Functional vs. nonfunctional requirements
UML modeling: use case, activity, sequence, and class diagrams
Technical requirements and system planning
Software development life cycle (SDLC) and project timelines
