ASCII Art for now, and asking clarifying questions about the architecture. I see two important architectural components, ceptr and the holochain. Ceptr is for the processes of active agents and the holochains store authoritative records of multi-agent transactions.

This suggests a number of possible detailed architectures, but if you draw a circle around the whole systems, it should be the same. The difference would be which components are exposed to external APIs and which are strictly internal.

`[ Meta-Currency Applications ]`

          `|`

          `v`

 `-------------------------------`

`|  Ceptr   ->  DHTs (Holochain) |`

 `-------------------------------`

Although the state of a set of chains will fully represent some facts of the world for some community of interested agents, it seems to me that application will have to talk directly to the ceptr agents for interpretations of the data in those chains. From the standpoint of applications, the DHTs are the internal storage architecture, just like SQL implementations provide data services to traditional MVC apps (e.g. rails).

Question, has the framework been named? the data structures are not ORM-like, so this is a different paradigm and we'll need to consolidate it. Think of it as the development framework for the application space. Like rails, django and similar in purpose, but architecturally distinct. From the application's point of view, often implementing most of an application in a particular MVC framework and consuming services from a ceptr/holochain infrastructure.

What is that component? What I need to learn to use these objects and services in my applications.

* [Application interface layer](Ceptr Access Component)
* [Active Agent Interface](Ceptr Membrane)
* [Holochains](Distributed Hash Tables)
