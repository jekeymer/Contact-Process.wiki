The **Contact process** is a general stochastic [model](https://en.wikipedia.org/wiki/Contact_process_(mathematics)) for spatial spread. Applications include the growth of bacterial colonies, human cities, tumors, etc.

**The process** works by spreading (infecting) discrete chunks of space, (sites, locations, hosts, etc) and transforming them from vacant to occupied (discrete state) in continuous time (rates of colonization/birth/infection and extinction/death/recovery). The lattice can also be seen as a population of replicating particles/sites which can die (go extinct locally) and/or, through birth process, **colonize _near-by_ vacant locations**. It is a useful model to study the implications adjacency relationships (access, spatial structure) have in determining the long-term behavior of spatially-distributed birth-death (infection-recovery) process. Mathematically such stochastic process corresponds to an [interacting particle system](https://en.wikipedia.org/wiki/Interacting_particle_system). For an introduction read,  


_[Stochastic Spatial Models: A User's Guide to Ecological Applications](https://doi.org/10.1098/rstb.1994.0028)_ 
**by Durrett and Levin, 1998**.

The code in _this repository_ considers a two dimensional (2D) Lattice with periodic boundary conditions (a 2D torus of 256 x 256 sites). This represents a collection of spatial locations which can be in one of two discrete _States_; sites are either **vacant** (_State 0_) or **occupied** (_State 1_). Lattice sites which are _occupied_ can locally go extinct (die at some rate/with some probability) and turn _vacant_ or, if already _vacant_, can be colonized by **adjacent** _occupied_ sites with a probability proportional to the local occupancy and the infection rate. **Adjacency** here, considers the [four immediate _neighbors_](https://en.wikipedia.org/wiki/Von_Neumann_neighborhood) of any given (_focal_) site in the Lattice. To implement continuous time, a Monte Carlo method is used. 

**The Monte Carlo** method implemented start by normalizing rates. The process has two parameters: (i) birth and (ii) dead rates. Notice however, that birth rate has to be bigger than the dead rate or the process goes extinct. So, particles must give birth before they die. This means we can take the time it takes to give birth to be the clock. Them, we measure dead rate in units of this clock. This way, particles give birth with probability 1 in one dt unit. At the same time, in this same period, particles can die with a probability 
0 < dead_rate = dead/birth <1.

