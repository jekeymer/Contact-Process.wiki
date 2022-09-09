**The Monte Carlo** method implemented by the algorithm start by normalizing rates and then normalizing so to have only one parameter: 
dead_rate. 

So we want that in one <math>dt</math> unit of time, <math>(dead_rate)dt</math> is a probability.

The process has two parameters: (_i_) birth and (_ii_) dead rates. Notice however, that birth has to be bigger than dead or the process goes extinct. So, particles must give birth before they die. This means we can take the time it takes to give birth (<math>1/birth</math>) to be the clock of our system (nothing happens faster than this). Them, we measure rates in units of this clock. This way, particles give birth with probability <math>birth/birth = 1</math> in one <math>dt</math> unit. At the same time, in this same period, particles can die with probability <math>dead_rate = dead/birth</math>.