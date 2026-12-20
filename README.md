# Draw-It-or-Lose-It-

This repository contains my completed software design document for The Gaming Room: `CS 230 Project Software Design Template.docx`.

## Reflection

**Summarize The Gaming Room client and their software requirements.**
The client was The Gaming Room, which offers *Draw It or Lose It*, a team-based drawing-guessing game that existed only as an Android app. They wanted a web-based version that runs on many platforms. It needed multiple teams and players, unique game and team names, 200+ stock drawings, and a single `GameService` instance in memory. I designed this as a client-server game in a design document with a UML domain model, a platform evaluation and recommendations.

**What did you do particularly well?**
I tied each technical choice to the client's needs and explained the trade-offs plainly. The Executive Summary tells a non-technical reader what we recommend (Linux in the cloud, PostgreSQL, object storage, encryption) and what to watch for: Linux skills, native app costs and COPPA. I also explained the Singleton pattern and the object-oriented principles in the domain model clearly.

**What about working through a design document helped when developing the code?**
The UML diagram gave me a map of the classes before I wrote any code: `GameService` holds Games, Games hold Teams, Teams hold Players, and all inherit from `Entity`. The Singleton and unique-name requirements went straight into `getInstance()` and the iterator-based name check, and the requirements gave me a checklist to test against.

**What part would you revise?**
The System Architecture View, which I left as the template's reminder. I would add a tier diagram (clients, load balancer, API servers, Redis, PostgreSQL, object storage with a CDN) and a logical topology, plus a sequence diagram showing how a guess travels through the system.

**How did you interpret the user's needs, and why does it matter?**
The client needed to reach more devices without rebuilding the game, so I kept all rules on one server behind a shared, versioned API. Unique names and a single service instance became the Singleton and database constraints. Many simultaneous teams led to stateless servers and shared state, and slow connections and young players led to server-side timestamps and privacy planning. Considering user needs matters because a design that doesn't solve the client's problem fails, and fixing a mismatch in design is far cheaper than after the build.

**How did you approach designing the software, and what would you use in the future?**
I went from requirements and constraints to the domain model, then a platform comparison, then recommendations with trade-offs. In the future I would use UML class and sequence diagrams, design patterns where they fit, comparison tables, an early prototype to test risky assumptions, and regular client review.
