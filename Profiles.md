## Concepts

To configure routing in Itinero there are three main concepts, Vehicles, Profiles and Profile instances:

- Vehicle: A **definition of a vehicle** that travels the network. This can be a _car_ but also a _pedestrian_ for example.
- Profile: A profile describes **the behaviour of a vehicle**. For a car this could be _shortest_ or _fastest_ taking the shortest or fastest route respectively. For bicycles this could be _recreational_ meaning this profile focuses on nice routes to get from A to B.
- Profile instances: A profile instance is a **profile with constraints** for example a configurable weight and height of a vehicle.
