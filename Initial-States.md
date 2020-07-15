A number of calculations are performed prior to running the model. These include:

* Growth probabilities. Probability of growing into the next size bin 
    + growth type (exponential, Von Bertalanfy)
    + upper bound of size class interval
    + growth parameters (input data) 
* Number of time steps (within a year) in the model
    + growth probabilities
    + based on the fastest growing species

* Average weight of species for each size class.
    + midpoint of size class interval
    + length/weight relationship
    + size class intervals, length/weight parameters (input data)
* Fecundity of each species
    + midpoint of size class interval
    + fecundity parameters (input data)
* Maturity. Proportion of maturity for each size class
    + midpoint of size class interval
    + maturity parameters (input data)
* Fishing F
    + catchabilities of each species for each fleet
    + observed effort for each fleet
