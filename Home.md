The **Contact process** is a general stochastic [model](https://en.wikipedia.org/wiki/Contact_process_(mathematics)) for spatial spread. Applications include the growth of bacterial colonies, human cities, tumors, etc.

The process works by spreading (infecting) discrete chunks of space, (sites, locations, hosts, etc) and transforming them from vacant to occupied (discrete state) in continuos time (rates of colonization/birth/infection and extinction/death/recovery). The lattice can also be seen as a population of replicating particles/sites which can die (go extinct locally) and/or, through birth process, colonize near-by vacant locations. It is a useful model to study the implications adjacency relationships (access, spatial structure) have in determining the long-term behavior of spatially-distributed birth-death (infection-recovery) process. Mathematically such stochastic process corresponds to an [Interacting Particle System](https://en.wikipedia.org/wiki/Interacting_particle_system).

DISCRETE SPATIAL STRUCTURE:

We consider a 2D Lattice (periodic boundary conditions; a 256 x 256 sites torus) representing spatial locations which can be in two discrete states; sites are either **vacant** (_State 0_) or **occupied** (_State 1_). Lattice sites which are occupied can locally go extinct (die at some rate/with some probability) and turn vacant or, if already empty, be colonized by adjacent occupied sited with a probability proportional to the local occupancy and the infection rate. To implement continuous time a Monte Carlo method is used. A basic introduction can be read here,  

_[Stochastic Spatial Models: A User's Guide to Ecological Applications](https://doi.org/10.1098/rstb.1994.0028)_ 
**by Durrett and Levin, 1998**.